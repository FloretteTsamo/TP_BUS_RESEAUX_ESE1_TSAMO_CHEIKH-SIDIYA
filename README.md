# TP Bus et Réseaux industriels

ENSEA, 3e année, option Électronique et Systèmes Embarqués (ESE), 2026-2027

Binôme : Florette TSAMO, CHEIKH-SIDIYA
Encadrant : M. Christophe BARES

## Présentation

Ce TP vise à mettre en place une chaîne complète de communication industrielle : un STM32F446 lit des capteurs sur le bus I²C (BMP280, accéléromètre), transmet les mesures à un Raspberry Pi Zero par liaison série, qui les expose via une API REST, et pilote un moteur pas à pas par bus CAN.

La partie STM32 est écrite en C avec la bibliothèque HAL (STM32CubeIDE), la partie Raspberry Pi en Python.

| TP | Thème | État |
|----|-------|------|
| 1 | Bus I²C : interfaçage du BMP280 | Fait |
| 2 | Interfaçage STM32 - Raspberry Pi | Fait |
| 3 | Interface REST | À venir |
| 4 | Bus CAN | À venir |
| 5 | Intégration | À venir |

## TP1 - Bus I²C

### Configuration du STM32

Nous avons configuré le STM32F446 (carte NUCLEO-F446RE) sous STM32CubeIDE :

| Périphérique | Broches | Rôle |
|--------------|---------|------|
| I2C1 | PB8 (SCL), PB9 (SDA) | Bus des capteurs, 100 kHz |
| USART2 | PA2 (TX), PA3 (RX) | printf vers le PC (port série virtuel du ST-LINK), 115200 bit/s |

Après avoir redirigé printf vers l'USART2, nous avons testé la liaison avec un programme d'écho. On observe que chaque ligne tapée dans le terminal est bien reçue par le STM32.

![Test de la liaison série](images/tp1_uart_echo.png)

### Étude du BMP280

Dans la datasheet, nous avons relevé les éléments suivants :

| Élément | Registre / valeur |
|---------|-------------------|
| Adresse I²C | 0x76 (SDO à GND) ou 0x77 (SDO à VDDIO) |
| Identification | Registre 0xD0, valeur 0x58 |
| Mode normal | 0xF4 = 0x57 (température x2, pression x16, mode normal) |
| Étalonnage | 0x88 à 0x9F : 12 coefficients sur 16 bits |
| Pression brute | 0xF7 à 0xF9 (20 bits) |
| Température brute | 0xFA à 0xFC (20 bits) |
| Compensation | Code entier 32 bits de la datasheet (annexe 8.2) |

### Communication avec le BMP280

Un balayage du bus nous a d'abord permis de trouver deux périphériques : 0x68, le MPU-9250, et 0x77, le BMP280. Nous avons ensuite lu le registre ID, qui renvoie 0x58, puis écrit 0x57 dans ctrl_meas. La relecture renvoie bien 0x57 : le capteur est identifié et configuré.

Après avoir lu les 12 coefficients d'étalonnage en une seule fois, le STM32 récupère les valeurs brutes puis calcule la température et la pression compensées. On obtient environ 23,7 °C et 1011,3 hPa, avec de faibles variations d'une mesure à l'autre.

![Etalonnage et valeurs compensées](images/tp1_bmp280_mesures.png)

### Observation à l'oscilloscope

Sur les captures ci-dessous, SDA est en rose et SCL en jaune (20 µs/div). À gauche, la voie SCL est décalée vers le bas pour séparer les deux courbes ; à droite, les deux voies sont au même niveau.

| SCL décalée | SCL et SDA au même niveau |
|:-----------:|:-------------------------:|
| ![Trame I2C, SCL décalée](images/tp1_oscillo_i2c.png) | ![Trame I2C, voies superposées](images/tp1_oscillo_i2c_superpose.png) |

On observe la condition START, puis l'octet 0xEE, c'est-à-dire l'adresse 0x77 suivie du bit d'écriture, acquitté par le capteur. L'octet suivant correspond au registre 0xF7, à partir duquel les mesures sont lues. La période de SCL vaut 10 µs, soit 100 kHz. Les fronts montants sont arrondis alors que les fronts descendants sont raides : ceci montre que les lignes sont ramenées au niveau haut par des résistances de tirage.

### Difficultés rencontrées

Au départ, les paramètres de l'oscilloscope n'étaient pas bien réglés et la trame I²C n'était pas exploitable. Nous avons réglé la base de temps à 20 µs/div, placé le déclenchement en mode Normal sur front montant de SDA à 1,62 V, puis décalé la voie SCL vers le bas pour séparer les deux courbes.

### Conclusion

La communication I²C avec le BMP280 fonctionne : le capteur est identifié, configuré, et les mesures obtenues sont cohérentes.

## TP2 - Interfaçage STM32 - Raspberry Pi

**Objectif du TP.** Ce TP vise à permettre au Raspberry Pi Zero d'interroger le STM32 par une liaison série : le Raspberry envoie des ordres texte, à la main puis depuis Python, et le STM32 répond avec les mesures du capteur BMP280.

### Mise en route du Raspberry Pi Zero

Nous avons installé Raspberry Pi OS Lite 32 bits avec Raspberry Pi Imager, en réglant le nom d'hôte, l'utilisateur, le Wi-Fi de la salle et SSH. Le port série a été activé sur les broches GPIO avec `enable_uart=1` et `dtoverlay=disable-bt` dans `config.txt`, et retiré de la console du noyau dans `cmdline.txt`. Le Raspberry a obtenu l'adresse 10.112.6.127 par DHCP, auprès du routeur de la salle, et nous nous y sommes connectés en SSH.

### Test du port série en loopback

En reliant TX (broche 8) et RX (broche 10), nous avons testé le port avec picocom, écho local activé. On observe que chaque caractère s'affiche deux fois avec le fil, puis une seule fois sans le fil : ceci montre que les caractères envoyés reviennent bien par la boucle.

![Test du port série en loopback](images/tp2_loopback.png)

### Protocole entre le STM32 et le Raspberry

Le STM32 communique avec le Raspberry sur l'USART1 (PA9/PA10), l'USART2 restant réservée au terminal du PC. Les caractères sont reçus par interruption, puis chaque ordre est traité dans la boucle principale.

| Ordre du Raspberry | Réponse du STM32 | Contenu |
|--------------------|------------------|---------|
| GET_T | T=+12.50_C | Température compensée |
| GET_P | P=102300Pa | Pression compensée |
| SET_K=1234 | SET_K=OK | Fixe le coefficient K, en 1/100e |
| GET_K | K=12.34000 | Coefficient K |
| GET_A | A=125.7000 | Angle |

Nous avons pris l'angle égal à K × T.

| Raspberry Pi | NUCLEO-F446RE |
|--------------|---------------|
| Broche 8 (TXD) | PA10 (USART1_RX) : D2 |
| Broche 10 (RXD) | PA9 (USART1_TX) : D8 |
| Broche 6 (GND) | GND |

Testé à la main dans picocom, on observe T=+25.94_C et P=099477Pa ; après SET_K=1234, GET_K renvoie bien K=12.34000. Les premiers envois de GET_T et SET_K ont renvoyé ERREUR, puis le même ordre renvoyé a été accepté.

![Test du protocole dans picocom](images/tp2_picocom_protocole.png)

### Commande depuis Python

Nous avons ensuite écrit un script Python avec pyserial, `stm32_protocole.py`, avec une fonction par ordre du protocole. Le script fixe K à 12,34 puis lit la température, la pression et l'angle chaque seconde. On obtient environ 25,3 °C et 994,7 hPa, et l'angle vaut 311,83° : ceci correspond bien à 12,34 × 25,27.

![Lecture des mesures depuis Python](images/tp2_python.png)

### Difficultés rencontrées

L'installation de minicom a échoué, le miroir des paquets renvoyant une erreur 403 : nous avons utilisé picocom à la place. Par ailleurs, avec le capteur débranché, le programme du STM32 s'arrêtait avant de démarrer l'USART1 : nous l'avons modifié pour qu'il réponde même sans capteur.

### Conclusion

Le Raspberry Pi interroge le STM32 par la liaison série, à la main comme depuis Python, et reçoit des mesures de température et de pression cohérentes.
