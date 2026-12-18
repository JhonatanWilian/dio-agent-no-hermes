# DIO Agent + Hermes: Especialização em Cibersegurança

## Sobre o projeto

Este projeto foi desenvolvido como uma atividade prática de aprendizado em cibersegurança, utilizando o **DIO Agent**, disponibilizado pela Digital Innovation One, em conjunto com o **Hermes**, executado pelo terminal integrado do Visual Studio Code.

O objetivo foi adicionar ao agente uma especialização em análise de vulnerabilidades, fazendo com que ele não apenas identifique possíveis falhas de segurança, mas também entenda o cenário, avalie os riscos e oriente sobre como resolver os problemas encontrados.

Repositório original: [DIO Agent](https://github.com/digitalinnovationone/dio-agent)

## Como utilizei o Hermes com o DIO Agent

Para realizar a atividade, utilizei o Hermes como ambiente de execução do DIO Agent.

Primeiramente, foi necessário instalar e configurar o Hermes seguindo sua documentação. Depois, baixei o repositório do DIO Agent e abri sua pasta no Visual Studio Code.

Com a pasta aberta, utilizei o terminal integrado do VS Code para iniciar o Hermes. Dessa maneira, ele conseguiu acessar os arquivos do projeto e utilizar as instruções definidas no `AGENTS.md`.

O `AGENTS.md` funciona como um arquivo de orientação do agente, indicando sua personalidade, sua base de conhecimento e as habilidades que devem ser utilizadas em determinadas situações.

A partir dessa estrutura, foi possível modificar o comportamento do DIO Agent e acrescentar uma nova especialização voltada para a segurança da informação.

## Especialização em análise de vulnerabilidades

A principal mudança proposta foi fazer com que o agente deixasse de responder diretamente quando recebesse uma dúvida relacionada à segurança.

Em vez disso, ele deveria primeiro entender o contexto do problema e avaliar os possíveis riscos antes de recomendar alguma solução.

A análise passou a considerar:

- **Contexto:** entender qual sistema está sendo analisado e como ele funciona.
- **Vulnerabilidade:** identificar possíveis falhas de segurança.
- **Ameaça:** compreender o que poderia explorar a vulnerabilidade.
- **Impacto:** avaliar os danos que poderiam acontecer.
- **Probabilidade:** estimar a possibilidade de a ameaça acontecer.
- **Severidade:** classificar o nível de risco e a prioridade da correção.
- **Correção:** orientar sobre como resolver o problema e evitar que ele aconteça novamente.

## Arquivos utilizados na especialização

Para implementar essa funcionalidade, foram definidos os seguintes arquivos:

### 1. `skills/vulnerability-analysis/SKILL.md`

É o principal arquivo da nova especialização. Nele ficam as instruções que o agente deve seguir durante uma análise de vulnerabilidades.

O objetivo é estabelecer um procedimento para que o agente primeiro compreenda o cenário, depois avalie os riscos e, por último, apresente as recomendações de correção.

### 2. `skills/vulnerability-analysis/README.md`

Esse arquivo apresenta a nova habilidade de maneira explicativa, mostrando sua finalidade, funcionamento e quando ela deve ser utilizada.

### 3. `agent/knowledge/security-basics.md`

Esse arquivo adiciona conhecimentos básicos de segurança da informação à base de conhecimento do agente.

Entre os assuntos abordados estão:

- **Vulnerabilidade:** uma fraqueza que pode ser explorada.
- **Ameaça:** algo que pode causar danos a um sistema.
- **Risco:** a possibilidade de uma ameaça explorar uma vulnerabilidade e gerar consequências.
- **Confidencialidade:** garantir que informações sejam acessadas somente por pessoas autorizadas.
- **Integridade:** garantir que os dados não sejam modificados indevidamente.
- **Disponibilidade:** garantir que sistemas e informações estejam acessíveis quando necessário.

Também são incluídas boas práticas, como utilizar senhas fortes, manter sistemas atualizados, realizar backups e aplicar permissões de acesso adequadas.

### 4. `agent/persona.md`

Foi acrescentada uma orientação para que o agente também se comporte como um mentor de segurança da informação.

A ideia é manter uma comunicação simples, especialmente para estudantes iniciantes, explicando os problemas encontrados e evitando recomendações sem antes compreender o cenário.

### 5. `AGENTS.md`

Esse arquivo recebeu uma nova entrada na tabela de habilidades, indicando quando o agente deve utilizar a especialização de análise de vulnerabilidades.

Também deve indicar a existência do novo arquivo de conhecimentos sobre segurança da informação.

Essa alteração é importante porque permite que o agente reconheça quando precisa utilizar a nova habilidade.

## Como funciona na prática?

Um exemplo de utilização seria perguntar ao agente:

> Tenho um servidor Ubuntu utilizado em um laboratório de estudos. Quais vulnerabilidades podem comprometer sua segurança e como posso protegê-lo?

Em vez de apresentar comandos imediatamente, o comportamento esperado é que o agente procure entender melhor o ambiente, verificando questões como exposição à internet, serviços utilizados e existência de dados importantes.

Depois de reunir as informações necessárias, ele deve identificar possíveis vulnerabilidades, avaliar o impacto e a probabilidade de exploração, classificar a severidade e apresentar recomendações para solucionar os problemas.

Assim, a análise deixa de ser apenas uma lista de possíveis falhas e passa a considerar o contexto em que elas existem.

## O que aprendi com a atividade?

A utilização do Hermes com o DIO Agent permitiu compreender melhor como agentes de inteligência artificial podem ser personalizados por meio de instruções, arquivos de conhecimento e habilidades específicas.

Também foi possível entender a importância de organizar as informações para que uma inteligência artificial não dependa apenas de perguntas e respostas, mas consiga seguir um procedimento definido para determinadas tarefas.

Como estudante iniciante em cibersegurança, considero interessante utilizar esse tipo de ferramenta como apoio aos estudos, principalmente para compreender vulnerabilidades, avaliar riscos e conhecer formas de prevenção.

**Conclusão:** a atividade demonstra como o DIO Agent pode ser adaptado para atuar como um mentor de cibersegurança, auxiliando no aprendizado e incentivando uma análise mais cuidadosa dos problemas antes de recomendar qualquer correção.
