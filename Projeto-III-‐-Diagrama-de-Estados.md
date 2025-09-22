# Diagramas de Estados

---

### Diagrama de Estados da Classe `Candidato`
Este diagrama mostra o processo de verificação. O objeto só transita para o estado "Cadastrado" se a condição de ser um número único for satisfeita.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Verificando_Dados: [Admin. solicita cadastro] / novoCandidato()
    
    Verificando_Dados --> Cadastrado: [Número único para o cargo]
    Verificando_Dados --> [*]: [Número duplicado] / reportarErro()

    Cadastrado --> [*]: Fim da apuração

    state Verificando_Dados {
        description: Estado transitório onde o sistema<br>valida os dados do novo candidato,<br>principalmente a unicidade do número.
    }
```

---

### Diagrama de Estados da Classe `Eleitor`
Assim como o `Candidato`, o `Eleitor` tem um estado de verificação para garantir que o documento não seja duplicado antes de ser efetivamente cadastrado.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> Verificando_Cadastro: [Admin. solicita cadastro] / novoEleitor()

    Verificando_Cadastro --> Apto_para_Votar: [Documento único]
    Verificando_Cadastro --> [*]: [Documento duplicado] / reportarErro()
    
    Apto_para_Votar --> Votou : [Voto confirmado na UEv] / marcarComoVotou()
    
    Votou --> [*] : Fim do processo para este eleitor
```

---

### Diagrama de Estados da Classe `UEv`
 Se a UEv não consegue enviar os resultados, ela permanece no estado `Votação Encerrada` e pode tentar novamente (auto-transição).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Registrada : UEv cadastrada no UEg
    
    Registrada --> Pronta_para_Votacao: [Admin. carrega dados] / carregarDadosEleicao()
    
    Pronta_para_Votacao --> Em_Votacao: Início do período eleitoral
    
    Em_Votacao --> Votacao_Encerrada: Fim do período eleitoral
    
    Votacao_Encerrada --> Resultados_Transmitidos: [Comunicação OK] / enviarResultados()
    Votacao_Encerrada --> Votacao_Encerrada: [Falha na comunicação] / tentarReenvio()
    
    Resultados_Transmitidos --> [*]: Processo finalizado
```

---

### Diagrama de Estados da Classe `UEg` (Estado da Eleição)
O processo só avança para `Finalizada` quando a condição "Todos os resultados recebidos" é verdadeira. Enquanto não for, ele permanece no estado de apuração.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Em_Configuracao : Início da preparação da eleição
    
    Em_Configuracao --> Em_Andamento : [Admin. inicia processo] / iniciarProcessoEleitoral()
    
    Em_Andamento --> Em_Apuracao : Fim do período de votação
    
    state Em_Apuracao {
        direction LR
        [*] --> Recebendo_Resultados
        Recebendo_Resultados --> Checando_Totalizacao : [Resultado de UEv recebido]
        Checando_Totalizacao --> [*] : [Ainda faltam resultados]
        Checando_Totalizacao --> Finalizada : [Todos os resultados recebidos] / gerarRelatorioGeral()
    }

    Finalizada --> [*]
```

---

### Diagramas de Estados das Classes `Cargo` e `Voto`
Para as classes `Cargo` e `Voto` são criados e persistem com um único estado principal (`Definido` e `Registrado`, respectivamente).

#### Diagrama de Estados da Classe `Cargo`
```mermaid
stateDiagram-v2
    direction LR
    [*] --> Definido : [Administrador insere dados] / novoCargo()
    
    Definido --> [*] : Fim da apuração
```

#### Diagrama de Estados da Classe `Voto`
```mermaid
stateDiagram-v2
    direction LR
    [*] --> Registrado : [Eleitor confirma voto na UEv] / novoVoto()
    
    Registrado --> [*] : Voto contabilizado na apuração
```