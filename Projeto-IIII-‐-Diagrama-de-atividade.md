# 6. Diagramas de Atividade

Estes diagramas modelam os fluxos de trabalho do sistema, mostrando a sequência de atividades e as responsabilidades de cada ator ou módulo.

---

### 1. Diagrama de Atividade: Processo do Sistema Eleitoral (Fim a Fim)

Este diagrama oferece uma visão macro de todo o fluxo de trabalho da eleição, desde a configuração inicial pelo `Administrador` até a apuração final dos resultados. Ele utiliza raias (swimlanes) para mostrar claramente a responsabilidade de cada ator e módulo do sistema.

```mermaid
graph TD
    %% Definição das Raias
    subgraph Administrador
        direction LR
        A_Inicio(Início) --> A_Config(Configura Eleição)
        A_Config --> A_Carga(Comanda Carga de Dados nas UEvs)
        A_Carga --> A_InicioVotacao(Habilita Início da Votação)
        A_FimVotacao(Encerra Período de Votação) --> A_GeraRelatorio(Gera Relatórios Finais)
        A_GeraRelatorio --> A_Fim(Fim)
    end

    subgraph "UEg (Módulo de Gerenciamento)"
        direction LR
        G_Config(Cadastra Candidatos, Eleitores e Cargos)
        G_Apura(Recebe e Consolida Resultados) --> G_Totaliza(Totaliza Votos)
    end

    subgraph "UEv (Módulo de Votação)"
        direction LR
        V_RecebeCarga(Recebe Dados e Inicializa)
        V_LoopVotacao(Loop de Votação)
        V_Encerra(Finaliza Votação e Gera Boletim) --> V_Transmite(Transmite Resultados)
    end

    subgraph Eleitor
        direction LR
        E_Vota(Eleitores Votam)
    end

    %% Conexões entre as Raias
    A_Config --> G_Config
    G_Config --> A_Carga
    A_Carga --> V_RecebeCarga
    A_InicioVotacao --> E_Vota
    E_Vota --> V_LoopVotacao
    V_LoopVotacao -- Período de Votação --> A_FimVotacao
    A_FimVotacao --> V_Encerra
    V_Transmite --> G_Apura
    G_Totaliza --> A_GeraRelatorio

    %% Estilos
    style A_Inicio fill:#000,stroke:#000,stroke-width:2px
    style A_Fim fill:#000,stroke:#000,stroke-width:2px
```

---

### 2. Diagrama de Atividade: Processo de Cadastro de Candidatos

Este diagrama foca especificamente no fluxo de trabalho para cadastrar um novo candidato, detalhando as ações do `Administrador` e as validações realizadas pelo sistema `UEg`, como a verificação de duplicidade.

```mermaid
graph TD
    %% Definição das Raias
    subgraph Administrador
        A_Inicio(Início) --> A_Solicita(Solicita Adição de Novo Candidato)
        A_Solicita --> A_Informa(Informa Dados do Candidato)
        A_Resultado{Resultado} --> A_Fim(Fim)
    end

    subgraph "UEg (Módulo de Gerenciamento)"
        G_Recebe(Recebe Solicitação)
        G_Valida{Número Duplicado?}
        G_Valida -- "[Sim]" --> G_NotificaErro(Notifica Erro de Duplicidade)
        G_Valida -- "[Não]" --> G_Cadastra(Cadastra Candidato no Sistema)
        G_Cadastra --> G_Confirma(Confirma Cadastro)
    end
    
    %% Conexões entre as Raias
    A_Informa --> G_Recebe
    G_Recebe --> G_Valida
    G_NotificaErro --> A_Resultado
    G_Confirma --> A_Resultado

    %% Estilos
    style A_Inicio fill:#000,stroke:#000,stroke-width:2px
    style A_Fim fill:#000,stroke:#000,stroke-width:2px
```

---

### 3. Diagrama de Atividade: Processo de Votação na UEv

Este diagrama detalha o fluxo de votação do ponto de vista da **urna (`UEv`)**, um processo crítico e autônomo. Ele mostra como a `UEv` interage com o `Eleitor`, valida sua identidade e registra o voto para múltiplos cargos em um loop.

```mermaid
graph TD
    %% Definição das Raias
    subgraph Eleitor
        E_Inicio([Início]) --> E_DigitaID[Dígita Número de Inscrição]
        E_Decisao{Votação Liberada?}
        E_DigitaVoto[Dígita Voto do Cargo] --> E_Confirma[Confirma Voto]
        E_Loop{Votar no Próximo Cargo?}
        E_Loop -- "Sim" --> E_DigitaVoto
        E_FimSessao[Visualiza Mensagem FIM] --> E_Fim([Fim])
    end

    subgraph "UEv (Módulo de Votação)"
        V_RecebeID[Recebe Inscrição] --> V_Valida[Valida Eleitor]
        V_Valida --> V_Decisao{Eleitor Válido e Apto?}
        V_Decisao -- "Não" --> V_Recusa[Exibe Mensagem de Erro]
        V_Decisao -- "Sim" --> V_Libera[Libera Urna para Votação]
        V_Registra[Registra Voto do Cargo]
        V_Encerra[Encerra Sessão do Eleitor]
    end

    %% Conexões entre as Raias
    E_DigitaID --> V_RecebeID
    V_Recusa --> E_Decisao
    V_Libera --> E_Decisao
    E_Decisao -- "Sim" --> E_DigitaVoto
    E_Confirma --> V_Registra
    V_Registra --> E_Loop
    E_Loop -- "Não" --> V_Encerra
    V_Encerra --> E_FimSessao

    %% Estilos
    style E_Inicio fill:#000,stroke:#000,stroke-width:2px,color:#fff
    style E_Fim fill:#000,stroke:#000,stroke-width:2px,color:#fff
```