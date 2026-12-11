# TP_BUS_RESEAUX_ESE1_TSAMO_CHEIKH-SIDIYA
Ce TP vise à mettre en place une chaîne complète de communication industrielle : un STM32F446 lit des capteurs sur le bus I²C (BMP280, accéléromètre), transmet les mesures à un Raspberry Pi Zero par liaison série, qui les expose via une API REST, et pilote un moteur pas à pas par bus CAN.
