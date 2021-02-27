Nessa página você encontra informações gerais sobre os dados.

## Onde encontrá-los?

### Dados coletados por nós

Por enquanto, as bases de dados estão abrigadas no [Kaggle](https://www.kaggle.com/dadosabertosdefeira/).
Você pode baixar os arquivos lá ou executar os nossos coletores utilizando a [Maria Quitéria](https://github.com/DadosAbertosDeFeira/maria-quiteria/).

### Outras bases de dados

* [Portal da Transparência da prefeitura de Feira de Santana](http://www.transparencia.feiradesantana.ba.gov.br/): aqui dados como despesas, receitas, contratos, multas de trânsito
* [Portal da Transparência da câmara de vereadores de Feira de Santana](https://www.transparencia.feiradesantana.ba.leg.br/): aqui dados como despesas, receitas, contratos, servidores
* [Tribunal de Contas dos Municípios da Bahia](https://www.tcm.ba.gov.br/): dados dos servidores e salários, despesas com saúde, publicidade e educação, obras
* [Base dos Dados](https://basedosdados.org/): aqui bases de dados como das [eleições](https://basedosdados.org/dataset/br-tse-eleicoes), [Relação Anual de Informações Sociais (RAIS)](https://basedosdados.org/dataset/br-me-rais) e mais
* [brasil.io](https://brasil.io/): dados como beneficiários do auxílio emergencial e números da COVID-19
* [Minha Receita](http://minhareceita.org/): uma API para consultar dados da receita federal sobre empresas (CNPJs, sócios etc)

## Limpeza de dados

Temos alguns métodos para te auxiliar na limpeza dos dados.
Veja [aqui](https://github.com/DadosAbertosDeFeira/analises/wiki/M%C3%A9todos-utilit%C3%A1rios-e-exemplos)
quais são eles e exemplo de uso com o Pandas.

Caso tenha algum método que você acha que análises diferentes podem se beneficiar, fique a vontade para abrir uma _issue_.

## Dicionário de dados

Cada pacote de dados deve ter um arquivo chamado `tableschema.json` junto com o CSV ou JSON.
Eles serão responsáveis por explicar campo a campo. Veja cada um deles em nosso [empacotador de dados](https://github.com/DadosAbertosDeFeira/empacotador).

Na próxima seção documentamentos dados que ainda não são coletados por nós mas estão disponíveis
no portal da transparência.

### Despesas

Os dados das despesas da Prefeitura e da Câmara são bastante similares. Algumas informações são importantes ter em mente:

* Fase: pode ser Empenho, Liquidação ou Pagamento. Cada uma equivale a um status do momento dessa despesa no órgão público. [Aqui](https://www.aspec.com.br/blog/restos-a-pagar-3-fases-que-compoem-a-despesa-publica/) uma explicação simples e fácil de entender. Cada despesa deve passar por esses três estágios.
* Natureza: a natureza das despesas representa os grupos e subgrupos da despesa pública. O Tribunal de Contas do Município da Bahia tem o seu [arquivo de naturezas das despesas](http://www.tcm.ba.gov.br/wp-content/uploads/2019/10/tabespecificacaodespesa2020.xls), que pode diferir dos demais estados. Mais detalhes a respeito no dicionário de dados das [despesas orçamentárias por natureza](classificacao_orcamentaria.md).

#### Despesas da Prefeitura

| Atributo | Campo        | Formato           | Exemplo  |
| ------------- | ------------- |:-------------:| -----:|
| Data da publicação | `data_publicacao`      | Data: DD/MM/YYYY | 18/01/2010 |
| Fase | `fase`      | Texto: `EMPENHO`, `LIQUIDAÇÃO` ou `PAGAMENTO` | LIQUIDAÇÃO |
| Credor | `credor`      | Texto: nome fantasia ou nome de uma pessoa | DIVIMED COM. PROD. HOSPITALARE |
| Valor | `valor`      | Texto | R$         91,60 |
| Número | `numero`      | Texto | 00194/10 |
| CNPJ ou CPF | `cpf_ou_cnpj`      | Texto | 00.242.167/0001-18 |
| Data do pagamento | `data_pagamento`      | Data: DD/MM/YYYY | 18/01/2010 |
| Número do processo | `numero_processo`      | Texto | 21123021/09 |
| Bem ou serviço prestado | `bem_ou_servico_prestado`      | Texto | COMPRA DE SABONETE LIQUIDO |
| Natureza | `natureza`      | Texto | 339030210000 - Mat. de Limpeza e Prod.de Higieniza |
| Ação | `acao`      | Texto | 2075 - Manutencao da FHFS |
| Função<a name="function-note">1</a> | `funcao`      | Texto | 10 - SAUDE |
| Subfunção<a name="function-note">1</a> | `subfuncao`      | Texto | 302 - ASSISTENCIA HOSPITALAR E AMBUL |
| Processo licitatório | `processo_licitatorio`      | Texto | TOMADA DE PRECO |
| Fonte de Recurso | `fonte_recurso`      | Texto | 0002 - REC.IMP.TRANSF.IMP.SAUDE 15% |

<sup>[1](#function-note)</sup> Uma lista com funções e subfunções pode ser encontrada [aqui](http://www.tesouro.fazenda.gov.br/documents/10180/456785/Classifica%C3%A7%C3%A3o+Funcional.pdf/aa2723e7-850f-4098-9c4c-4e194f0f914c) no site do Ministério da Fazenda. O Tribunal de Contas do Município tem o seu [arquivo de naturezas das despesas](http://www.tcm.ba.gov.br/wp-content/uploads/2019/10/tabespecificacaodespesa2020.xls), que é as naturezas que aparecem nos gastos da Prefeitura e da Câmara.

#### Despesas da Câmara

| Atributo                               | Campo                     |                    Formato                    |                                            Exemplo |
| -------------------------------------- | ------------------------- | :-------------------------------------------: | -------------------------------------------------: |
| Data da publicação                     | `data_publicacao`         |               Data: DD/MM/YYYY                |                                         18/01/2010 |
| Fase                                   | `fase`                    | Texto: `EMPENHO`, `LIQUIDAÇÃO` ou `PAGAMENTO` |                                         LIQUIDAÇÃO |
| Credor                                 | `credor`                  |  Texto: nome fantasia ou nome de uma pessoa   |                     DIVIMED COM. PROD. HOSPITALARE |
| Valor                                  | `valor`                   |                     Texto                     |                                R$         7.009,01 |
| Número                                 | `numero`                  |                     Texto                     |                                           00194/10 |
| CNPJ ou CPF                            | `cpf_ou_cnpj`             |                     Texto                     |                                 00.242.167/0001-18 |
| Data do pagamento                      | `data_pagamento`          |               Data: DD/MM/YYYY                |                                         18/01/2010 |
| Número do processo                     | `numero_processo`         |                     Texto                     |                                        21123021/09 |
| Bem ou serviço prestado                | `bem_ou_servico_prestado` |                     Texto                     |                         COMPRA DE SABONETE LIQUIDO |
| Natureza                               | `natureza`                |                     Texto                     | 339030210000 - Mat. de Limpeza e Prod.de Higieniza |
| Função<a name="function-note">1</a>    | `funcao`                  |                     Texto                     |                                         10 - SAUDE |
| Subfunção<a name="function-note">1</a> | `subfuncao`               |                     Texto                     |               302 - ASSISTENCIA HOSPITALAR E AMBUL |
| Processo licitatório                   | `processo_licitatorio`    |                     Texto                     |                                    TOMADA DE PRECO |
| Fonte de Recurso                       | `fonte_recurso`           |                     Texto                     |                0002 - REC.IMP.TRANSF.IMP.SAUDE 15% |

<sup>[1](#function-note)</sup> Uma lista com funções e subfunções pode ser encontrada [aqui](http://www.tesouro.fazenda.gov.br/documents/10180/456785/Classifica%C3%A7%C3%A3o+Funcional.pdf/aa2723e7-850f-4098-9c4c-4e194f0f914c) no site do Ministério da Fazenda. O Tribunal de Contas do Município tem o seu [arquivo de naturezas das despesas](http://www.tcm.ba.gov.br/wp-content/uploads/2019/10/tabespecificacaodespesa2020.xls), que é as naturezas que aparecem nos gastos da Prefeitura e da Câmara.
