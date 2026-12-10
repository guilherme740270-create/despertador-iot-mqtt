# Componentes Utilizados

Este documento apresenta os principais componentes de hardware utilizados no desenvolvimento do despertador inteligente com ESP32-C3 Super Mini e comunicação MQTT.

## 1. Microcontrolador

### ESP32-C3 Super Mini
É a unidade principal de processamento do projeto. Responsável por controlar os periféricos, realizar a conexão Wi-Fi, sincronizar o horário, gerenciar o alarme e estabelecer a comunicação com o broker MQTT.

A placa utilizada possui um display OLED integrado e um botão BOOT, aproveitados na interface e no controle do despertador.
![ESP32-C3 Super Mini](imagens/esp32c3.png)

## 2. Sensores e módulos

### Sensor DHT11
Utilizado para obter informações de temperatura e umidade do ambiente. Os dados são processados pelo ESP32 e disponibilizados por meio da comunicação MQTT.

**Conexão utilizada:**
- Sinal: GPIO 4
- Alimentação: 3,3 V
- GND: Terra


![Sensor DHT11](imagens/sensordht11.png)

### Módulo RTC DS1302
Responsável por manter o registro de data e hora, permitindo que o sistema continue utilizando um horário de referência mesmo quando não há conexão com a internet.

O horário é sincronizado inicialmente por meio do protocolo NTP e armazenado no módulo RTC, que funciona como uma fonte de horário de reserva.

**Conexões utilizadas:**
- CLK: GPIO 0
- DAT: GPIO 1
- RST/CE: GPIO 10
- VCC: 3,3 V
- GND: Terra

![rtc1302](imagens/rtc1302.png)

## 3. Dispositivo de sinalização

### Buzzer ativo
Utilizado para emitir os sinais sonoros do despertador. O sistema possui diferentes padrões de toque, selecionáveis por meio dos comandos disponíveis na comunicação MQTT.

**Conexões utilizadas:**
- Positivo: GPIO 3
- Negativo: GND

![Buzzer](imagens/buzzer.png)

## 4. Interface de exibição e controle

### Display OLED integrado
O display OLED presente na própria placa ESP32-C3 Super Mini é utilizado para apresentar informações do sistema, como horário, estado da conexão e informações relacionadas ao alarme.

### Botão BOOT
Botão integrado à placa, utilizado como controle físico para interromper o alarme quando ele está tocando.

## 5. Materiais auxiliares

- Protoboard: utilizada para realizar as conexões elétricas entre os componentes.
- Jumpers: utilizados para interligar os pinos do microcontrolador aos módulos e realizar as conexões de alimentação.

## 6. Infraestrutura de comunicação

### TV Box
Utilizada como ponto de acesso à rede Wi-Fi local e como equipamento para hospedar o broker MQTT, responsável por receber as informações publicadas pelo ESP32 e encaminhar os comandos enviados ao dispositivo.

### Rede Wi-Fi com acesso à internet
Utilizada temporariamente durante a inicialização do sistema para permitir a sincronização do horário por meio de um servidor NTP. Após essa etapa, o ESP32 conecta-se à rede local da TV Box para operar com o MQTT.

---

**Observação:** O projeto foi desenvolvido como um protótipo experimental, utilizando montagem em protoboard. Os componentes e a estrutura podem ser modificados em uma futura versão destinada a um produto final.
