## 1. Introdução
Este documento apresenta uma análise técnica de um driver desenvolvido para o projeto DevTitans IR, que utiliza um ESP32 com uma interface serial USB CP2102. O driver foi implementado para ser utilizado no kernel Linux e tem a funcionalidade de controlar e monitorar transmissões de infravermelho (IR) através de comandos enviados e recebidos via USB. Este relatório detalha o processo de instalação do driver no AOSP (Android Open Source Project) em um emulador, descreve o funcionamento do código e os componentes principais, e propõe melhorias.

## 2. Instalação do Driver no AOSP
A instalação de drivers no AOSP envolve uma série de passos que devem ser seguidos para garantir a correta configuração, compilação e funcionamento do driver no ambiente Android.

### 2.1. Configurar o Ambiente de Desenvolvimento para o AOSP
Antes de compilar o AOSP, é necessário configurar o ambiente de desenvolvimento com todas as dependências, como compiladores e bibliotecas necessárias para a construção do sistema Android.

### 2.2. Compilar o AOSP com Suporte ao Driver
Após a configuração, é preciso compilar o AOSP para incluir o suporte ao driver USB-serial CP2102. A compilação irá gerar uma imagem do sistema contendo o kernel com suporte ao driver, o qual será utilizado no emulador.

### 2.3. Instalar o Driver no Emulador AOSP
Com a imagem do AOSP gerada, o próximo passo é rodar o emulador e carregar o driver USB-serial no kernel do sistema. O módulo de driver será carregado dinamicamente no emulador.

### 2.4. Configurar e Testar o Driver
Após a instalação do driver, é necessário testar suas funcionalidades. As interações, como a transmissão e recepção de sinais IR, serão validadas com base na resposta do dispositivo ESP32 via USB.

## 3. Estrutura do Código
O código do driver é composto por várias partes que se integram com o subsistema USB do kernel Linux para permitir a comunicação com o dispositivo ESP32. A seguir, são explicadas as principais funções e componentes do driver:

### 3.1. Função usb_probe()
A função usb_probe() é responsável por inicializar a comunicação com o dispositivo assim que ele é conectado à porta USB. Essa função detecta as portas de entrada e saída do dispositivo, configura os buffers de comunicação USB e cria arquivos no sistema de arquivos virtual do kernel (sysfs) para permitir a interação com o dispositivo através de comandos.

A detecção das portas de entrada e saída é feita através de usb_find_common_endpoints().
Os buffers de entrada e saída são alocados dinamicamente usando kmalloc().
Arquivos no sysfs, como /sys/kernel/smart_ir/ir_transmit e /sys/kernel/smart_ir/ir_receive, são criados para permitir o controle do dispositivo via comandos.

### 3.2. Função usb_disconnect()
Quando o dispositivo é desconectado da porta USB, a função usb_disconnect() é chamada para limpar os recursos alocados, remover os arquivos criados no sysfs e garantir que o sistema não mantenha referências ao dispositivo removido.

### 3.3. Função usb_send_cmd()
A função usb_send_cmd() é responsável por enviar comandos para o dispositivo ESP32 e aguardar uma resposta. Ela utiliza o protocolo USB para transmitir mensagens de controle e processa a resposta do dispositivo, que pode incluir valores como frequências de transmissão IR.

Comandos são formatados e enviados via usb_bulk_msg().
Respostas são lidas e comparadas com a resposta esperada.
Se a resposta não for recebida dentro de um número máximo de tentativas, a função retorna erro.
### 3.4. Funções attr_show() e attr_store()
Essas funções são responsáveis por lidar com a leitura e escrita de atributos no sysfs. Quando um arquivo como /sys/kernel/smart_ir/ir_transmit é lido, a função attr_show() é chamada para retornar o valor atual do dispositivo. Quando um valor é escrito nesse arquivo, a função attr_store() é chamada para enviar o novo valor ao dispositivo ESP32 via usb_send_cmd().

attr_show() é usada para ler valores, como o status da transmissão IR.
attr_store() é usada para modificar configurações, como a frequência da transmissão IR.

## 4. Conclusão
Este driver foi projetado para controlar e monitorar um dispositivo ESP32 via USB utilizando um chip CP2102 para comunicação serial. A estrutura do código segue o padrão de desenvolvimento de drivers para o kernel Linux, utilizando a API USB para enviar e receber comandos. O próximo passo é garantir que o driver seja corretamente instalado e testado no emulador AOSP, conforme descrito na seção de instalação.

## 5. Autores
- André Xavier
- Erlon Bié
- Evandro Salvador
