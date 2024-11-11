### Problemática

Problema: Em ambientes corporativos, industriais ou residenciais, há uma crescente demanda por soluções de automação e controle remoto mais integrados, especialmente em locais onde o acesso físico aos controles remotos não é sempre conveniente ou eficiente. Isso limita a flexibilidade no gerenciamento desses dispositivos e pode ser uma barreira para a implementação de soluções inteligentes de automação.
Solução proposta: Este projeto visa oferecer uma solução prática e acessível, permitindo que dispositivos que utilizam infravermelho sejam controlados por sistemas centralizados, como um smartphone. 

### Ideias e Soluções

A ideia principal deste projeto é controlar dispositivos eletrônicos que utilizam sinais infravermelhos (IR), como ar-condicionados, televisores e outros aparelhos domésticos. Utilizando o ESP32 WROOM e módulos de receptor e emissor IR, podemos replicar e enviar os comandos IR específicos de cada dispositivo.
Essa solução é eficiente porque permite integrar o controle desses dispositivos a um sistema centralizado, como um aplicativo de automação residencial, oferecendo conveniência e flexibilidade. Com isso, é possível ligar, desligar e ajustar funções do ar-condicionado, como temperatura e modo de operação, diretamente por meio do ESP32 e um smartphone, dispensando a necessidade do controle remoto físico.

### Objetivo 

O objetivo é criar um protótipo de sensor infravermelho usando esp32 e conecta-lo no android passando por todas as camadas. Para auxiliar a equipe na divisão de tarefas, segue as seguintes atividades obrigatórias:

Protótipo esp32 + sensores Driver do protótipo Instalação do driver no AOSP (Emulador) Biblioteca do dispositivo segundo o Lab 5-5 (Emulador) Implementar a HAL customizada para o sensor IR Lab 5-7 (Emulador) Cliente da HAL e aplicativo Inicial Lab 5-8 (Emulador) Manager Lab 5-9 (Emulador) Aplicativo Final (Emulador) Fica a critério da equipe as funcionalidades do aplicativo final, mas no mínimo ele deve ser capaz de enviar um comando para ligar/desligar um dispositivo

## Links para as páginas:

- [1 ‐ Protótipo esp32 sensores](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/1-%E2%80%90-Prot%C3%B3tipo-esp32---sensores)
- [2 ‐ Driver do protótipo](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/2-%E2%80%90-Driver-do-prot%C3%B3tipo)
- [3 ‐ Instalação do driver no AOSP (Emulador)](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/3-%E2%80%90-Instala%C3%A7%C3%A3o-do-driver-no-AOSP-(Emulador))
- [4 ‐ Biblioteca do dispositivo](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/4-%E2%80%90-Biblioteca-do-dispositivo)
- [5 ‐ Implementar a HAL customizada para o sensor IR](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/5-%E2%80%90-Implementar-a-HAL-customizada-para-o-sensor-IR)
- [6 ‐ Cliente da HAL)](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/6-%E2%80%90-Cliente-da-HAL)
- [7 ‐ Manager e Aplicativo Inicial](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/7-%E2%80%90-Manager-e-Aplicativo-Inicial)
- [8 ‐ Aplicativo Final (Emulador)
](https://github.com/erlonbie/DevTITANS-Projeto-IR/wiki/8-%E2%80%90-Aplicativo-Final-(Emulador))


## Autores:
- André Xavier
- Erlon Bié
- Evandro Salvador
- Lucas Batista
- Wadrian Araújo