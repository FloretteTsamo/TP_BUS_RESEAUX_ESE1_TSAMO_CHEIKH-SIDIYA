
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
| 2 | Interfaçage STM32 - Raspberry Pi | À venir |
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
