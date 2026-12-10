# Montagem e Conexões

Esta seção apresenta as conexões elétricas utilizadas na montagem do despertador inteligente, desenvolvido com a placa **ESP32-C3 Super Mini**.

## 1. Conexões dos componentes

As conexões entre os componentes e a placa microcontroladora estão descritas na tabela abaixo.

| Componente | Pino | Conexão no ESP32-C3 |
|---|---|---|
| DHT11 | S (Dados) | GPIO4 |
| DHT11 | VCC | 3V3 |
| DHT11 | GND | GND |
| RTC DS1302 | CLK | GPIO0 |
| RTC DS1302 | DAT | GPIO1 |
| RTC DS1302 | RST/CE | GPIO10 |
| RTC DS1302 | VCC | 3V3 |
| RTC DS1302 | GND | GND |
| Buzzer ativo | Positivo (+) | GPIO3 |
| Buzzer ativo | Negativo (-) | GND |

## 2. Alimentação do circuito

A alimentação dos componentes é realizada pela própria placa ESP32-C3 Super Mini.

Para facilitar as conexões, os pinos de alimentação são distribuídos pela protoboard:

- **3V3:** alimentação dos módulos DHT11 e RTC DS1302.
- **GND:** referência comum de terra para os componentes.

Todos os componentes devem compartilhar o mesmo GND para garantir o funcionamento adequado do circuito.

## 3. Componentes integrados à placa

A placa ESP32-C3 Super Mini utilizada no projeto possui alguns recursos integrados, que não necessitam de conexões externas.

- **Display OLED:** integrado à placa, utilizando GPIO5 (SDA) e GPIO6 (SCL) para comunicação I2C.
- **Botão BOOT:** integrado à placa, conectado ao GPIO9 e utilizado para interromper o alarme.

## 4. Registro da montagem

A montagem física dos componentes foi realizada utilizando uma protoboard e fios jumper, permitindo a interligação entre os módulos e a placa microcontroladora.


## 5. Observações

- Verificar a identificação dos pinos de alimentação antes de conectar os módulos.
- Conferir a polaridade do buzzer ativo.
- Garantir que todos os componentes compartilhem o mesmo GND.
- Evitar alterações nas conexões com a placa energizada.
- Conferir a disposição dos pinos de cada módulo, pois ela pode variar conforme o fabricante.
