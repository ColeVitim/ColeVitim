<h1 align="center">Olá, eu sou o Victor 👋</h1>

<p align="center">
  Desenvolvedor <b>Full Stack Sênior</b> com 18 anos de experiência: <b>.NET / C#</b> e <b>Node.js</b> no back-end,<br>
  <b>Angular</b> e <b>React + TypeScript</b> no front-end, <b>SQL Server</b> e <b>IA aplicada</b> ao desenvolvimento.<br>
  Pós-graduado em Arquitetura de Software (PUC Minas) · 📍 Vila Velha, ES · remoto, híbrido ou presencial
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/victorcastronogueira/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://footlabz.com.br"><img src="https://img.shields.io/badge/No_ar-Footlab-1F4E78?style=for-the-badge" alt="Footlab no ar"></a>
  <a href="https://mix-app-eta.vercel.app"><img src="https://img.shields.io/badge/Demo-Spray-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Demo do Spray"></a>
  <img src="https://img.shields.io/badge/Aberto_a_oportunidades-2EA44F?style=for-the-badge" alt="Aberto a oportunidades">
</p>

---

## 💼 O que já entreguei

- **Performance de dados:** relatórios que levavam mais de 20 minutos passaram a rodar em segundos, com modelagem de dados, otimização de SQL Server e cache Redis.
- **Modernização de legado:** migração incremental de um sistema Delphi para .NET Core, 4 módulos em cerca de 2 anos, com legado e sistema novo rodando em paralelo, sem parar a operação.
- **Plataforma de integração:** back-end .NET de uma plataforma corporativa de logística construída desde o início, com jobs de integração e telemetria, front-end Angular/React e app React Native.
- **Setor público:** sistemas da SEFAZ-ES (nota fiscal, contabilidade, crédito rural) e do TCE-ES.
- **Time:** referência técnica e acompanhamento de estagiários e desenvolvedores juniores.

---

## 🛠️ Stack

**Back-end:** C# · .NET 10 / .NET Core · ASP.NET Core / MVC · Web API · Entity Framework · GraphQL · Node.js · NestJS<br>
**Front-end:** Angular · React · Next.js · TypeScript · Vite · PWA · React Native<br>
**Dados:** SQL Server · PostgreSQL (RLS) · Prisma · Oracle · Redis · DuckDB · Polars<br>
**Infra e qualidade:** Docker · GitHub Actions · Azure DevOps · AWS · Grafana · xUnit · Testcontainers · Jest · Playwright · Clean Architecture · SOLID<br>
**IA aplicada:** agentes (Claude Code) · MCP · *tool calling* (Claude, OpenAI, Azure OpenAI) · engenharia de prompt<br>
**Outros:** Python · n8n · Unity 6 · Delphi (legado)

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,nodejs,nestjs,angular,react,nextjs,ts,postgres,redis,docker,githubactions,azure,grafana,python,unity" alt="Tecnologias">
</p>

---

## 🚀 Projetos em destaque

> Meus projetos profissionais são de clientes e não podem ser publicados. Os projetos abaixo são próprios (o Footlab, em sociedade). O código é privado, e apresento a arquitetura com prazer numa conversa técnica, com o código na tela.

### ⚽ Footlab — simulador de gerenciamento de futebol · [footlabz.com.br](https://footlabz.com.br)
Jogo web **em produção, com usuários reais**, que desenvolvo em sociedade (time de 2 desenvolvedores). Monorepo TypeScript com **Node.js/NestJS**, **Next.js 16/React** em 6 idiomas, PostgreSQL/Prisma, Redis, partidas ao vivo por **Server-Sent Events** e motor de simulação determinístico por ticks.
**Minhas frentes:** calibração do motor com simulações **Monte Carlo** e sementes fixas, **-58,5% no payload** das partidas ao vivo, observabilidade com **Grafana + Loki + Alloy**, sessão com refresh token deslizante e adequação à **LGPD** (inventário, retenção, anonimização, re-consentimento).
CI/CD com GitHub Actions e Docker em ambientes de desenvolvimento e produção, testes com Jest e Playwright, desenvolvimento assistido por agentes de IA (Claude Code, MCP).

**Footlab Analytics:** pipeline de **football analytics** sobre os eventos espaço-temporais das partidas: extrai do Postgres (somente leitura) para Parquet com **DuckDB**, calcula métricas com **Polars** (posse, xG, redes de passe, mapas de calor) e treina um modelo de xG com **scikit-learn**. Dashboard em **Streamlit**, CLI com Typer, CI e pre-commit.

### 🧴 Spray — rede social de perfumes · [demo](https://mix-app-eta.vercel.app)
**API:** .NET 10 em **monólito modular**: cada módulo (Identidade, Catálogo, Coleção, Social) é dono das próprias tabelas e conversa com os outros por interfaces ou eventos.
Postgres 17 com **Row-Level Security**, Redis para cache, migrations em SQL versionado, health checks e contrato OpenAPI que gera o cliente TypeScript.
Testes de integração com `WebApplicationFactory` e **Testcontainers** (Postgres real), CI no GitHub Actions e deploy com Docker em VM Linux.
**App:** PWA em React + TypeScript + Vite, com um princípio de design simples: cada tela resolve uma decisão.

### 🦷 Gestão financeira para clínicas odontológicas
MVP de produto em **.NET 10 + React + Postgres**: custo-hora da cadeira, preço sugerido por procedimento, margens, ponto de equilíbrio, simulações e fechamento mensal.
Importa NF-e (XML) e CSV, e tem um **assistente com IA** (com *tool calling* sobre as mesmas funções de cálculo) que responde no sistema e pelo WhatsApp, com provedor configurável (Claude, OpenAI, Azure OpenAI).
Sobe tudo com um script e Docker Compose, e tem teste ponta a ponta com 29 casos.

### 🕯️ O Convento — jogo 2D em Unity 6
Metroidvania com survival horror em pixel art, ambientado em lugares reais da Grande Vitória (ES).
O código C# é dividido em assemblies e namespaces. Tem **sistema de save com migração de versões** coberto por testes automatizados, IDs persistentes validados no build e pipeline de build em batch que barra referências quebradas.

---

## 📫 Contato

Estou **disponível de imediato** para vagas de desenvolvedor **Full Stack** ou **back-end .NET** sênior, de preferência remotas.
O melhor caminho é o [LinkedIn](https://www.linkedin.com/in/victorcastronogueira/).
