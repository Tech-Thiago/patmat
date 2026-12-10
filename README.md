# PatMat

Software desktop local para **mapeamento de patentes, prospecção tecnológica e busca de anterioridade** voltado para **Engenharia de Materiais**.

Desenvolvido para pesquisadores e estudantes montarem estratégias de busca sem precisar escrever strings CQL manualmente nem lidar com planilhas duplicadas.

## Download (Windows)

[![Baixar PatMat_Setup.exe](https://img.shields.io/badge/Download-PatMat__Setup.exe-0F172A?style=for-the-badge&logo=windows)](https://github.com/Tech-Thiago/patmat/releases/latest)

1. Acesse a aba **[Releases](https://github.com/Tech-Thiago/patmat/releases/latest)** e baixe o `PatMat_Setup.exe`.
2. Execute o instalador (não exige permissão de administrador — instala direto na pasta do usuário).
3. Abra o **PatMat** pelo atalho criado na Área de Trabalho ou no Menu Iniciar.

> **Nota sobre o Windows Defender:** como o instalador ainda não possui assinatura digital comercial, o Windows pode exibir o aviso do SmartScreen na primeira execução. Basta clicar em **Mais informações** → **Executar assim mesmo**.

---

## Principais recursos

- **Montador de busca guiado:** blocos em português (*Produto/componente*, *Materiais*, *Processo*, *Exclusões* e *Período*), dicionário técnico PT→EN, catálogo de classes IPC/CPC de Engenharia de Materiais e preview editável da query CQL.
- **Modo Demonstração integrado:** permite testar todas as telas, gráficos, triagem e exportações sem configurar nenhuma chave de API.
- **Integração com EPO OPS:** busca oficial com contagem prévia (*Testar busca*), agrupamento automático por família de patentes, cache local em SQLite e controle de rate limit.
- **Painel de Prospecção:** documentos brutos vs. famílias únicas, depósitos por ano, top depositantes, distribuição por país/escritório, destaque para depósitos `BR` e alerta de famílias com mais de 20 anos (provável domínio público).
- **Triagem de Anterioridade:** visualização lado a lado com resumo, **Reivindicação 1 (Claim 1)** em destaque, classificação (*Colidente*, *Próxima*, *Livre / Referência*, *Descartada*) e registro do diferencial técnico.
- **RPI / INPI e OpenAlex:** importação de arquivos `.zip`/`.xml` da RPI do INPI para cruzar processos `BR` por classe IPC e consulta opcional ao OpenAlex para comparar a curva anual de artigos científicos vs. patentes.
- **Exportação:** gera relatório técnico em `.docx` (com ficha metodológica, query CQL, gráficos e tabela de anterioridade) e base limpa em `.xlsx`.
- **100% local:** banco de dados e credenciais ficam armazenados apenas na sua máquina (`%LOCALAPPDATA%\PatMat`).

---

## Como ativar buscas reais (EPO OPS)

O PatMat já funciona de imediato no **Modo Demonstração**. Para consultar a base real do Escritório Europeu de Patentes (gratuito):

1. Crie uma conta em [developers.epo.org](https://developers.epo.org/) e gere um app para obter sua `Consumer Key` e `Consumer Secret`.
2. Abra o PatMat, acesse a aba **Configurações**, insira as credenciais e clique em **Salvar** e **Testar conexão**.

---

## Aviso legal

O PatMat é uma ferramenta de apoio preliminar à pesquisa e prospecção tecnológica. Os relatórios gerados não substituem busca oficial no INPI nem parecer jurídico de propriedade industrial.
