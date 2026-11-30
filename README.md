# Quem sobreviveu ao Titanic?

Análise exploratória dos 891 passageiros da base `titanic` (`seaborn.load_dataset('titanic')`). O objetivo é entender o que se associa à sobrevivência e testar se quem sobreviveu pagou uma tarifa diferente de quem não sobreviveu.

## Perguntas

1. A taxa de sobrevivência muda entre homens e mulheres e entre as classes de embarque?
2. Crianças tiveram mais chance de sobreviver? Como a idade se distribui entre os dois grupos?
3. Quem sobreviveu pagou uma tarifa diferente de quem não sobreviveu? (teste de hipótese)

## O que deu

Sexo e classe foram os fatores mais fortes. Sobreviveram 74,2% das mulheres e 18,9% dos homens. Por classe, a taxa foi de 63,0% na 1ª, 47,3% na 2ª e 24,2% na 3ª. As mulheres da 3ª classe (50%) se saíram melhor que os homens da 1ª (37%).

A idade pesa pouco, exceto nas pontas: 58% das crianças até 12 anos sobreviveram (n = 69) contra 23% das pessoas acima de 60 (n = 22). A idade mediana é 28 nos dois grupos.

A tarifa mediana dos sobreviventes foi de £ 26,00 e a dos não sobreviventes, £ 10,50. A diferença é estatisticamente significativa, mas em boa parte reflete a classe: dentro da 3ª classe ela deixa de existir.

## Teste de hipótese

- **H₀:** a distribuição da tarifa é a mesma entre sobreviventes e não sobreviventes.
- **H₁:** as distribuições são diferentes (bilateral).
- **α:** 0,05.
- **Teste:** Mann-Whitney U, porque a tarifa é muito assimétrica e as premissas de normalidade e de variâncias iguais não se sustentam (Shapiro-Wilk e Levene).
- **Resultado:** U = 129.952, p = 4,6 × 10⁻²². Rejeito H₀.
- **Tamanho do efeito:** probabilidade de superioridade de 0,69 e correlação rank-biserial de 0,38, um efeito moderado.

O resultado se mantém com Welch em log(1 + tarifa) e sem as linhas duplicadas. Por classe, a diferença aparece na 1ª (p ≈ 7 × 10⁻⁵) e na 2ª (p ≈ 0,004), mas não na 3ª (p ≈ 0,20).

## Arquivos

- `analise_titanic.ipynb`: o notebook com a análise completa, já executado.
- `dados/titanic_original.csv`: a base exatamente como veio do seaborn (891 linhas, 15 colunas), sem alterações.
- `dados/titanic_tratado.csv`: a base depois da limpeza (891 linhas, 17 colunas).
- `requirements.txt`: bibliotecas usadas.

## Sobre os dados

Cada linha é um passageiro. As colunas principais são `survived` (0 ou 1), `pclass`, `sex`, `age`, `sibsp`, `parch`, `fare`, `embarked` e `deck`.

A limpeza é feita numa cópia em memória; o arquivo original nunca é sobrescrito.

- `age` tem 177 nulos (19,9%). Não imputei, e as análises de idade usam os 714 passageiros com o dado.
- `deck` tem 688 nulos (77,2%). Preenchi com "Desconhecido" e não usei a coluna.
- `embarked` e `embark_town` têm 2 nulos cada, preenchidos com a moda (Southampton).
- Há 107 linhas duplicadas. Mantive, porque a base não tem identificador de passageiro, e repeti o teste sem elas.
- Removi `alive` e `class`, que repetem `survived` e `pclass`.
- Mantive os valores extremos de `fare`, que são tarifas reais, e usei métodos robustos a eles.

## Como rodar

Para só ver os resultados, basta abrir `analise_titanic.ipynb` no GitHub ou no VS Code.

Para executar, é preciso Python 3.10 ou mais novo. Dentro da pasta do projeto:

```bash
pip install -r requirements.txt
python -m jupyter lab
```

Abra o notebook e use **Run → Run All Cells**. O `.ipynb` precisa ficar na mesma pasta que `dados/`.

No Google Colab, envie o notebook e use **Ambiente de execução → Executar tudo**. Sem a pasta `dados/`, ele carrega a base direto do seaborn e cria a pasta para salvar o arquivo tratado.

## Limitações

- Os dados são observacionais. Tarifa, classe e sexo estão misturados, e faltam variáveis como a posição da cabine e a distância dos botes, então nada aqui prova causa.
- Faltam 19,9% das idades. Se a ausência não for aleatória, as taxas por faixa etária podem estar enviesadas.
- A base cobre 891 de cerca de 2.200 pessoas a bordo, e não se sabe como foram escolhidas. Os grupos pequenos (idosos e crianças) têm bastante incerteza.
- O teste compara as tarifas sem controlar outras variáveis. Uma regressão logística com classe, sexo, idade e tarifa seria o próximo passo.
