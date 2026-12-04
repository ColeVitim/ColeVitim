<h1 align="center">Olá, eu sou o Victor 👋</h1>

<p align="center">
  Desenvolvedor <b>.NET / C#</b> com foco em back-end, construindo também front-end em <b>React + TypeScript</b>,<br>
  pipelines de dados em <b>Python</b> e, por paixão, jogos em <b>Unity</b>.<br>
  📍 Espírito Santo, Brasil
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/victorcastronogueira/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://mix-app-eta.vercel.app"><img src="https://img.shields.io/badge/Demo-Spray-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Demo do Spray"></a>
</p>

---

## 🛠️ Stack

**Back-end:** C# · .NET 10 · ASP.NET Core · Node.js · REST / OpenAPI
**Dados:** PostgreSQL (RLS, migrations versionadas) · Redis · DuckDB · Polars · Parquet
**Front-end:** React · TypeScript · Vite · PWA
**Infra e qualidade:** Docker / Compose · GitHub Actions · xUnit · Testcontainers · Linux (systemd)
**Outros:** Python · Streamlit · scikit-learn · n8n · Unity 6

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,redis,docker,react,ts,python,githubactions,linux,unity" alt="Tecnologias">
</p>

---

## 🚀 Projetos em destaque

> Os repositórios abaixo são privados no momento. Posso apresentar o código e a arquitetura em uma conversa técnica.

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

Estou aberto a oportunidades como desenvolvedor **.NET / back-end** ou **full-stack**.
O melhor caminho é o [LinkedIn](https://www.linkedin.com/in/victorcastronogueira/).
