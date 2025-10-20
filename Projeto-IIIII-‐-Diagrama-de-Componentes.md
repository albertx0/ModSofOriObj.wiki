# 4. Diagrama de Componentes

Este diagrama captura a **arquitetura física** do sistema, mostrando como o software é organizado em ficheiros, bibliotecas e bases de dados. Ele ilustra os blocos de construção reais que compõem os módulos **UEg (Gerenciamento)** e **UEv (Votação)**.

```mermaid
graph TD
    subgraph "Módulo de Gerenciamento (UEg)"
        direction TB
        C1["<<executable>>\nAdminWebApp.war"] --> C2["<<library>>\nUEg_Logic.jar"]
        C2 --> C3["<<database>>\nElectionDB"]
    end

    subgraph "Módulo de Votação (UEv)"
        direction TB
        C4["<<executable>>\nUrnaApp.exe"] --> C5["<<file>>\nLocalData.db"]
    end

    %% Relações entre os Módulos
    C2 -- "1. Carrega dados" --> C4
    C4 -- "2. Envia resultados" --> C2

    %% Estilos com texto preto para garantir legibilidade
    style C1 fill:#cde4ff,stroke:#6495ED,color:#000
    style C2 fill:#cde4ff,stroke:#6495ED,color:#000
    style C3 fill:#cde4ff,stroke:#6495ED,color:#000
    style C4 fill:#d8bfd8,stroke:#9370DB,color:#000
    style C5 fill:#d8bfd8,stroke:#9370DB,color:#000
```

### Descrição da Arquitetura

A arquitetura do sistema foi desenhada para refletir a clara separação de responsabilidades entre os dois módulos principais, garantindo segurança e a operação autónoma da urna.

#### Arquitetura do Módulo UEg (Gerenciamento)
O UEg foi modelado com uma **arquitetura de 3 camadas (3-tier)**, uma abordagem padrão para sistemas de gestão robustos:
* **`AdminWebApp.war` (`<<executable>>`):** Representa a camada de **Apresentação**. É uma aplicação web que disponibiliza a interface gráfica para o `Administrador`. Ela é responsável por apresentar os dados e capturar as ações do utilizador.
* **`UEg_Logic.jar` (`<<library>>`):** Representa a camada de **Lógica de Negócio**. Esta biblioteca contém o "cérebro" do sistema, com as regras de negócio para gerir candidatos, eleitores e a apuração. A aplicação web depende desta camada para executar todas as operações.
* **`ElectionDB` (`<<database>>`):** Representa a camada de **Dados**. É a base de dados central onde todas as informações da eleição são armazenadas de forma persistente.

#### Arquitetura do Módulo UEv (Votação)
A UEv foi modelada como uma aplicação **autónoma e autocontida**, um requisito fundamental do projeto:
* **`UrnaApp.exe` (`<<executable>>`):** É a aplicação executável que roda diretamente no hardware da urna. Ela contém toda a lógica necessária para o processo de votação, desde a autenticação do eleitor até ao registo dos votos.
* **`LocalData.db` (`<<file>>`):** É um ficheiro de base de dados local. Este componente é crucial, pois armazena a cópia dos dados dos candidatos e eleitores necessários para a votação e regista os votos de forma segura. Isto permite que a urna funcione de forma **offline**, sem necessidade de uma ligação constante ao servidor central.

#### Relação entre os Módulos
As setas entre os módulos representam o fluxo de dados em momentos específicos:
1.  **Carrega dados:** Antes da eleição, a lógica do UEg (`UEg_Logic.jar`) envia a configuração da eleição para a aplicação da urna (`UrnaApp.exe`).
2.  **Envia resultados:** Após o fim da votação, a `UrnaApp.exe` envia o seu pacote de resultados de volta para o `UEg_Logic.jar` para a apuração centralizada.