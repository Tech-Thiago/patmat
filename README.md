<div align="center">

<img src="docs/banner.png" alt="PatMat — Prospecção de patentes e busca de anterioridade" width="100%">

[![Versão](docs/badges/badge-versao.svg?v=2)](https://github.com/Tech-Thiago/patmat/releases/latest)
[![Downloads](docs/badges/badge-downloads.svg)](https://github.com/Tech-Thiago/patmat/releases)
[![Plataforma](docs/badges/badge-plataforma.svg)](#-instalação-windows)
[![Licença](docs/badges/badge-licenca.svg)](#-licença)

</div>

---

## 📖 O que é

O PatMat é um programa de desktop local para **mapeamento de patentes, prospecção tecnológica e busca de anterioridade**, voltado especialmente para **Engenharia de Materiais**. Ele resolve um problema conhecido de quem faz prospecção: montar a mesma busca três vezes (CQL para o EPO, URL do Google Patents, termo de busca no INPI), cruzar resultados duplicados na mão e organizar a triagem em planilhas soltas.

Com o PatMat você monta a busca uma única vez, em blocos guiados em português, e o programa gera a query técnica, agrupa os resultados em famílias de patentes deduplicadas e te dá um painel pronto para triagem — com a Reivindicação 1 de cada família em destaque.

> [!TIP]
> Pense nele como a mesa de trabalho da sua busca de anterioridade: você estrutura os termos uma vez, e o PatMat cuida de gerar a query, coletar os dados, agrupar as famílias e organizar a triagem.

---

## ✨ Funcionalidades

| | |
|---|---|
| 🧩 **Montador de busca guiado** | Blocos em português (*Produto/componente*, *Materiais*, *Processo*, *Exclusões*, *Período*), dicionário técnico PT→EN e catálogo de classes IPC/CPC de Engenharia de Materiais |
| 🔗 **Query em 3 formatos, de uma vez só** | Gera a query CQL (EPO OPS), a URL pronta do Google Patents e a string de busca do INPI a partir do mesmo formulário |
| 🧪 **Modo Demonstração** | Testa todas as telas, gráficos, triagem e exportações sem precisar configurar nenhuma chave de API |
| 🌐 **Integração oficial com EPO OPS** | Busca real no Escritório Europeu de Patentes, com contagem prévia, cache local e controle de rate limit |
| 🗂️ **Agrupamento por família de patentes** | Deduplica documentos automaticamente, identifica o depositante principal, sinaliza depósitos no Brasil e alerta famílias com mais de 20 anos (provável domínio público) |
| 📊 **Painel de Prospecção** | Documentos brutos vs. famílias únicas, depósitos por ano, top depositantes, distribuição por país e comparação patentes × artigos científicos (OpenAlex) |
| 🔎 **Triagem de Anterioridade** | Reivindicação 1 (Claim 1) em destaque, classificação por risco de colidência e registro do diferencial técnico do seu projeto |
| 🇧🇷 **Cruzamento com RPI/INPI** | Importa os arquivos semanais `.zip`/`.xml` da RPI para localizar processos BR por classe IPC |
| 📤 **Exportação de relatório** | Gera relatório técnico em `.docx` (ficha metodológica, query, gráficos e tabela de anterioridade) e base limpa em `.xlsx` |
| 🔒 **100% local** | Banco de dados e credenciais ficam só na sua máquina — nenhum dado sai do seu computador |

---

## 🚀 Instalação (Windows)

[![Baixar PatMat_Setup.exe](https://img.shields.io/badge/Download-PatMat__Setup.exe-0e7490?style=for-the-badge&logo=windows)](https://github.com/Tech-Thiago/patmat/releases/latest)

1. Acesse a aba **[Releases](https://github.com/Tech-Thiago/patmat/releases/latest)** e baixe o `PatMat_Setup.exe`.
2. Execute o instalador — não exige permissão de administrador, instala direto na pasta do usuário.
3. Abra o **PatMat** pelo atalho criado na Área de Trabalho ou no Menu Iniciar.

> [!NOTE]
> **Aviso do Windows Defender:** como o instalador ainda não possui assinatura digital comercial, o Windows pode exibir o aviso do SmartScreen na primeira execução. Basta clicar em **Mais informações** → **Executar assim mesmo**.

---

## 🧭 Como usar

```
1. Abra o Montador de Busca e estruture os termos (produto, materiais, processo, exclusões, período e IPC/CPC)
2. Acompanhe a query CQL, a URL do Google Patents e a busca do INPI sendo geradas em tempo real
3. Clique em "Testar busca" para ver quantos documentos a query retorna
4. Clique em "Executar coleta" para rodar a busca (Modo Demonstração ou EPO OPS real)
5. Vá ao Painel de Prospecção para ver os indicadores consolidados por família
6. Abra a Triagem para ler a Claim 1 de cada família e classificar o risco de colidência
7. Exporte o relatório final em .docx ou a base de dados em .xlsx
```

<details>
<summary>🔑 Quer rodar buscas reais na base do EPO?</summary>
<br>

O PatMat já funciona de imediato no **Modo Demonstração**, sem nenhuma configuração. Para consultar a base real do Escritório Europeu de Patentes (gratuito):

1. Crie uma conta em [developers.epo.org](https://developers.epo.org/) e gere um app para obter sua `Consumer Key` e `Consumer Secret`.
2. Abra o PatMat, acesse a aba **Configurações**, informe as credenciais e clique em **Salvar** e **Testar conexão**.
</details>

<details>
<summary>📰 Quer cruzar com as revistas semanais do INPI?</summary>
<br>

Baixe o arquivo `.zip` ou `.xml` da RPI diretamente no site do INPI e importe na aba **RPI/INPI** do PatMat, filtrando por classe IPC. O programa normaliza automaticamente os números de processo BR para facilitar o cruzamento com os resultados da sua busca.
</details>

---

## 🛠️ Tecnologia

Backend em **Python** com **FastAPI**, frontend em **React + TypeScript**, empacotado como aplicativo desktop com **pywebview**. Integração oficial com a **EPO Open Patent Services (OPS)**, cache local em **SQLite**, cruzamento com as revistas da **RPI/INPI** e consulta complementar à **API da OpenAlex** para literatura científica.

---

## ⚖️ Aviso legal

O PatMat é uma ferramenta de apoio preliminar à pesquisa e prospecção tecnológica. Os relatórios e indicadores gerados **não substituem** busca oficial de anterioridade no INPI ou no EPO, nem parecer jurídico de propriedade industrial.

---

## 🤝 Contribuindo

Sugestões e relatos de bugs são bem-vindos! Abra uma [issue](https://github.com/Tech-Thiago/patmat/issues) contando o que encontrou ou o que gostaria de ver.

## 📄 Licença

Este projeto está sob uma licença de uso pessoal. Veja o arquivo [LICENSE.md](LICENSE.md) para os termos completos.

---

<div align="center">

<br>

<img src="docs/icone.png" width="26" align="absmiddle" alt="ícone PatMat"> **Feito por [Tech-Thiago](https://github.com/Tech-Thiago)**

Se este projeto te ajudou, deixe uma ⭐

</div>
