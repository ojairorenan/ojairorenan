<div align="center">

# Olá, eu sou Jairo Renan 👋

**BI Specialist · Automação com IA · Python/SQL · Economista**

📍 Teresina, PI 

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=2F81F7&center=true&vCenter=true&width=640&lines=Encontro+o+gargalo%2C+automatizo%2C+me%C3%A7o+e+sigo;Dados+operacionais+%E2%86%92+indicadores+%E2%86%92+decis%C3%A3o;Pipelines+ETL+com+Python+e+SQL;Agentes+de+IA+conectados+aos+dados+da+empresa" alt="Typing SVG" />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/jairorenan)
[![E-mail](https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jrenan128@gmail.com)

</div>

---

## 🧭 Sobre mim

Sou economista com formação técnica em computação. Em cada lugar onde trabalhei, procurei os processos que tomavam tempo demais da equipe e encontrei um jeito de automatizá-los. Hoje faço isso com **Python, SQL e desenvolvimento assistido por IA**, seguindo **Spec-Driven Development (SDD)**, e entrego indicadores e dashboards para a liderança decidir com dados.

Trabalho com a lógica do **Kaizen**: achar o gargalo, resolver, medir e partir para o próximo.

- 🏭 **Hoje:** Analista Industrial na **Ferronorte Industrial**, com indicadores de gestão, auditoria de planos de ação, pipelines de dados e automação de rotinas da operação
- 📈 **Antes:** Analista de Operações Comerciais no setor óptico, onde montei o ecossistema de dados do time de vendas: do banco legado do ERP até o celular do consultor em campo
- 🎓 Bacharel em Ciências Econômicas (UFPI) · Técnico em Informática (IFMA)

---

## 🛠️ Tecnologias

**Linguagens**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Dados e BI**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Apache Parquet](https://img.shields.io/badge/Parquet-50ABF1?style=for-the-badge&logo=apache&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Firebird](https://img.shields.io/badge/Firebird-E5322D?style=for-the-badge&logo=firebird&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI_(DAX%2FM)-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

**Backend, frontend e infraestrutura**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)

**IA**

![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Agentes_de_IA-555555?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-Base_de_conhecimento-555555?style=for-the-badge)

---

## 🗺️ Como costumo arquitetar

```mermaid
graph LR
    ERP[(ERP legado)] -->|ODBC| ETL[ETL em Python<br/>validação e higienização]
    API[APIs externas] -->|retry + backoff| ETL
    ETL --> LAKE[(Lakehouse<br/>Parquet / SQL)]
    LAKE --> WEB[Painéis web<br/>FastAPI + DuckDB + React]
    LAKE --> BI[Power BI]
    LAKE --> IA[Agentes de IA<br/>MCP · RAG]
    LAKE --> AUTO[Automações<br/>bots · relatórios · rotas]
```

O banco de produção nunca é o motor de consulta: tudo passa por uma camada desacoplada antes de chegar à interface.

---

## 🚀 Projetos em destaque

### 🏭 Indústria

**🔌 Servidor MCP para dados operacionais**
Conecta um banco PostgreSQL a qualquer agente de IA, para que a diretoria consulte e analise dados operacionais em linguagem natural, sem depender de relatórios manuais ou de um analista para cada pergunta.
`MCP` `PostgreSQL` `Python` `Agentes de IA`

**🤖 Bot de monitoramento de máquinas**
Acompanha o status das máquinas da operação e avisa os supervisores no Telegram sobre paradas não identificadas, para que sejam tratadas rápido e tenham a causa registrada.
`Python` `Telegram Bot API` `SQL`

### 🔌 Engenharia de dados

**ETL de ERP legado**
Extrai dados do ERP (Firebird via ODBC), valida CNPJ e situação cadastral na Receita Federal, calcula scores de fidelização e prospecção e publica o resultado em Parquet. Cache local de CNPJ com expiração, classificação automática de porte e alertas no Telegram quando algo falha.
`Python` `Pandas` `PyArrow` `ODBC`

**ETL de API web**
Ingestão resiliente de uma API de roteirização (retries com *exponential backoff*, tratamento de rate limit), carga em MySQL e API REST somente leitura, protegida por API Key, para consumo no Power BI Service. Roda em VPS com Docker e cron.
`Python` `FastAPI` `MySQL` `Docker` `SQLAlchemy`

### 📊 Produtos para o time comercial

**Roteirização de visitas**
Decide quem visitar, quando e em que ordem: pontua clientes, forma clusters geográficos, distribui as visitas pelos dias úteis respeitando feriados e capacidade diária, e envia os agendamentos direto para o app de celular da equipe externa. Operado por um painel web self-service.
`Python` `Pandas` `NumPy` `Haversine` `Alpine.js`

**Painel web comercial**
Substituto do Power BI para eliminar o custo de licença por usuário. Camada analítica em DuckDB sobre Parquet, API em FastAPI, autenticação com Argon2, escopo de dados por perfil e frontend em React + Vite.
`DuckDB` `FastAPI` `React` `TypeScript` `Pydantic`

**Reembolso de despesas de viagem**
Fluxo de aprovação (rascunho → análise → financeiro), upload de comprovantes, geração de PDF e auditoria automática de quilometragem, cruzando o valor declarado com o trajeto GPS real.
`PHP` `MySQL` `Dompdf` `PHPMailer`

**Análise profunda de clientes**
Playbook que analisa clientes e grupos (trajetória, mix de produto, oportunidades de reconquista) e gera PDF e apresentação a partir do banco de dados.
`Python` `Matplotlib` `python-pptx` `WeasyPrint`

**Relatório de clientes em queda**
Relatório histórico em Excel para recuperação de carteira, destacando clientes em churn.
`Python` `openpyxl` `pyodbc`

### 🧠 IA aplicada

**Assistente de atendimento com RAG**
Base de conhecimento técnica sobre o negócio em múltiplas camadas de RAG. Integrado ao ERP, reconhece o cliente pelo telefone no início da conversa e informa o status dos pedidos, tira dúvidas sobre o produto e serviços, direciona para setores caso necessário (human in the loop).
`React` `TypeScript` `Supabase` `Drizzle` `Gemini`

---

## 🧩 Princípios que sigo

- **Kaizen:** um gargalo por vez, com resultado medido antes de seguir para o próximo
- **Spec primeiro:** PRD e propostas versionadas antes do código (SDD)
- **Resiliência:** retry, cache, logs e alerta imediato quando algo falha
- **Segredos fora do repositório:** `.env` sempre no `.gitignore`

---

## 📜 Certificações

Primeiros Passos na Inteligência Artificial · Imersão Cloud DevOps · Primeiros Passos na Linguagem Python · Fundamentos de Análise de Dados · Power Query Essencial 2.0

---

<div align="center">

**Tem uma operação com tarefas manuais demais ou decisões tomadas sem número confiável? Vamos conversar.**

</div>


<!--
**ojairorenan/ojairorenan** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
