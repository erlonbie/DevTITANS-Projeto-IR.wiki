### 1. Introdução
Este relatório documenta o desenvolvimento e teste de um protótipo de acionamento de um semáforo LED controlado por um ESP32. O sistema utiliza sensores infravermelhos para detectar sinais e acionar o semáforo, com a comunicação entre os sensores e o ESP32 feita via monitor serial, utilizando comandos em hexadecimal.

### 2. Objetivos
Desenvolver um sistema de controle de semáforo LED utilizando ESP32. Integrar sensores infravermelhos para acionar o sistema de controle. Testar a comunicação via monitor serial utilizando comandos hexadecimal.

### 3. Materiais e Ferramentas
- ESP32
- Sensores Infravermelhos (Emissor e Receptor)
- Semáforo LED (com LEDs vermelho, amarelo e verde)
- Protoboard
- Jumpers
- Cabo USB para alimentação
- Software de programação (Arduino IDE)
- Serial Monitor (para envio de comandos)

### 4. Etapas do Desenvolvimento

#### 4.1. Escolha dos Sensores
Os sensores escolhidos foram infravermelhos para permitir a detecção de obstáculos ou sinais à distância. Estes sensores são capazes de emitir e receber sinais, acionando o semáforo com base nos comandos recebidos.

#### 4.2. Esquematização do Circuito
O circuito foi projetado para conectar os sensores ao ESP32. Utilizou-se uma protoboard para o desenvolvimento do protótipo, conforme mostrado na imagem. O semáforo LED foi conectado ao ESP32 por meio de jumpers, juntamente com os sensores infravermelhos, seguindo o diagrama de ligação abaixo:

FOTO DO ESQUEMATICO DO CIRCUITO

![image](https://github.com/user-attachments/assets/aee3b7b3-3603-4f76-995f-2abc3ea3d7d8)

![image](https://github.com/user-attachments/assets/f0915a4b-9832-471d-b5be-73a3c7ca2664)


#### 4.3. Montagem do Circuito
A montagem foi realizada em uma protoboard, com o ESP32 conectado aos sensores e ao semáforo LED. Jumpers foram utilizados para interligar os componentes.

#### 4.4. Programação do ESP32
O ESP32 foi programado utilizando a IDE Arduino para controlar os LEDs do semáforo com base nos dados recebidos pelos sensores infravermelhos. O código foi configurado para que o semáforo alterasse as cores de acordo com os sinais dos sensores e comandos enviados via monitor serial em formato hexadecimal.

#### 4.5. Testes de Comunicação
Testes foram realizados para verificar a comunicação entre o ESP32 e os sensores. O monitor serial foi utilizado para enviar comandos em hexadecimal, acionando o semáforo de acordo com as leituras do sensor.

### 3 5. Resultados Obtidos

#### 5.1. Protótipo do Emissor/Receptor
A implementação do emissor e receptor infravermelho foi concluída com sucesso. O sistema foi capaz de detectar sinais e enviar comandos para acionar o semáforo LED, alterando as cores conforme programado.

#### 5.2. Comunicação via Serial
Os comandos em hexadecimal foram enviados com sucesso pelo monitor serial, resultando no acionamento adequado dos LEDs. O comportamento esperado foi observado, com o semáforo alternando entre os estados (vermelho, amarelo, verde) conforme o código implementado.

### 6. Considerações Finais
O protótipo do semáforo controlado por ESP32 com sensores infravermelhos foi bem-sucedido. A comunicação entre os sensores e o ESP32 funcionou corretamente, e o acionamento do semáforo via comandos hexadecimal foi validado. O próximo passo será ajustar o hardware e o software para melhorar a precisão e confiabilidade das leituras dos sensores.

### 7. Autores
- Evandro Salvador 
- Lucas Batista