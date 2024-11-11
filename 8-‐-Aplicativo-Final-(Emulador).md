### 1. Introdução

O projeto IRApp consiste em um aplicativo desenvolvido para gerenciar comandos de dispositivos utilizando tecnologia de controle remoto infravermelho (IR). O objetivo principal é possibilitar a criação, armazenamento e envio de comandos IR por meio de uma interface intuitiva e fácil de usar. O aplicativo foi estruturado com o objetivo de permitir a futura integração com uma biblioteca específica para emissão e recepção de sinais IR, sendo que atualmente já permite a criação de comandos, persistência de dados e controle básico de dispositivos.

Este relatório descreve a arquitetura, implementação da interface, armazenamento de dados e o funcionamento geral do aplicativo IRApp.

### 2. Estrutura de Arquivos

A estrutura de pastas do projeto IRApp apresenta organização modular, dividindo-se em diretórios que contêm os arquivos necessários para a interface, a lógica de negócio e a persistência de dados. Destacam-se os seguintes diretórios:

- **java/com/wax/irapp**: Contém os arquivos principais de lógica e estruturação do app, incluindo o `IRCommandAdapter`, `IRCommandDAO`, `IRCommandDatabase`, e `IRCommandRepository`. Esses arquivos permitem que o aplicativo gerencie e armazene comandos de forma eficiente.
- **res/layout**: Contém os arquivos XML que definem a interface visual do aplicativo, incluindo `activity_main.xml` e `activity_add_ir_command.xml`, responsáveis pelo layout da tela principal e pela tela de adição de comandos, respectivamente.
- **res/drawable e mipmap**: Contêm ícones e imagens utilizados na interface do aplicativo.

### 3. Interface do Usuário

A interface do IRApp foi projetada para ser simples e funcional. A tela principal exibe uma lista de comandos IR salvos, com um campo de busca para facilitar a localização dos comandos. Um botão de ação flutuante permite ao usuário adicionar novos comandos rapidamente.

- **Tela Principal (activity_main.xml)**: Exibe a lista de comandos IR em um `RecyclerView`, permitindo que o usuário visualize os comandos previamente configurados. Um `SearchView` foi implementado para facilitar a busca de comandos na lista.
- **Tela de Adição de Comando (activity_add_ir_command.xml)**: Inclui um campo de texto para o título do comando, uma barra de progresso para indicar o processo de registro e uma mensagem de confirmação para informar o usuário quando o comando é salvo com sucesso.

![image](https://github.com/user-attachments/assets/7be2f4f6-050e-4977-9226-dd21bf8ba35b)

### 4. Persistência de Dados

O aplicativo implementa a persistência de dados utilizando uma abordagem baseada em banco de dados local. Através do `IRCommandDAO` e do `IRCommandDatabase`, os comandos IR são armazenados e recuperados conforme necessário, garantindo que o usuário não perca as configurações ao fechar o aplicativo.

### 5. Integração com Biblioteca IR

Embora a funcionalidade de envio e recebimento de comandos IR ainda dependa da implementação da biblioteca específica, o aplicativo foi estruturado para facilitar essa integração. Uma classe `IRCommandAdapter` foi desenvolvida para permitir que os comandos sejam facilmente enviados quando a funcionalidade estiver disponível.

### 6. Requisitos de Implementação

Os requisitos identificados incluem:
- **Controle IR**: O aplicativo deve permitir o envio e o recebimento de comandos IR.
- **Persistência de Dados**: O aplicativo deve armazenar os comandos localmente para uso futuro.
- **Interface Intuitiva**: A interface deve ser fácil de navegar e oferecer uma experiência agradável ao usuário.

### 7. Conclusão

O IRApp cumpre com os requisitos iniciais ao oferecer uma plataforma intuitiva e funcional para gerenciar comandos IR. Com uma estrutura modular e bem organizada, o aplicativo está pronto para a integração com a biblioteca de emissão e recepção de sinais IR.

### 8. Autores

- Evandro Salvador (WIKI)
- Wadrian Araujo
