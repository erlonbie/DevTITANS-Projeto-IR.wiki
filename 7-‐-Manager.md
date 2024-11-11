

### 1. Introdução

Este relatório descreve o desenvolvimento de um gerenciador de dispositivos para controlar e configurar o sensor infravermelho (IR) em uma plataforma Android. O projeto foi baseado nos conceitos abordados nos Labs 5 a 9 e tem como objetivo desenvolver uma aplicação que permite a integração de um serviço HAL (Hardware Abstraction Layer) com uma biblioteca AIDL (Android Interface Definition Language), visando proporcionar o controle completo sobre o sensor IR, incluindo funcionalidades de transmissão e recepção de sinais. Para validar o funcionamento, também foi criado um aplicativo inicial para realizar testes com o sensor.

### 2. Estrutura do Projeto

O projeto é composto pelos seguintes arquivos e diretórios:

- **SmartIRManager.java**: Classe principal que gerencia a comunicação com o serviço SmartIR via binder. Nesta classe, os métodos para conectar, transmitir e receber dados do sensor são implementados. O gerenciador usa um padrão Singleton, garantindo uma única instância do objeto.
- **Android.bp**: Script de build que define a biblioteca do projeto, configurando as dependências necessárias, como o uso da biblioteca `devtitans.smartir-V1-java` e o arquivo de permissão XML.
- **devtitans.smartirmanager.xml**: Arquivo de permissão que declara a biblioteca `devtitans.smartirmanager` e permite que o Android acesse o framework da biblioteca para realizar operações específicas do sistema.

### 3. Implementação do SmartIRManager

A classe `SmartIRManager` encapsula a lógica de conexão e controle do sensor IR. Ela obtém o binder usando o `ServiceManager` e realiza a interface com o serviço SmartIR. A classe contém métodos como `connect()`, `transmit()`, `receive()`, `set_transmit()`, e `set_receive()`, que permitem ao usuário configurar e manipular o sensor IR de maneira eficaz.

O gerenciador foi projetado para ser facilmente integrável com outras partes do sistema, devido ao uso do padrão Singleton. Essa implementação garante que o sistema tenha uma única instância central para gerenciar o sensor IR, reduzindo a possibilidade de conflitos e melhorando a eficiência do aplicativo.

### 4. Configuração de Build

O arquivo `Android.bp` foi configurado para compilar a biblioteca Java, incluindo a dependência com a biblioteca `devtitans.smartir-V1-java`, gerada a partir do AIDL. Adicionalmente, o arquivo define que a biblioteca será instalada na partição `system_ext`, garantindo acesso aos APIs escondidos necessários para operação de serviços de sistema.

Além disso, o `Android.bp` especifica que o arquivo de permissão `devtitans.smartirmanager.xml` deve ser copiado para a pasta `permissions` do `system_ext/etc`, assegurando que o sistema reconheça e autorize o uso da biblioteca.


### 5. Conclusão

O desenvolvimento do `SmartIRManager` foi concluído com sucesso, integrando a biblioteca AIDL e o serviço HAL para controle do sensor IR em Android. Essa implementação permite o uso completo do sensor, incluindo funcionalidades avançadas como transmissão e recepção de dados. A arquitetura do sistema foi planejada para ser modular e escalável, facilitando futuras expansões ou adaptações.

Os testes iniciais realizados com o aplicativo confirmam o funcionamento esperado do gerenciador, demonstrando que o `SmartIRManager` é capaz de comunicar-se efetivamente com o serviço SmartIR. Esse projeto estabelece uma base sólida para futuros desenvolvimentos que envolvam a manipulação de sensores em Android, destacando-se pela clareza na organização do código e pela facilidade de uso proporcionada ao desenvolvedor.

### 5. Autores
- Erlon Bié
- Evandro Salvador (WIKI)
- Wadrian Araujo
