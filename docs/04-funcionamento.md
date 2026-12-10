# Funcionamento do Sistema

O despertador inteligente foi desenvolvido utilizando o microcontrolador **ESP32-C3 Super Mini**, responsável por gerenciar os sensores, o relógio, o alarme, o display e as comunicações sem fio.

O sistema combina diferentes recursos, como sincronização de horário via NTP, armazenamento de informações no RTC DS1302, comunicação MQTT e uma página Web para monitoramento e controle remoto.

## 1. Inicialização do sistema

Ao ser ligado, o ESP32-C3 executa uma sequência de inicialização para preparar os componentes e estabelecer as conexões necessárias.

As principais etapas são:

1. Inicialização do display OLED, sensor DHT11, RTC DS1302 e demais recursos.
2. Leitura do horário armazenado no RTC DS1302, permitindo que o sistema tenha uma referência de tempo mesmo antes de estabelecer conexão com a internet.
3. Tentativa de conexão com a rede Wi-Fi.
4. Sincronização do horário por meio de um servidor NTP, quando disponível.
5. Atualização do RTC com o horário obtido pela sincronização.
6. Estabelecimento da conexão com o broker MQTT, hospedado na TV Box.

Caso não seja possível obter o horário pela rede, o sistema utiliza o horário armazenado no RTC, desde que ele já esteja configurado corretamente.

## 2. Gerenciamento de horário

O projeto utiliza duas fontes de horário: o protocolo NTP e o módulo RTC DS1302.

**NTP (Network Time Protocol):**

Permite sincronizar a data e a hora do sistema por meio de um servidor de horário conectado à rede. Quando a sincronização é realizada com sucesso, o horário obtido também é armazenado no RTC.

**RTC DS1302:**

É responsável por manter o horário mesmo quando o ESP32 está desligado, utilizando uma bateria de reserva. Dessa forma, o despertador pode continuar funcionando sem depender constantemente de uma conexão Wi-Fi.

O sistema prioriza o horário obtido pelo NTP quando disponível, utilizando o RTC como referência alternativa.

## 3. Monitoramento dos sensores

O sensor DHT11 é utilizado para obter informações sobre a temperatura e a umidade do ambiente.

Essas informações são processadas pelo ESP32 e disponibilizadas para visualização no display e na interface de monitoramento.

Os dados também fazem parte das informações enviadas pelo protocolo MQTT, permitindo o acompanhamento remoto das variáveis do ambiente.

## 4. Funcionamento do alarme

O alarme é gerenciado pelo ESP32 com base no horário atual e nas configurações armazenadas no sistema.

O usuário pode:

- Definir o horário em que deseja que o alarme seja acionado.
- Ativar ou desativar o alarme.
- Selecionar entre cinco padrões sonoros diferentes.
- Interromper o alarme quando ele estiver tocando.

Quando o horário configurado é atingido e o alarme está ativado, o ESP32 aciona o buzzer ativo, reproduzindo o padrão sonoro selecionado.

O alarme pode ser interrompido pela página Web, por meio de um comando MQTT ou pelo botão BOOT integrado à placa.

As configurações do alarme são armazenadas na memória não volátil (NVS), permitindo que sejam mantidas mesmo após o desligamento ou reinicialização do dispositivo.

## 5. Interface Web

O ESP32 também disponibiliza uma página Web para monitoramento e controle do despertador.

Por meio de um navegador conectado à mesma rede Wi-Fi, o usuário pode acessar o endereço IP disponibilizado pelo microcontrolador.

A interface permite visualizar informações como:

- Data e horário atual.
- Temperatura e umidade do ambiente.
- Origem do horário utilizado (NTP ou RTC).
- Estado de ativação do alarme.
- Configurações e controles do alarme.

A página Web funciona paralelamente à comunicação MQTT, oferecendo uma alternativa para interagir com o dispositivo.

## 6. Funcionamento da comunicação MQTT

A comunicação MQTT permite que o despertador envie informações e receba comandos de outros dispositivos conectados à rede local.

O ESP32 publica periodicamente informações sobre o sistema no broker hospedado na TV Box. Também recebe comandos para modificar configurações e controlar determinadas funções do alarme.

Essa comunicação permite realizar o monitoramento e o controle remoto sem depender exclusivamente da interface física do despertador.

## 7. Operação sem conexão com a rede

Uma das características do projeto é a capacidade de continuar funcionando mesmo quando não existe conexão Wi-Fi disponível.

Nessa situação:

- O horário é obtido pelo RTC DS1302.
- O display continua apresentando as informações disponíveis.
- O alarme continua funcionando normalmente.
- Os controles físicos, como o botão BOOT, permanecem disponíveis.

Entretanto, recursos que dependem da rede, como a página Web, a sincronização NTP e a comunicação MQTT, ficam indisponíveis até que a conexão seja restabelecida.

O ESP32 realiza novas tentativas de conexão Wi-Fi periodicamente, permitindo recuperar a comunicação quando a rede volta a ficar disponível.

## 8. Resumo do funcionamento

De maneira geral, o sistema realiza o gerenciamento do horário, a leitura dos sensores, a atualização das informações no display e o controle do alarme.

A comunicação Wi-Fi permite a sincronização do horário e o acesso à interface Web, enquanto o MQTT possibilita o monitoramento e o controle remoto por meio de um broker externo.

A utilização do RTC DS1302 garante uma referência de horário independente da conexão com a internet, permitindo que a função principal do despertador continue disponível mesmo em situações de indisponibilidade da rede.
