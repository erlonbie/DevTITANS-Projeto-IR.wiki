### 1. Introdução
Este relatório descreve o processo de desenvolvimento de um driver Linux para o ESP32 utilizando o chip CP2102 (USB-Serial), com foco na comunicação com sensores de infravermelho (IR). O driver permite o envio e recebimento de comandos para o dispositivo ESP32 e disponibiliza uma interface de usuário no sistema de arquivos Linux, dentro do diretório /sys/kernel/smart_ir/.

### 2. Objetivos
Os principais objetivos deste projeto incluem:
1. Estudo da interface de comunicação entre o ESP32 e o sensor de infravermelho.
2. Desenvolvimento de um driver que permita a comunicação via USB com o ESP32.
3. Implementação de funções básicas para inicialização, leitura e escrita de dados.
4. Testes do driver no hardware para garantir a correta leitura de dados.
5. Depuração e otimização do driver.
6. Documentação completa do driver e suas funcionalidades.

### 3. Interface de Comunicação e Protocolo de Dados
O driver utiliza o chip CP2102 para realizar a comunicação serial via USB com o ESP32. O protocolo de dados implementado no driver segue um modelo de envio de comandos e espera de respostas:
- *Comandos de Envio*: O driver envia comandos específicos para o ESP32, como SET_IR_TRANSMIT ou GET_IR_RECEIVE, via comunicação USB utilizando pacotes de dados em bulk.
- *Recepção de Respostas*: Após enviar o comando, o driver aguarda a resposta do dispositivo em um formato específico (RES <comando>), contendo o valor resultante do comando solicitado.

### 4. Desenvolvimento do Driver
#### 4.1. Estruturação do Driver
O driver foi estruturado em torno das funções básicas de inicialização, leitura e escrita de dados:
- **Função usb_probe**: É executada quando o dispositivo é conectado à porta USB. Identifica as portas de entrada e saída USB, configura os buffers de comunicação e cria arquivos no diretório /sys/kernel/smart_ir/ para interação com o sistema.
- **Função usb_disconnect**: Executada quando o dispositivo é desconectado, liberando os recursos alocados e removendo os arquivos criados.
- **Funções attr_show e attr_store**: Responsáveis por lidar com a leitura e escrita nos arquivos criados em /sys/kernel/smart_ir/. A função attr_show lê dados do dispositivo, enquanto attr_store envia comandos e parâmetros para o ESP32.

#### 4.2. Comandos USB
A função usb_send_cmd é o núcleo da comunicação com o ESP32. Ela permite:
- Enviar comandos específicos para o dispositivo via USB.
- Receber e processar a resposta do dispositivo, verificando se a resposta corresponde ao comando enviado.

#### 4.3. Gerenciamento de Arquivos no Sistema de Arquivos
O driver cria dois arquivos:
- *ir_transmit*: Para o envio de comandos relacionados à transmissão de sinais IR.
- *ir_receive*: Para a recepção de dados de sensores IR.

Esses arquivos podem ser lidos ou escritos diretamente pelo usuário usando comandos como cat e echo. Por exemplo:
bash
cat /sys/kernel/smart_ir/ir_transmit
echo "100" > /sys/kernel/smart_ir/ir_transmit


### 5. Testes no Hardware
O driver foi testado com um dispositivo ESP32 conectado via USB, e os comandos foram enviados e processados com sucesso. Durante os testes, os seguintes pontos foram verificados:
- Correta comunicação e inicialização do dispositivo.
- Resposta esperada para os comandos enviados.
- Capacidade de leitura e escrita nos arquivos criados em /sys/kernel/smart_ir/.

### 6. Depuração e Otimização
Durante o desenvolvimento, foram realizadas as seguintes otimizações:
- *Gestão de Buffers*: A alocação e liberação de buffers de entrada e saída USB foi otimizada para garantir o uso eficiente da memória.
- *Tratamento de Erros*: Mecanismos de tratamento de erros foram incluídos para capturar falhas na comunicação USB e reportar mensagens adequadas via printk.

### 7. Documentação
O driver foi documentado para facilitar sua manutenção e futuras melhorias. Cada função possui comentários explicativos sobre seu propósito e funcionamento. Além disso, o código foi modularizado para simplificar a adição de novos comandos ou funcionalidades.

### 8. Conclusão
O desenvolvimento deste driver permitiu a comunicação eficiente entre um dispositivo ESP32 e um sistema Linux via USB, utilizando o chip CP2102. O driver oferece uma interface simples e poderosa para envio e recepção de dados de sensores IR, com suporte a leitura e escrita via arquivos do sistema. A implementação foi testada com sucesso, atendendo aos objetivos propostos.

### 9. Autores
- André Xavier
- Erlon Bié
- Evandro Salvador