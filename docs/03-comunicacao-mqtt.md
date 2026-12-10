# Comunicação MQTT

O projeto utiliza o protocolo **MQTT (Message Queuing Telemetry Transport)** para permitir a comunicação entre o ESP32-C3 Super Mini e outros dispositivos conectados à mesma rede.

O protocolo permite que o microcontrolador envie informações sobre o funcionamento do despertador e receba comandos externos para controlar suas funcionalidades.

## 1. Estrutura da comunicação

A comunicação utiliza um modelo de publicação e inscrição (*Publish/Subscribe*).

- **Publisher:** o ESP32-C3 publica informações em tópicos MQTT.
- **Subscriber:** o ESP32-C3 também se inscreve em tópicos para receber comandos.
- **Broker:** servidor responsável por receber, organizar e encaminhar as mensagens entre os dispositivos.

Neste projeto, o broker MQTT é executado em uma TV Box reaproveitada, utilizando o Mosquitto. A comunicação ocorre pela rede Wi-Fi local, na porta `1883`.

## 2. Tópicos MQTT

Os tópicos foram organizados utilizando o prefixo `despertador/`, facilitando a identificação das informações e dos comandos.

### 2.1. Tópicos publicados pelo ESP32

O ESP32 envia informações sobre os sensores, horário e estado do sistema.

| Tópico | Informação publicada |
|---|---|
| `despertador/temperatura` | Temperatura medida pelo DHT11 |
| `despertador/umidade` | Umidade medida pelo DHT11 |
| `despertador/hora` | Data e horário atual |
| `despertador/fonte_hora` | Origem do horário (NTP ou RTC) |
| `despertador/alarme` | Horário configurado para o alarme |
| `despertador/ativo` | Estado de ativação do alarme |
| `despertador/tocando` | Indica se o alarme está tocando |
| `despertador/wifi_rssi` | Intensidade do sinal Wi-Fi |
| `despertador/status` | Estado da conexão do ESP32 (online ou offline) |

### 2.2. Tópicos inscritos pelo ESP32

Além de publicar informações, o microcontrolador recebe comandos por meio dos seguintes tópicos:

| Tópico | Função |
|---|---|
| `despertador/cmd/alarme` | Configurar o horário do alarme |
| `despertador/cmd/ativar` | Ativar ou desativar o alarme |
| `despertador/cmd/som` | Selecionar o padrão sonoro |
| `despertador/cmd/parar` | Interromper o alarme |
| `despertador/cmd/testar` | Testar o funcionamento do buzzer |
| `despertador/cmd/hora` | Enviar um comando relacionado ao ajuste do horário |

## 3. Envio e recebimento de mensagens

As informações são publicadas periodicamente, com intervalo de aproximadamente 5 segundos. Algumas alterações importantes, como o início ou a interrupção do alarme, também provocam atualizações.

Exemplos de comandos enviados ao ESP32:

| Tópico | Mensagem | Ação |
|---|---|---|
| `despertador/cmd/alarme` | `07:30` | Define o horário do alarme |
| `despertador/cmd/ativar` | `1` | Ativa o alarme |
| `despertador/cmd/ativar` | `0` | Desativa o alarme |
| `despertador/cmd/testar` | `1` | Testa o buzzer |
| `despertador/cmd/parar` | Comando de parada | Interrompe o alarme |

O tópico `despertador/cmd/som` permite selecionar entre cinco padrões sonoros disponíveis no projeto.

## 4. Recursos utilizados na comunicação

### Mensagens Retained

O recurso *Retained* permite que o broker armazene a última mensagem publicada em determinados tópicos. Dessa forma, um dispositivo que se conecta posteriormente pode receber imediatamente o último estado conhecido.

No projeto, esse recurso é utilizado para informações de estado. O tópico de horário não utiliza essa configuração, evitando que um dispositivo receba um horário antigo como se fosse atual.

### Last Will

O recurso *Last Will and Testament* permite que o broker publique automaticamente uma mensagem de desconexão caso o ESP32 perca a conexão inesperadamente.

No projeto, essa mensagem indica que o dispositivo está offline.

### Reconexão automática

O ESP32 realiza novas tentativas de conexão com o broker MQTT em intervalos de aproximadamente 5 segundos.

A rotina de reconexão foi organizada para não prejudicar o funcionamento do despertador. Quando o alarme está tocando, a tentativa de reconexão é suspensa para evitar interferências na execução do buzzer.

## 5. Monitoramento e controle

Para acompanhar a comunicação MQTT, foi utilizado o aplicativo **MyMQTT**, que permite estabelecer conexão com o broker, visualizar mensagens publicadas e enviar comandos aos tópicos inscritos pelo ESP32.

A partir dessa comunicação, é possível acompanhar informações do despertador e controlar determinadas funções remotamente, desde que o dispositivo e o aplicativo estejam conectados à rede local.

## 6. Considerações sobre a implementação

A utilização do MQTT permite separar a aquisição de dados e o controle do despertador da interface física do dispositivo.

Com isso, o projeto pode ser monitorado e controlado por outros clientes MQTT, sem depender exclusivamente do display integrado ou da página Web.

Nesta versão experimental, o broker utiliza a porta `1883`, sem autenticação e sem criptografia. Para uma implementação destinada ao uso comercial, seria necessário adicionar mecanismos de autenticação e comunicação segura, como TLS.
