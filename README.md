# 📋 ladesa-ro / .planejamento

> Repositório de planejamento e rastreamento de trabalho do projeto **Ladesa**.
> Não contém código — apenas issues, épicos e decisões de produto.

---

## O que é o Ladesa

O **Ladesa** (Laboratório de Desenvolvimento de Softwares Acadêmicos) é um projeto open-source desenvolvido por professores, alunos e egressos do IFRO Campus Ji-Paraná, com o objetivo de criar ferramentas gratuitas e abertas para a gestão acadêmica de institutos federais.

O projeto é composto por dois sistemas integrados:

| Sistema | Descrição |
|---------|-----------|
| **SISGHA** | Sistema de Geração de Horário Acadêmico — gera grades respeitando restrições pedagógicas: três turnos nativos, aulas germinadas por nível de ensino, PRD, contraturno de Ed. Física e sábado letivo dinâmico |
| **SISGEA** | Sistema de Gestão de Ambientes — gerencia blocos e ambientes físicos (salas, laboratórios), integrado ao SISGHA para validar disponibilidade antes de confirmar alocações |

---

## Como o planejamento está organizado

### A ideia central

Todo sistema de software pode ser decomposto em partes cada vez menores, do objetivo mais amplo até a tarefa mais específica. É exatamente isso que a hierarquia de issues aqui resolve — cada nível responde a uma pergunta diferente e pertence a um responsável diferente:

```
POR QUE construir?       →  Epic
O QUÊ construir?         →  Feature → Use Case → RF / User Story
COMO construir?          →  Task / Bug  (nos repos de código)
```

Issues de implementação nos repositórios de código são vinculadas como sub-issues das issues de planejamento aqui, conectando a intenção de produto com a execução técnica.

---

### A distinção fundamental: UC, RF e Task

Antes de entrar nos tipos de issue, vale entender a distinção mais importante do modelo:

```
Use Case  →  a funcionalidade na perspectiva do usuário
RF        →  a funcionalidade na perspectiva do sistema
Task      →  a implementação da funcionalidade pelo desenvolvedor
```

Um exemplo concreto com a geração de horário:

| Camada | Issue | Descrição |
|--------|-------|-----------|
| **Use Case** | `UC7.1-web` | O DAPE acessa o sistema, configura os parâmetros e solicita a geração da grade — tudo do ponto de vista de quem usa |
| **RF** | `RF7.1.3` | O sistema deve exibir o progresso da geração em tempo real, atualizando o status sem refresh de página |
| **Task** | `web#142` | Implementar polling no componente `GeracaoStatus.vue` com intervalo de 3s e transição `SOLICITADO → PENDENTE → SUCESSO` |

Cada camada tem um público diferente: o Use Case alinha com o usuário. O RF guia o desenvolvedor. A Task é a execução concreta, com detalhes técnicos que só aparecem na hora de codar.

---

### Os tipos de issue

#### 🟣 Epic

Um **Epic** representa um objetivo grande de negócio — uma capacidade inteira que o sistema precisa ter. É grande demais para ser construído em uma única sprint. Você não implementa um Epic diretamente: você o decompõe em Features.

**Pergunta respondida:** *Qual grande problema estamos resolvendo?*

> Exemplo: `[EPIC] SISGHA — Gestão de Horário Acadêmico`

---

#### 🔵 Feature

Uma **Feature** fatia um Epic em grupos de funcionalidades que compartilham um tema. Features são numeradas sequencialmente dentro do Epic ao qual pertencem.

**Pergunta respondida:** *Qual área funcional estamos entregando?*

> Exemplo: `F7 - Geração Automática de Horário`

---

#### 🟢 Use Case

Um **Use Case** descreve um cenário completo de interação entre um ator e o produto, do ponto de vista de quem usa. Cobre o caminho feliz e as exceções possíveis.

**Pergunta respondida:** *O que o usuário consegue fazer com o sistema?*

> Exemplo: `UC7.1-web - DAPE solicitar geração de horário acadêmico`
>
> O sufixo `-web` ou `-mobile` indica a plataforma. `7.1` = primeiro UC da Feature 7.

---

#### 🟡 RF — Requisito Funcional

Um **RF** descreve o que o **sistema** deve fazer para que o Use Case seja possível. Onde o Use Case fala em comportamento do usuário, o RF fala em comportamento do sistema. Um Use Case normalmente gera vários RFs. Os RFs são o pai direto das Tasks e Bugs nos repos de código.

**Pergunta respondida:** *O que o sistema deve fazer?*

> Exemplo: `RF7.1.3 - Sistema deve exibir progresso da geração em tempo real`
>
> `7.1.3` = terceiro RF dentro do UC 7.1 (Feature 7).

---

#### 🟠 User Story

Uma **User Story** descreve o que o **usuário** quer fazer e por quê, no formato:

> *"Como [perfil], quero [ação], para que [benefício]."*

O "para que" é a parte mais importante — captura o valor real, não apenas a funcionalidade.

**Pergunta respondida:** *Qual valor estamos entregando para quem?*

> Exemplo: `US7.1.1 - DAPE gera horário acadêmico automaticamente`

---

#### 🔴 RNF — Requisito Não-Funcional

Um **RNF** descreve como o sistema deve se comportar em termos de qualidade — desempenho, segurança, acessibilidade, confiabilidade. RNFs permeiam o sistema inteiro e raramente se referem a uma tela específica.

**Pergunta respondida:** *Com que qualidade o sistema deve funcionar?*

> Exemplo: `RNF2.1 - Geração de horário deve ocorrer em background sem bloquear a navegação`

---

### A hierarquia completa

```
[EPIC] SISGHA — Gestão de Horário Acadêmico
└── F7 - Geração Automática de Horário
    └── UC7.1-web - DAPE solicitar geração de horário
        ├── RF7.1.1 - Sistema deve selecionar formações para geração
        ├── RF7.1.2 - Sistema deve oferecer tipo permanente ou temporário
        ├── RF7.1.3 - Sistema deve exibir progresso da geração em tempo real
        │   ├── web#142 (Task)  Implementar componente GeracaoStatus.vue
        │   └── web#158 (Bug)   Status trava em PENDENTE após timeout
        └── US7.1.1 - DAPE gera horário acadêmico automaticamente
```

| Tipo | Prefixo | Numeração | Pergunta respondida | Responsável |
|------|---------|-----------|---------------------|-------------|
| Epic | `[EPIC]` | — | Qual grande problema resolvemos? | Produto |
| Feature | `F<N>` | Sequencial no epic | Qual área funcional entregamos? | Produto |
| Use Case | `UC<F>.<UC>-web/mobile` | Feature.UC | O que o usuário consegue fazer? | UX / Produto |
| RF | `RF<F>.<UC>.<N>` | Feature.UC.RF | O que o sistema deve fazer? | Engenharia |
| User Story | `US<F>.<UC>.<N>` | Feature.UC.US | Que valor entregamos para quem? | Produto |
| RNF | `RNF<F>.<N>` | Feature.RNF | Com que qualidade o sistema funciona? | Engenharia |
| Task | — | No repo de código | Como o desenvolvedor implementa? | Dev |
| Bug | — | No repo de código | Qual comportamento esperado está quebrado? | Dev / QA |

> **Task** e **Bug** vivem nos repositórios de código (`web`, `management-service`, `mobile`...) e são sempre filhos de um **RF** aqui no `.planejamento`. Isso garante que qualquer implementação ou correção seja rastreável até a especificação que a originou.

---

## Perfis de usuário

| Perfil | Papel |
|--------|-------|
| **DAPE** | Power user — alimenta dados mestres, orquestra a geração de horários, resolve conflitos |
| **Professor** | Consulta horário próprio e das turmas vinculadas, configura disponibilidade e PRD |
| **Aluno** | Consulta passiva de horário da turma — web e mobile |

---

## Repositórios do projeto

| Repositório | Tecnologia | Papel |
|-------------|-----------|-------|
| [`web`](https://github.com/ladesa-ro/web) | Nuxt 4 + Vue 3 + Tailwind v4 | Frontend unificado SISGHA + SISGEA |
| [`management-service`](https://github.com/ladesa-ro/management-service) | NestJS + Bun + TypeORM + PostgreSQL | API REST + GraphQL |
| [`timetable-generator`](https://github.com/ladesa-ro/timetable-generator) | C# + Google OR-Tools CP-SAT | Solver de geração de horário |
| [`mobile`](https://github.com/ladesa-ro/mobile) | Flutter (Dart) | App mobile SISGHA (Aluno e Professor) |
| [`messages`](https://github.com/ladesa-ro/messages) | TypeSpec | Contratos de API inter-serviço |
| [`authentication-service`](https://github.com/ladesa-ro/authentication-service) | Keycloak 25.0 | SSO e autenticação |
| [`docs`](https://github.com/ladesa-ro/docs) | Docusaurus 3 | Documentação em [docs.ladesa.com.br](https://docs.ladesa.com.br) |
| [`.planejamento`](https://github.com/ladesa-ro/.planejamento) | — | **Este repositório** — planejamento e rastreamento |

---

## Links úteis

- 🗂️ **Project Board:** [Análise e Desenvolvimento](https://github.com/orgs/ladesa-ro/projects)
- 📖 **Documentação:** [docs.ladesa.com.br](https://docs.ladesa.com.br)
- 🏛️ **Organização:** [github.com/ladesa-ro](https://github.com/ladesa-ro)

---

<div align="center">
  <sub>Desenvolvido por professores, alunos e egressos do IFRO Campus Ji-Paraná &nbsp;·&nbsp; Open-source</sub>
</div>
