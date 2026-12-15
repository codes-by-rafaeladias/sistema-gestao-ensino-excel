# Power Query

## O que é?

O Power Query é uma ferramenta da Microsoft utilizada para importar, limpar, transformar e combinar dados de diferentes fontes.

Ele permite realizar operações do processo ETL (Extract, Transform, Load):
- Extract (Extração): obter dados de diferentes fontes, como arquivos CSV, Excel, bancos de dados e páginas da Web.
- Transform (Transformação): limpar, organizar, filtrar, modificar e combinar os dados.
- Load (Carregamento): carregar os dados transformados em um destino, como uma planilha do Excel ou o Power BI.
Uma das principais vantagens do Power Query é permitir que as transformações realizadas sejam salvas e reaplicadas sempre que os dados forem atualizados.

## Como utilizar?

No Excel, utilizamos a guia Dados para importar informações de fontes externas.

O procedimento básico é:
1. Acesse a guia Dados.
2. Clique em Obter Dados.
3. Selecione a fonte desejada, como Texto/CSV ou Pasta de Trabalho do Excel.
4. Localize e selecione o arquivo.
5. Clique em Transformar Dados para abrir o Editor do Power Query.
6. Realize as transformações necessárias.
7. Clique em Fechar e Carregar para enviar os dados ao Excel.

## Aplicação no projeto
Neste projeto, utilizaremos o Power Query para importar os dados de alunos, professores e disciplinas.

Como os arquivos já estão previamente tratados, realizaremos apenas os seguintes procedimentos:
1. Crie uma pasta de trabalho no Excel chamada sistema-gestao-ensino-excel.xlsx.
2. Na guia Dados, clique em Obter Dados para importar o arquivo CSV correspondente às avaliações disponível na pasta dados deste repositório.
3. Abrir o Editor do Power Query clicando em Transformar Dados.
4. Verificar se a primeira linha foi reconhecida como cabeçalho. Caso não tenha sido, selecionar Usar a Primeira Linha como Cabeçalho.
5. Conferir os tipos de dados das colunas.
6. Clicar em Fechar e Carregar.
7. Uma planilha chamada AVALIACOES estará disponível com os dados.