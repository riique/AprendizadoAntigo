# Dinheiro por Dia Útil

Descubra quanto você pode acumular ao reservar um valor em cada dia útil. Este programa de terminal faz projeções mensais e anuais de forma direta, sem planilhas ou cálculos manuais.

## O que o programa faz

- calcula a economia estimada para um ano, considerando 254 dias úteis;
- projeta o total para vários anos;
- faz uma estimativa mensal com 21 dias úteis por mês;
- permite repetir os cálculos durante a mesma execução.

> [!NOTE]
> Os resultados são estimativas baseadas em quantidades fixas de dias úteis. O programa não consulta calendários e não desconta feriados específicos.

## Requisitos

- Python 3

## Como executar

```bash
git clone https://github.com/riique/Dinheiro-Por-Dia-Util.git
cd Dinheiro-Por-Dia-Util
python Dinheiro-Por-Dia-Util.py
```

Escolha uma opção no menu e informe o valor que pretende guardar por dia útil.

## Exemplo do cálculo

Se você guardar `R$ 10` por dia, a projeção anual usa:

```text
R$ 10 × 254 dias úteis = R$ 2.540
```

## Tecnologias

- Python
- biblioteca padrão (`time`)

## Contribuição

Encontrou um problema ou quer tornar os cálculos mais precisos? Abra uma issue ou envie um pull request.

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE).
