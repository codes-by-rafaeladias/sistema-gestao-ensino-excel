- SOMA, MÉDIA, MÁXIMO e MÍNIMO.
- CONT.NÚM e CONT.VALORES.
- SOMASE e SOMASES.

# Fórmulas

Fórmulas permitem realizar operações sobre células. Neste capítulo, estudaremos as funções básicas, funções lógicas e funções de busca.

## Fórmulas Básicas

- Soma: Pode ser feita selecionando as células e clicando em: Σ ou utilizando =SOMA(CÉLULA1 + CÉLULA2)
- Subtração: =CÉLULA1-CÉLULA2
- Divisão: =CÉLULA1/CÉLULA2
- Multiplicação: =CÉLULA1*CÉLULA2
- Média: =MÉDIA(INTERVALO)
- Mínimo: =MÍNIMO(INTERVALO)
- Máximo: =MÁXIMO(INTERVALO)
- Maior: =MAIOR(INTERVALO, POSIÇÃO)
- Menor: =MENOR(INTERVALO, POSIÇÃO)

### Aplicação no Projeto

1. Acesse a planilha AVALIACOES e clique na célula A1. Em seguida selecione a guia Design da Tabela;
2. Renomeie a tabela para o nome "TbAvaliacoes";
3. Crie as colunas "Soma das Notas", "Média Final" e "Presença (%)" na tabela TbAvaliacoes;
4. Acesse a planilha RELATORIOS e crie a coluna Indicadores em A1. Nas linhas abaixo, digite "Maior média final", "Menor média final" e "Média das notas dos alunos";
5. Acesse a planilha AVALIACOES. Em L2, digite a fórmula "=SOMA(AVALIACOES[@[Nota1]:[Nota4]])". Assim, obteremos o resultado da soma das notas;
6. Em M2, use a fórmula "L2/4" para obter a média final;
7. Em N2, utilizamos a fórmula "=([@[Quantidade de aulas]]-[@[Quantidade de faltas]])/[@[Quantidade de aulas]]*100" para descobrir a porcentagem de presença do aluno;
8. Acesse novamente a planilha RELATORIOS para calcular alguns indicadores de desempenho;
9. Em B2, digite "=MÁXIMO(AVALIACOES[Média Final])" para resultar no valor da maior média final calculada;
10. Em B3, use a fórmula "=MENOR(AVALIACOES[Média Final]; 1)" para descobrir a menor média final;
11. Em B4, digite "=MÉDIA(AVALIACOES[Média Final])" para obter a média dos alunos.

## Fórmulas Lógicas

- SE: =SE(teste lógico;valor se verdadeiro;valor se falso)
- CONT.SE: =CONT.SE(intervalo; critérios)
- CONT.SES: =CONT.SES(intervalo_critérios1; critérios1; ...)
- SES: =SES(teste_lógico1; valor_se_verdadeiro1; ...)
- E: =E(lógico1; [lógico2]; ...)
- OU: =OU(lógico1; [lógico2]; ...)
- NÃO: =NÃO(lógico)
- SEERRO: =SEERRO(valor; valor_se_erro)
- SOMASE: =SOMASE(intervalo; critérios; [intervalo_soma])
- SOMASES: =SOMASES(intervalo_soma; intervalo_critérios1; critérios1; ...)

### Aplicação no Projeto

1. Acesse a planilha AVALIACOES;
2. Adicione à tabela TbAvaliacoes, duas colunas chamadas "Situação" e "Desempenho";
3. Na célula O2, digite "=SES(E([@[Média Final]]>=7; [@[Presença (%)]]>=75); "Aprovado"; E([@[Média Final]]<7; [@[Presença (%)]]>=75); "Recuperação"; [@[Presença (%)]]<75; "Reprovado")" para calcular a situação do aluno;
4. Em P2, digite "=SES(E([@[Média Final]]<7; [@[Média Final]]>=5); "Baixo"; [@[Média Final]]<5; "Muito baixo"; E([@[Média Final]]>=7; [@[Média Final]]<8); "Médio"; E([@[Média Final]]>=8; [@[Média Final]]<9); "Bom"; [@[Média Final]]>=9; "Ótimo")" para exibir o desempenho do aluno;
5. Acesse a planilha RELATORIOS. Vamos calcular mais indicadores utilizando contadores lógicos;
6. Preencha as células A5, A6, A7, A8, A9 e A10 com os seguintes valores: "Quantidade de alunos aprovados"; "Quantidade de alunos reprovados"; "Quantidade de alunos em recuperação"; "Taxa de aprovação "; "Quantidade de alunos em recuperação com desempenho baixo"; "Quantidade de alunos em recuperação com desempenho muito baixo";
7. As fórmulas para as células B5, B6, B7, B8, B9 e B10 são:
- B5 =CONT.SE(AVALIACOES[Situação]; "Aprovado")
- B6 =CONT.SE(AVALIACOES[Situação]; "Reprovado")
- B7 =CONT.SE(AVALIACOES[Situação]; "Recuperação")
- B8 =B5/SOMA(B5:B7)*100
- B9 =CONT.SES(AVALIACOES[Situação]; "Recuperação"; AVALIACOES[Desempenho]; "Baixo")
- B10 =CONT.SES(AVALIACOES[Situação]; "Recuperação"; AVALIACOES[Desempenho]; "Muito baixo")

## Fórmulas de Busca

Fórmulas usadas para localizar dados em uma planilha. 

- PROCV: =PROCV(valor_procurado; matriz_tabela; núm_índice_coluna; [procurar_intervalo])
- PROCH: =PROCH(valor_procurado; matriz_tabela; núm_índice_lin; [procurar_intervalo])
- PROCX: =PROCX(valor_procurado; matriz_procura; matriz_retorno; [se_não_encontrada]; [modo_correspondência]; [modo_pesquisa])
- ÍNDICE: =ÍNDICE(matriz; núm_linha; [núm_coluna])
- CORRESP: =CORRESP(valor_procurado; matriz_procurada; [tipo_correspondência])
- TRANSPOR: =TRANSPOR(matriz)
- FILTRO: =FILTRO(matriz; incluir; [se_vazio])
- ÚNICO: =ÚNICO(matriz; [por_coluna]; [exatamente_uma_vez])

### Aplicação no Projeto

1. Vamos criar uma tabela de disciplinas, contendo o nome da disciplina, professor e o total de aulas;
2. Na planilha RELATORIOS, preencha as fórmulas D1, E1 e F1 com os seguintes valores "Disciplina", "Professor", "Total de Aulas";
3. Em D2, use a fórmula "=ÚNICO(AVALIACOES[Disciplina])" para retornar os nomes das disciplinas;
4. Em E2, digite "=PROCV(D2; AVALIACOES[[Disciplina]:[Professor]]; 2; FALSO)" para retornar o nome do professor da disciplina. Arraste a fórmula para as outras linhas;
5. Em F2, digite "=PROCV(D5; AVALIACOES!D5:J54; 7; FALSO)" para retornar o total de aulas. Arraste a fórmula para as outras linhas.