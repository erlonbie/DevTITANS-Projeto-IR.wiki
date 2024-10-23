### 1. Introdução
Este relatório técnico descreve o desenvolvimento de uma biblioteca C++ chamada *SmartIr*, que visa facilitar a comunicação com um driver instalado no kernel do sistema operacional Android, responsável por um dispositivo de infravermelho (IR). O driver cria arquivos no diretório /sys/kernel/smart_ir/, permitindo a leitura e escrita de valores que controlam as funções de transmissão e recepção do sinal infravermelho. Este projeto também inclui a funcionalidade de simulação caso o dispositivo físico não esteja disponível, com a opção de habilitar a simulação via propriedades do sistema.

### 2. Objetivo
O objetivo principal é criar uma biblioteca que permita a comunicação com o driver de infravermelho de forma simplificada e eficiente. A biblioteca deve fornecer interfaces para a leitura e escrita de sinais IR, bem como suportar valores simulados quando o dispositivo não estiver fisicamente conectado.

### 3. Especificações e Funcionalidades

#### 3.1 Conexão e Detecção do Dispositivo
A biblioteca detecta a presença do dispositivo verificando se o diretório /sys/kernel/smart_ir/ existe. Caso o dispositivo não esteja presente, a biblioteca permite o uso de valores simulados se a propriedade devtitans.smart_ir.allow_simulated estiver habilitada no sistema Android.

#### 3.2 Leitura e Escrita de Sinais
A biblioteca implementa métodos para ler e escrever valores nos arquivos criados pelo driver:
- *Transmissão de Sinais*: A função transmit() lê o valor do arquivo /sys/kernel/smart_ir/ir_transmit e retorna o valor transmitido.
- *Recepção de Sinais*: A função receive() lê o valor do arquivo /sys/kernel/smart_ir/ir_receive e retorna o valor recebido.

#### 3.3 Simulação de Valores
Se o dispositivo físico não estiver conectado, valores simulados podem ser utilizados. A simulação é ativada pela propriedade devtitans.smart_ir.allow_simulated, permitindo que a biblioteca gere valores fictícios para testes e desenvolvimento sem a necessidade do hardware real.

### 4. Estrutura do Projeto

#### 4.1 smart_ir_lib.h
Este arquivo contém a definição da classe SmartIr, responsável por encapsular as funções de comunicação com o driver. Ele define os métodos principais para conectar ao dispositivo, transmitir e receber sinais, além de manipular os arquivos do sistema de arquivos.

#### 4.2 smart_ir_lib.cpp
Este arquivo contém a implementação dos métodos definidos no cabeçalho. Ele inclui as lógicas de leitura e escrita de arquivos, tratamento de simulação e conexão com o dispositivo real via sistema de arquivos.

#### 4.3 Android.bp
O arquivo Android.bp configura a compilação da biblioteca no ambiente Android. Ele define o uso das bibliotecas do sistema Android, como libbase, e garante que os headers necessários sejam exportados para outros módulos que dependam da biblioteca.

### 5. *Metodologia de Desenvolvimento*

#### 5.1 Criação da Biblioteca
A primeira etapa foi criar uma biblioteca C++ que encapsulasse o acesso ao driver de infravermelho. As funções de leitura e escrita foram implementadas para se comunicar com os arquivos no diretório /sys/kernel/smart_ir/, garantindo uma interface de fácil utilização.

#### 5.2 Simulação
Para suportar ambientes de desenvolvimento sem o hardware disponível, foi implementada a funcionalidade de simulação. Esta funcionalidade é controlada pela propriedade devtitans.smart_ir.allow_simulated, e permite que valores fictícios sejam usados no lugar dos valores reais do dispositivo.

#### 5.3 Testes
Foram realizados testes básicos para garantir que a biblioteca pudesse ler e escrever corretamente nos arquivos do sistema. Os valores simulados também foram verificados para assegurar que o código pudesse funcionar em ambos os modos, real e simulado.

### 6. *Conclusão
A biblioteca *SmartIr* foi projetada para ser uma interface simples e eficaz para a comunicação com o driver de infravermelho no kernel. Além disso, sua capacidade de operar em modo simulado a torna adequada para desenvolvimento em ambientes onde o hardware ainda não está disponível.

### 7. Autores
- Erlon Bié
- Evandro Salvador
- Lucas Batista
