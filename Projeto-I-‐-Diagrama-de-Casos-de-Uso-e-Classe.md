# Modelagem de Software Orientado a Objetos
## Projeto I - Diagrama de Casos de Uso

---

* **Gabriel Albertini Pinheiro - 22.124.094-8**
* **Alexandre Domiciano Pierri - 22.125.061-6**
* **Kawan Mark - 22.222.010-5**

**Agosto 2025**

---

## Diagrama dos Casos de Uso

![diagrama1](https://github.com/user-attachments/assets/ab37f190-f2bc-4180-b6fc-b288a4c7415d)


## Descrição dos Casos de Uso

### UC1: Votar
**Ator:** Eleitor 
**Descrição:** Permite que o eleitor, após confirmar sua identidade, registre seu voto.

#### Fluxo Principal:
1.  O eleitor se apresenta para a votação (UEv).
2.  O sistema solicita a confirmação do número de inscrição do eleitor.
3.  O eleitor digita seu número de inscrição.
4.  O sistema valida o eleitor.
5.  O sistema apresenta a interface para a votação.
6.  O eleitor digita o número do seu candidato e o sistema exibe as informações do candidato.

#### Fluxos Alternativos:
* **A1 - Eleitor inválido:** Se o número de inscrição for inválido ou já tiver votado, o sistema informa um erro e não permite o início da votação.
* **A2 - Voto em Branco:** A qualquer momento da votação o eleitor pode selecionar a opção "Voto em Branco". O sistema confirma a opção e passa para o próximo cargo.
* **A3 - Voto Nulo:** Se o eleitor digita um número de candidato inexistente e confirmar, o voto é contabilizado como nulo. O sistema informa a anulação.
* **A4 - Correção de Voto:** Antes de confirmar o voto para um cargo, o eleitor pode selecionar a opção de corrigir e selecionar novamente o candidato.

### UC2: Gerenciar UEv
**Ator:** Administrador 
**Descrição:** Permite o cadastro, validação e monitoramento de votação (UEv).

#### Fluxo Principal:
1.  O Administrador acessa a função de gerenciamento de UEvs no UEv.
2.  O Administrador solicita o cadastro de uma nova UEv.
3.  O sistema registra a nova UEv.
4.  O sistema carrega na UEv as informações para eleição.

### UC3: Gerenciar Candidatos
**Ator:** Administrador 
**Descrição:** Gerencia as informações dos candidatos que concorrem na eleição.

#### Fluxo Principal:
1.  O Administrador acessa a função de gerenciamento de candidatos na UEg.
2.  O Administrador seleciona a opção para adicionar um novo candidato.
3.  O sistema solicita as informações do candidato: Cargo, nome, número e fotografia.
4.  O administrador insere os dados.
5.  O sistema valida e salva as informações.
6.  As informações são replicadas para as UEvs.
    
#### Fluxos Alternativos:
* **A1 - Número de candidato duplicado:** Se o Administrador tentar cadastrar um candidato com um número já existente para o mesmo cargo, o sistema recusa e informa o erro.
* **A2 - Editar ou remover candidato:** O administrador pode selecionar um candidato existente para editar ou remover suas informações *ANTES* do horário da eleição.

### UC4: Gerenciar Eleitores
**Ator:** Administrador 
**Descrição:** Gerencia a lista de eleitores aptos a votar.

#### Fluxo Principal:
1.  O administrador acessa a função de gerenciamento de eleitores no UEg.
2.  O administrador seleciona a opção para adicionar um novo eleitor.
3.  O sistema solicita as informações: Número do documento e foto.
4.  O administrador insere os dados e associa o eleitor às UEvs.
5.  O sistema valida e salva as informações.

#### Fluxos Alternativos:
* **A1 - Eleitor Duplicado:** Se o administrador tentar cadastrar um eleitor com um número que já existe, o sistema irá informar.

### UC5: Gerenciar Eleição
**Ator:** Administrador 
**Descrição:** Configura os parâmetros da eleição, como cargos em disputa e o período de votação.

#### Fluxo Principal:
1.  O administrador acessa o painel de confirmação de eleição no UEg.
2.  O administrador cadastra os cargos que estarão em disputa.
3.  O administrador define as datas e horários de início e fim da votação.
4.  O administrador inicia o processo eleitoral, que carrega os dados.
5.  Ao final do período, o administrador encerra a votação, possibilitando às UEvs enviarem seus resultados.

### UC6: Gerar Relatórios
**Ator:** Administrador 
**Descrição:** Permite a visualização e totalização dos resultados da eleição.

#### Fluxo Principal:
1.  Após o recebimento dos dados da UEvs, o administrador acessa a área de resultados na UEg.
2.  O sistema exibe os resultados em tabelas/gráficos com total de votos por candidato, contagem de votos brancos e nulos e relatório de eleitores ausentes.

#### Fluxo Alternativo:
* **A1 - Resultados Parciais:** O administrador pode visualizar resultados parciais à medida que as UEvs enviam seus dados.
* **A2 - Exportar relatório:** O sistema permite exportar os relatórios em formatos como PDF ou planilhas.



##  Diagrama de Classe
<img width="3840" height="1838" alt="Diagrama de Classe Branco" src="https://github.com/user-attachments/assets/089409b7-abed-412d-890f-f67e7abdc1ae" />

