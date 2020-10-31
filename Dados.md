Nessa página você encontra informações gerais sobre os dados.

## Onde encontrá-los?

Por enquanto, as bases de dados estão abrigadas no [Kaggle](https://www.kaggle.com/anapaulagomes/datasets).
Você pode baixar os arquivos lá ou executar os nossos coletores utilizando a [Maria Quitéria](https://github.com/DadosAbertosDeFeira/maria-quiteria/).

## Limpeza de dados

Temos alguns métodos para te auxiliar na limpeza dos dados.
Veja [aqui](https://github.com/DadosAbertosDeFeira/analises/wiki/M%C3%A9todos-utilit%C3%A1rios-e-exemplos)
quais são eles e exemplo de uso com o Pandas.

Caso tenha algum método que você acha que análises diferentes podem se beneficiar, fique a vontade para abrir uma _issue_.

## Classificação orçamentária

Ou Classificação da Receita e Despesa Orçamentária por Natureza.

O ato nº 456/2019 do Tribunal de Contas dos Municípios do Estado da Bahia estabeleces classificações da receita e da despesa orçamentárias. Ambas estão disponíveis na [seção de contabilidade do site do TCM-BA](https://www.tcm.ba.gov.br/contabilidade-municipal/).

#### Natureza das despesas

O código da natureza das despesas tem 8 dígitos e cada posição representa um grupo ou subgrupos.

Exemplos:

| Código   | Descrição                                                    | Código Superior |
| -------- | ------------------------------------------------------------ | --------------- |
| 30000000 | Despesas Correntes                                           | 0               |
| 31000000 | Pessoal e Encargos Sociais                                   | 30000000        |
| 31300000 | Transferências a Estados e ao Distrito Federal               | 31000000        |
| 31301100 | Vencimentos e Vantagens Fixas - Pessoal Civil                | 31300000        |
| 31301101 | Vencimento e vantagens fixas Pessoal Civil (Vencimento Básico) | 31301100        |

O arquivo da natureza das despesas pode ser encontrada [aqui](http://www.tcm.ba.gov.br/wp-content/uploads/2019/10/tabespecificacaodespesa2020.xls) (um `.csv` está disponível [aqui](https://gist.githubusercontent.com/anapaulagomes/379525586f941a1183aa448dad282f90/raw/378f01c23f0ead542a88fde6274b12ba82b84f8e/especificacao-despesas-tcm-bahia.csv)). Verifique nosso módulo `scripts` para encontrar métodos para te auxiliar a identificar qual é o código da classificação analisada. 

Entenda mais:

https://www.fazenda.sp.gov.br/SigeoLei131/Paginas/ArquivosLC/LC_131_Despesas.pdf
http://www.usp.br/df2/arquivos/legislacao/PortariaCO_09_2018-Consolidada.pdf
