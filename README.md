# Carlos Eduardo Nascimento

Engenheiro de Processos com foco em dados, no Rio de Janeiro.
Aqui, cada projeto começa pelo fluxo que ele executa.

## [Conciliação de Corretores SUSEP](https://github.com/cadunbit/susep-check-corretores)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="fluxo-susep-dark.png">
  <img src="fluxo-susep-light.png" width="100%" alt="Fluxo: cada CNPJ da carteira é procurado entre os corretores ativos, depois entre os suspensos e depois entre os cancelados. Quem não aparece em nenhuma etapa sai como sem registro.">
</picture>

A consulta pública da SUSEP mostra um corretor por vez. Este script confere a carteira inteira dentro do Google Sheets e separa quem exige ação.

Como a maioria costuma estar ativa, quase todo CNPJ se resolve na primeira consulta. Perto do limite de 6 minutos do Apps Script, a execução para, agenda a continuação e retoma sozinha. A API não tem contrato público, então [documentei o que observei](https://github.com/cadunbit/susep-check-corretores/blob/main/docs/api-susep.md).

## [Pesquisa com agentes, com busca própria](https://github.com/cadunbit/open_deep_research)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="fluxo-pesquisa-dark.png">
  <img src="fluxo-pesquisa-light.png" width="100%" alt="Fluxo: a pergunta vai para o Tavily. Se ele falha ou volta vazio, o SearXNG assume a busca e entrega as fontes para o agente.">
</picture>

Fork do [Open Deep Research](https://github.com/langchain-ai/open_deep_research), da LangChain. Minha parte é o desvio em laranja: um buscador auto-hospedado que assume quando o Tavily falha ou volta vazio, ou que pode ser usado sozinho.

## Ferramentas

| Linguagens | Dados | Infraestrutura |
| :--- | :--- | :--- |
| <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"> <br> <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C"> <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R"> <br> <img src="https://img.shields.io/badge/MATLAB-E16737?style=for-the-badge" alt="MATLAB"> <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"> | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"> <br> <img src="https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white" alt="Databricks"> | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"> <br> <img src="https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=macos&logoColor=white" alt="macOS"> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"> |

Estudando Rust.

[Fale comigo no LinkedIn](https://www.linkedin.com/in/carlos-eduardo-nascimento-a15239270/)
