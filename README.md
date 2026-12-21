# Pedro Nunes

**Desenvolvedor Full Stack | AI Engineering · LLMs, RAG e Agentes de IA | Python · Django · Next.js**

Construo aplicações com IA de ponta a ponta: integração com LLMs, RAG com busca vetorial, agentes e a aplicação inteira em volta, do banco de dados ao deploy.
Hoje tenho código no ar em três lugares: uma plataforma usada pelo Sebrae em múltiplos estados, um SaaS próprio e o servidor MCP que dá às minhas IAs acesso às minhas notas.

![Localização](https://img.shields.io/badge/Natal,%20RN%20·%20Brasil-0A66C2?style=flat-square)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pedro%20Nunes-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pedrolucaasnunes/)
[![AprovaOAB](https://img.shields.io/badge/AprovaOAB-em%20produção-16A34A?style=flat-square)](https://www.aprovaoab.app.br)

---

### Onde estou programando

#### 🏢 HUB SEBRAE · Grupo Strategi

`Python` `Django REST` `Next.js` `SQL Server` `Node.js` `Docker`

Plataforma usada pelo Sebrae em múltiplos estados, cada um com regras de negócio próprias. Atuo no desenvolvimento e na sustentação do sistema.

- Correções e melhorias na API (Django REST) e no front-end (Next.js), entregues por pull request com revisão de código e respeitando a parametrização de cada estado
- Integrações de pagamento do sistema e painel de observabilidade das integrações financeiras com o ERP e da emissão de NFS-e, com alertas automáticos
- Queries em SQL Server para extrair e validar dados entre as bases de estados diferentes, e relatórios mensais em .docx automatizados com Node.js
- Automação em JavaScript integrando a plataforma de atendimento Blip ao ClickUp, que cria tarefas ao fim de cada atendimento
- Proposta e documentação de um pipeline de CI/CD e de uma política de branch protection para reduzir regressões no time
- Agente de IA que lê o card do bug no ClickUp, encontra no repositório o trecho responsável e sugere a causa; o time usa no fluxo de correção
- Construindo um bot de IA que responde às dúvidas frequentes dos clientes dentro do sistema e passa a conversa para o atendimento humano quando não resolve; o piloto foi aprovado pela gestão

#### ⚖️ [AprovaOAB](https://github.com/Pedrolucasnunes/AprovaOAB) · [aprovaoab.app.br](https://www.aprovaoab.app.br)

`Next.js` `TypeScript` `Supabase` `PostgreSQL` `Stripe` `Vercel`

SaaS em produção para a 1ª fase do Exame da OAB, com 160 usuários ativos em dezembro de 2026. Monta a preparação a partir dos erros de cada aluno.

- Next.js 16 (App Router) com API Routes e Postgres no Supabase, com Auth e Row Level Security em todo acesso a dados
- Assinaturas com Stripe, em que só o webhook validado altera o plano do usuário
- Treino que monta sessões com cerca de 70% das questões nas matérias mais fracas do aluno, sobre um banco com mais de 2.000 questões oficiais da FGV
- Levei a performance mobile da landing no Lighthouse de 35 para 85 medindo antes de mudar: o gargalo eram dois ícones de 726 KB, e não o JavaScript
- Mais de 200 páginas públicas de questões geradas estaticamente para SEO, com monitoramento de erros no Sentry
- Reconstruí o onboarding que travava cerca de 58% dos usuários

#### 🧠 [Cérebro MCP](https://github.com/Pedrolucasnunes/cerebro-mcp)

`TypeScript` `MCP` `Cloudflare Workers` `Workers AI` `Vectorize`

Meu second brain: um servidor MCP remoto que dá a todas as IAs que eu uso, como o Claude Code e o Claude no celular, acesso às mesmas notas em Markdown.

- 8 ferramentas MCP: buscar notas por significado, salvar ideias, registrar decisões com o motivo, e ler, escrever, editar e apagar notas
- Notas num repositório privado no GitHub, em que cada mudança é um commit; um webhook assinado com HMAC reindexa as notas a cada push
- Busca semântica com embeddings multilíngues (Workers AI) e Vectorize, com as notas divididas pelos títulos do Markdown
- Construído em PRs pequenos, com testes antes do código, CI que faz deploy na Cloudflare a cada merge e 13 decisões registradas em ADRs

#### 🔍 [TalentLens](https://github.com/Pedrolucasnunes/TalentLens)

`Python` `FastAPI` `OpenAI API` `PostgreSQL` `pgvector`

API que mede a aderência entre um currículo e uma vaga e devolve um score e um parecer estruturado.

- Score por similaridade de cosseno entre embeddings; o LLM escreve o parecer recebendo o score como contexto
- Memória vetorial com pgvector: cada análise recupera as análises anteriores mais parecidas (RAG) e fica salva para as próximas
- 14 testes automatizados, com a OpenAI e o banco simulados, rodando no GitHub Actions a cada push e pull request

---

### Tecnologias

- **Linguagens:** Python · TypeScript · JavaScript · SQL
- **Frameworks:** Next.js · React · Node.js · FastAPI · Django
- **Banco de dados:** PostgreSQL · Supabase · SQL Server
- **IA e dados:** OpenAI API · MCP · RAG · Embeddings · pgvector · Vectorize · Metabase
- **Infra e ferramentas:** Cloudflare Workers · Docker · GitHub Actions · Vercel · Stripe · Sentry · Claude Code

Estudando para a certificação **AWS Cloud Practitioner**.

---

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pedrolucaasnunes/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:pedrolucasnunes2011@gmail.com)
