No módulo `scripts` você pode encontrar vários métodos úteis para sua análise de dados.
Aqui vamos mostrar alguns deles e exemplos de uso no [Pandas](https://pandas.pydata.org/).

### Convertendo valores de string para float

O método `currency_to_float` é útil para converter valores monetários que estão em formato de texto.
Exemplo:

```python
from scripts.parsers import currency_to_float


mayor_df["VR_RECEITA"] = mayor_df["VR_RECEITA"].apply(currency_to_float)
```

A coluna `mayor_df["VR_RECEITA"]`, que tinha um valor em formato de texto (e.g. `1000,90`),
vai passar a ter valores `float`.