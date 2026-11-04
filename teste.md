Para entrar em dois projetos do zero e entender como funcionam, eu usaria principalmente:

/orchestrate
    ↓
context-scout
    +
project-standards
    +
grounding

E não chamaria implementer, verifier ou quality-reviewer inicialmente, porque você ainda não quer alterar nada.

O fluxo ideal seria:

PROJETO DESCONHECIDO
        ↓
   /orchestrate
        ↓
  context-scout
        │
        ├── estrutura do repo
        ├── stack
        ├── módulos
        ├── entrypoints
        ├── fluxos principais
        ├── banco
        ├── APIs
        ├── filas/eventos
        ├── integrações externas
        ├── segurança/auth
        ├── testes
        └── documentação
        ↓
 project-standards
        │
        ├── arquitetura identificada
        ├── padrões existentes
        ├── convenções
        ├── inconsistências
        └── legado aparente
        ↓
    grounding
        │
        ├── o que sabemos de fato
        ├── o que inferimos
        ├── o que está documentado
        └── lacunas
        ↓
   RELATÓRIO DO PROJETO

Prompt que eu usaria

No Cursor, dentro do primeiro projeto:

/orchestrate

Quero fazer um onboarding técnico completo deste projeto.

Nunca trabalhei neste repositório e não quero alterar nenhum código.

Analise progressivamente o projeto e me explique:

1. Objetivo aparente da aplicação.
2. Stack e versões principais.
3. Estrutura de pastas e módulos.
4. Arquitetura utilizada.
5. Principais entrypoints.
6. Fluxos de negócio identificáveis.
7. Principais entidades/domínios.
8. APIs expostas e consumidas.
9. Banco de dados, migrations e principais tabelas.
10. Mensageria, eventos, filas ou jobs.
11. Integrações externas.
12. Autenticação e autorização.
13. Configurações e ambientes.
14. Tratamento de erros.
15. Observabilidade/logs.
16. Estratégia de testes.
17. Padrões de código e arquitetura encontrados.
18. Pontos aparentemente legados ou inconsistentes.
19. Riscos técnicos aparentes.
20. Pontos que ainda não podem ser afirmados com segurança.

Use grounding:
- diferencie OBSERVED, INFERRED e UNKNOWN;
- não invente regras de negócio;
- não trate comportamento do código como regra oficial de negócio sem evidência.

Use project-standards em modo discovery:
- classifique padrões como APPROVED, OBSERVED, RECOMMENDED, LEGACY ou PROHIBITED;
- não altere arquivos nem crie regras ainda.

Não faça scan cego do repositório inteiro.
Comece por estrutura, manifests, entrypoints e documentação e aprofunde somente onde necessário.

No final, entregue também um mapa arquitetural textual mostrando como os principais componentes se relacionam.

Esse prompt eu rodaria uma vez em cada projeto.

Eu faria a análise em duas fases

Não tentaria entender 100% de um projeto grande de uma vez.

Primeiro:

FASE 1 — MAPA

repo
 ↓
módulos
 ↓
arquitetura
 ↓
fluxos
 ↓
integrações

Depois você pode pegar uma área específica:

/orchestrate

Agora aprofunde somente o módulo de contratos.

Quero entender:
- fluxo completo;
- classes principais;
- regras identificáveis;
- endpoints;
- persistência;
- eventos;
- integrações;
- testes;
- dependências com outros módulos.

Não altere código.

Isso é muito mais econômico do que mandar o agente entender absolutamente cada arquivo do projeto.

reuse-first não é prioridade nessa etapa

Nesse primeiro onboarding:

reuse-first → quase irrelevante

Ele passa a ser importante quando você começar:

implementar
corrigir
refatorar
adicionar endpoint
adicionar regra

Porque aí precisamos evitar:

> "Vou criar findCustomerByCpf()."



quando já existe:

CustomerRepository.findByTaxIdentifier()

Para análise pura, eu priorizaria:

1. context-scout
2. grounding
3. project-standards

Uma melhoria que eu acho que vale fazer

Depois da sua pergunta, percebo que está faltando uma função específica no nosso harness:

project-analyzer

Porque context-scout foi desenhado para:

> descobrir o contexto necessário para uma tarefa.



Você agora tem outra necessidade:

> entender um sistema inteiro para onboarding.



Eu criaria um agente:

project-analyzer
→ Composer 2.5
→ read-only

especializado em produzir algo como:

PROJECT MAP

Architecture
Domain
Modules
Data
APIs
Events
Integrations
Security
Runtime
Testing
Business flows
Risks
Unknowns

E ele faria exploração progressiva, não despejaria todo o repo no contexto.

Para esses seus dois projetos desconhecidos, esse project-analyzer seria provavelmente o agente mais útil de todo o pacote. Eu adicionaria ele antes de você começar esses onboardings.