# 4. Diagramas de Sequência

Estes diagramas mostram a interação dinâmica entre os objetos para realizar as funcionalidades descritas nos casos de uso.

---

## UC1: Votar
Este diagrama mostra a sequência de interações para o fluxo principal de uma votação.

```mermaid
sequenceDiagram
actor Eleitor
participant uev as UEv
participant eleitorObj as Eleitor
participant voto as Voto
Eleitor->>uev: 1. digitaInscricao(numInscricao)
activate uev
uev->>uev: 2. autenticarEleitor(numInscricao)
note right of uev: A UEv verifica em sua lista interna<br>se o objeto Eleitor correspondente é válido.
uev-->>Eleitor: 3. exibeTelaVotacao()
loop Para cada Cargo na Eleição
    Eleitor->>uev: 4. digitaCandidato(numCand)
    uev-->>Eleitor: 5. exibeInfoCandidato()
    Eleitor->>uev: 6. confirmarVoto()
    activate uev
    note right of uev: A UEv agora registra o voto e<br>atualiza o status do eleitor.
    uev->>voto: 7. <<create>> novoVoto()
    uev->>eleitorObj: 8. marcarComoVotou()
    deactivate uev
end
uev-->>Eleitor: 9. exibeMensagemFim()
deactivate uev
```

## UC2: Gerenciar UEv
Este diagrama mostra como o Administrador cadastra e configura uma nova UEv.
```mermaid
sequenceDiagram
actor Administrador
participant ueg as UEg
participant uev as UEv
Administrador->>ueg: 1. solicitarCadastroUEv()
activate ueg
ueg->>uev: 2. <<create>> novaUEv()
note right of ueg: UEg cria uma nova instância de UEv e a armazena.
Administrador->>ueg: 3. solicitarCargaDados(idUEv)
ueg->>uev: 4. carregarDadosEleicao(listaCandidatos, listaEleitores)
activate uev
note left of uev: UEv recebe e armazena<br>sua cópia local dos dados.
uev-->>ueg: 5. dadosCarregados()
deactivate uev
ueg-->>Administrador: 6. UEv Pronta
deactivate ueg
```

## UC3: Gerenciar Candidatos
Este diagrama detalha o fluxo de cadastro de um novo candidato.
```mermaid
sequenceDiagram
actor Administrador
participant ueg as UEg
participant candidato as Candidato
Administrador->>ueg: 1. solicitarAdicionarCandidato(dadosCandidato)
activate ueg
ueg->>ueg: 2. verificarDuplicidade(numero, cargo)
note right of ueg: O UEg verifica em sua lista interna<br>se já existe um candidato com<br>aquele número para o mesmo cargo.
alt [Número Duplicado]
    ueg-->>Administrador: 3. erroNumeroDuplicado()
else [Número Válido]
    ueg->>candidato: 4. <<create>> novoCandidato(dadosCandidato)
    note right of ueg: UEg cria a instância do Candidato e<br>a adiciona à sua lista de candidatos.
    ueg-->>Administrador: 5. candidatoAdicionadoComSucesso()
end
deactivate ueg
```


## UC4: Gerenciar Eleitores
Este diagrama mostra o processo de cadastro de um novo eleitor.
```mermaid
sequenceDiagram
actor Administrador
participant ueg as UEg
participant eleitor as Eleitor
Administrador->>ueg: 1. solicitarAdicionarEleitor(dadosEleitor)
activate ueg
ueg->>ueg: 2. verificarDuplicidade(numDocumento)
note right of ueg: O UEg verifica se o documento<br>do eleitor já está cadastrado.
alt [Eleitor Duplicado]
    ueg-->>Administrador: 3. erroEleitorDuplicado()
else [Eleitor Válido]
    ueg->>eleitor: 4. <<create>> novoEleitor(dadosEleitor)
    note right of ueg: UEg cria a instância do Eleitor e<br>a adiciona à sua lista de eleitores.
    ueg-->>Administrador: 5. eleitorAdicionadoComSucesso()
end
deactivate ueg
```



## UC5: Gerenciar Eleição
Este diagrama ilustra como o Administrador configura os parâmetros gerais da eleição.
```mermaid
sequenceDiagram
actor Administrador
participant ueg as UEg
participant cargo as Cargo
Administrador->>ueg: 1. solicitarCadastroCargo(dadosCargo)
activate ueg
ueg->>cargo: 2. <<create>> novoCargo(dadosCargo)
note right of ueg: Cria e armazena os cargos<br>que estarão na eleição.
deactivate ueg
Administrador->>ueg: 3. definirPeriodoVotacao(dataInicio, dataFim)
activate ueg
deactivate ueg
Administrador->>ueg: 4. iniciarProcessoEleitoral()
activate ueg
note right of ueg: UEg entra no estado de "eleição iniciada".<br>A partir daqui, os dados são carregados<br>nas UEvs (como visto em UC2).
ueg-->>Administrador: 5. eleicaoIniciada()
deactivate ueg
```



## UC6: Gerar Relatórios
Este diagrama mostra o fluxo de totalização dos votos e geração de um relatório.
```mermaid
sequenceDiagram
actor Administrador
participant ueg as UEg
participant uev as UEv
note over Administrador, uev: Após o fim da votação, cada UEv envia seus resultados para a UEg.
loop Para cada UEv
    uev-->>ueg: 1. enviarResultados(idUEv, votosRegistrados)
end
Administrador->>ueg: 2. solicitarRelatorioGeral()
activate ueg
ueg->>ueg: 3. totalizarVotos()
note right of ueg: O UEg processa os resultados de todas<br>as UEvs, conta os votos brancos/nulos<br>e identifica os eleitores ausentes.
ueg-->>Administrador: 4. exibirRelatorio(dadosCompilados)
deactivate ueg
```
