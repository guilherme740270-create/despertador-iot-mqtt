# Instalação e Configuração

Este documento apresenta os procedimentos necessários para preparar o ambiente de desenvolvimento, configurar a comunicação MQTT e enviar o firmware para o ESP32-C3 Super Mini.

## 1. Preparação do ambiente

Para desenvolver e carregar o código do projeto, é necessário instalar a **Arduino IDE**, utilizada para editar, compilar e enviar o firmware à placa.

Após instalar a IDE, é necessário configurar o suporte às placas ESP32:

1. Abrir a Arduino IDE.
2. Acessar as configurações da IDE.
3. Adicionar o endereço do pacote de placas ESP32 ao gerenciador de placas, caso ainda não esteja disponível.
4. Abrir o Gerenciador de Placas e pesquisar por ESP32.
5. Instalar o pacote disponibilizado pela Espressif Systems.
6. Selecionar a placa ESP32-C3 Super Mini e a porta correspondente à conexão USB.

## 2. Instalação das bibliotecas

O projeto utiliza bibliotecas para facilitar a comunicação com os componentes e serviços externos.

Entre as bibliotecas utilizadas estão:

- Biblioteca para comunicação com o sensor DHT11.
- Biblioteca para controle do módulo RTC DS1302.
- Biblioteca para controle do display OLED.
- Biblioteca para comunicação MQTT.
- Bibliotecas de suporte à conexão Wi-Fi e sincronização de horário via NTP.

As bibliotecas devem ser instal
