<h1 align="center">Olá, eu sou o Victor 👋</h1>

<p align="center">
  Desenvolvedor <b>Full Stack Sênior</b> com 18 anos de experiência: <b>.NET / C#</b> no back-end,<br>
  <b>Angular</b> e <b>React + TypeScript</b> no front-end, <b>SQL Server</b> e <b>IA aplicada</b> ao desenvolvimento.<br>
  Pós-graduado em Arquitetura de Software (PUC Minas) · 📍 Vila Velha, ES · remoto
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/victorcastronogueira/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://mix-app-eta.vercel.app"><img src="https://img.shields.io/badge/Demo-Spray-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Demo do Spray"></a>
  <img src="https://img.shields.io/badge/Aberto_a_oportunidades-2EA44F?style=for-the-badge" alt="Aberto a oportunidades">
</p>

---

## 💼 O que já entreguei

- **Performance de dados:** relatórios que levavam mais de 20 minutos passaram a rodar em segundos, com modelagem de dados, otimização de SQL Server e cache Redis.
- **Modernização de legado:** migração incremental de um sistema Delphi para .NET Core, com legado e sistema novo rodando em paralelo, sem parar a operação.
- **Plataforma de integração:** back-end .NET de uma plataforma corporativa de logística construída desde o início, com jobs de integração e telemetria, front-end Angular/React e app React Native.
- **Setor público:** sistemas da SEFAZ-ES (nota fiscal, contabilidade, crédito rural) e do TCE-ES.
- **Time:** referência técnica e acompanhamento de estagiários e desenvolvedores juniores.

---

## 🛠️ Stack

**Back-end:** C# · .NET 10 / .NET Core · ASP.NET Core / MVC · Web API · Entity Framework · GraphQL · Node.js
**Front-end:** Angular · React · TypeScript · Vite · PWA · React Native
**Dados:** SQL Server · PostgreSQL (RLS) · Oracle · Redis · DuckDB · Polars
**Infra e qualidade:** Docker · GitHub Actions · Azure DevOps · AWS · xUnit · Testcontainers · Clean Architecture · SOLID
**IA aplicada:** engenharia de prompt · RAG · MCP · agentes · *tool calling* (Claude, OpenAI, Azure OpenAI)
**Outros:** Python · n8n · Unity 6 · Delphi (legado)

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,angular,react,ts,postgres,redis,docker,githubactions,azure,python,unity" alt="Tecnologias">
</p>

---

## 🚀 Projetos pessoais em destaque

> Meus projetos profissionais são de clientes e não podem ser publicados. Os projetos abaixo são próprios; o código está privado por enquanto, e apresento a arquitetura com prazer numa conversa técnica.

### 🧴 Spray — rede social de perfumes · [demo](https://mix-app-eta.vercel.app)
**API:** .NET 10 em **monólito modular**: cada módulo (Identidade, Catálogo, Coleção, Social) é dono das próprias tabelas e conversa com os outros por interfaces ou eventos.
Postgres 17 com **Row-Level Security**, Redis para cache, migrations em SQL versionado, health checks e contrato OpenAPI que gera o cliente TypeScript.
Testes de integração com `WebApplicationFactory` e **Testcontainers** (Postgres real), CI no GitHub Actions e deploy com Docker em VM Linux.
**App:** PWA em React + TypeScript + Vite, com um princípio de design simples: cada tela resolve uma decisão.

### 🦷 Gestão financeira para clínicas odontológicas
MVP de produto em **.NET 10 + React + Postgres**: custo-hora da cadeira, preço sugerido por procedimento, margens, ponto de equilíbrio, simulações e fechamento mensal.
Importa NF-e (XML) e CSV, e tem um **assistente com IA** (com *tool calling* sobre as mesmas funções de cálculo) que responde no sistema e pelo WhatsApp, com provedor configurável (Claude, OpenAI, Azure OpenAI).
Sobe tudo com um script e Docker Compose, e tem teste ponta a ponta com 29 casos.

### ⚽ Footlab Analytics — análise de dados de futebol
Pipeline de **football analytics** sobre eventos espaço-temporais de partidas simuladas: extrai do Postgres (somente leitura) para Parquet com **DuckDB**, calcula métricas com **Polars** (posse, xG, redes de passe, mapas de calor) e treina um modelo de xG com **scikit-learn**.
Tem dashboard em **Streamlit**, CLI com Typer, CI e pre-commit.

### 🕯️ O Convento — jogo 2D em Unity 6
Metroidvania com survival horror em pixel art, ambientado em lugares reais da Grande Vitória (ES).
O código C# é dividido em assemblies e namespaces. Tem **sistema de save com migração de versões** coberto por testes automatizados, IDs persistentes validados no build e pipeline de build em batch que barra referências quebradas.

---

## 📫 Contato

Estou **disponível de imediato** para vagas de desenvolvedor **Full Stack** ou **back-end .NET** sênior, de preferência remotas.
O melhor caminho é o [LinkedIn](https://www.linkedin.com/in/victorcastronogueira/).
