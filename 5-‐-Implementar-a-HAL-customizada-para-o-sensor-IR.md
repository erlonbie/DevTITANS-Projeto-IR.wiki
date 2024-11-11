### 1. Objetivo da HAL

A HAL foi desenvolvida com o objetivo de permitir que o sistema Android se comunique diretamente com o dispositivo IR, utilizando uma interface bem definida e segura. A HAL facilita a abstração da complexidade do hardware, permitindo que aplicações Android possam enviar comandos e receber dados do dispositivo IR sem lidar diretamente com os detalhes de implementação do driver USB. 

### 2. Estrutura e Implementação da Interface

#### 2.1 Definição da Interface AIDL

Para definir a interface de comunicação entre o Android e o dispositivo IR, foi criada uma interface AIDL chamada `ISmartIR.aidl`, que contém os métodos necessários para a operação do dispositivo:

- `int transmit()`: Inicia a transmissão de sinais IR.
- `int receive()`: Inicia a recepção de sinais IR.
- `boolean set_transmit(int irTransmitValue)`: Define o valor de transmissão do sinal IR.
- `boolean set_receive(int irReceiveValue)`: Define o valor de recepção do sinal IR.

Esses métodos foram definidos para atender às necessidades de controle do dispositivo, permitindo que a aplicação Android configure e interaja com o dispositivo de forma direta.

#### 2.2 Arquivo de Configuração `Android.bp`

No arquivo `Android.bp`, a interface AIDL foi configurada com os detalhes de implementação, como nome, pacotes, e estabilidade do HAL. Foram habilitadas as implementações para diferentes linguagens no backend (`cpp`, `java`, `ndk`, `rust`), facilitando a integração do HAL em múltiplos ambientes dentro do Android. 

#### Exemplo de Configuração:

```cpp
aidl_interface {
    name: "devtitans.smartir",
    vendor: true,
    srcs: ["devtitans/smartir/*.aidl"],
    stability: "vintf",
    owner: "DevTITANS",
    backend: {
        cpp: { enabled: true },
        java: { enabled: true, sdk_version: "module_current" },
        ndk: { enabled: true },
        rust: { enabled: true },
    },
}
```

### 3. Daemon Binder e Serviço de Comunicações

Para gerenciar a comunicação entre o Android e o dispositivo IR, foi criado um daemon que utiliza o Binder, um mecanismo de IPC (Inter-process Communication) no Android. Esse daemon gerencia as conexões e permite que as chamadas para a HAL sejam executadas no contexto do dispositivo.

O serviço Binder permite que a aplicação interaja com o dispositivo por meio da HAL sem a necessidade de acesso direto ao hardware, promovendo um nível adicional de segurança e isolamento.

### 4. Implementação de Políticas SELinux

Durante o desenvolvimento, identificou-se a necessidade de configurar o SELinux para permitir que o daemon e a HAL operassem corretamente. Inicialmente, ocorreram erros de acesso negado (`avc: denied`) ao tentar utilizar o serviço, indicando que o SELinux estava bloqueando certas operações críticas.

Para resolver esse problema, foram criadas políticas SELinux específicas para conceder permissões de acesso ao daemon e à interface HAL, permitindo a comunicação segura com o dispositivo.

#### Exemplo de Log de Erro

```plaintext
avc: denied { add } for pid=303 uid=0 name=birthdayservice scontext=u:r:birthday_server:s0 tcontext=u:object_r:default_android_service:s0 tclass=service_manager permissive=0
```

As políticas SELinux foram ajustadas para evitar esse tipo de bloqueio, garantindo que apenas o serviço autorizado pudesse acessar o dispositivo IR.

### 5. Problemas e Soluções

Durante a implementação, enfrentamos alguns problemas principais:

1. **Acesso Negado pelo SELinux**: Inicialmente, o serviço não conseguia iniciar devido às restrições do SELinux. A solução foi ajustar as políticas SELinux para permitir que o daemon operasse adequadamente.
   
2. **Compatibilidade com Rust**: O uso de bibliotecas dinâmicas (`dylibs`) no contexto vendor foi um desafio, pois o Android ainda não oferece suporte completo para `vendor-only dylibs`. A solução foi migrar a implementação para o C++ onde possível e ajustar a configuração para utilizar `rust_library` em vez de `dylibs`.

3. **Erros na Comunicação via USB**: Houve necessidade de validação e teste extensivo da comunicação USB para garantir que os comandos enviados pelo HAL fossem recebidos e processados corretamente pelo dispositivo.

### 6. Compilação e Testes

Após implementar as correções, a HAL foi integrada ao sistema Android e buildada com sucesso. Durante os testes, a interface demonstrou ser funcional e estável, respondendo corretamente aos comandos de transmissão e recepção de IR e manipulando corretamente os dados recebidos do dispositivo.

### 7. Conclusão

A implementação da HAL para o dispositivo IR Smart permitiu uma integração eficiente e segura entre o Android e o hardware de controle IR. A utilização de AIDL, SELinux e Binder proporcionou uma camada de abstração que facilita o uso do dispositivo para desenvolvedores Android, ao mesmo tempo que garante a segurança do sistema. As melhorias de segurança implementadas, como as políticas SELinux personalizadas, asseguram que o dispositivo só seja acessado por serviços autorizados, aumentando a confiabilidade do sistema. No final fiz a implementeçãoo em C++

### 7. Conclusão
- Erlon Bié
- Evandro Salvador (WIKI)