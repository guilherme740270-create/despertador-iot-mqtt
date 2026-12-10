# Despertador Inteligente com ESP32-C3 e MQTT

Projeto de um despertador inteligente desenvolvido utilizando o **ESP32-C3 Super Mini**, com integração de comunicação MQTT, sincronização de horário via NTP, armazenamento de horário em RTC e monitoramento de temperatura e umidade.

## Sobre o projeto

O objetivo é desenvolver um sistema embarcado capaz de realizar o controle de um alarme programável, disponibilizar informações através de comunicação MQTT e manter seu funcionamento mesmo sem conexão com a internet.

## Principais recursos

- Sincronização de horário via NTP.
- Armazenamento de horário utilizando RTC DS1302.
- Comunicação Wi-Fi e MQTT.
- Monitoramento de temperatura e umidade com DHT11.
- Exibição de informações em display OLED.
- Configuração e controle remoto do alarme.
- Interface Web para interação com o sistema.

## Documentação

| Documento | Descrição |
|---|---|
| [Componentes](docs/01-componentes.md) | Materiais e componentes utilizados |
| [Montagem](docs/02-montagem.md) | Ligações e esquemático eletrônico |
| [Comunicação MQTT](docs/03-comunicacao-mqtt.md) | Arquitetura e tópicos MQTT |
| [Funcionamento](docs/04-funcionamento.md) | Lógica e funcionamento do sistema |
| [Instalação](docs/05-instalacao.md) | Bibliotecas e configurações |
| [Melhorias futuras](docs/06-melhorias.md) | Evoluções para uma versão comercial |

## Tecnologias utilizadas

- ESP32-C3 Super Mini
- Arduino IDE
- C/C++
- MQTT
- Mosquitto
- NTP

## Demonstração

*Imagens da montagem e do funcionamento do projeto serão adicionadas aqui.*

## Objetivo acadêmico

Projeto desenvolvido como atividade prática de eletrônica e sistemas embarcados, aplicando conceitos de microcontroladores, comunicação sem fio, automação e integração de sensores.

---

**Desenvolvido como projeto acadêmico utilizando ESP32-C3 Super Mini.**
