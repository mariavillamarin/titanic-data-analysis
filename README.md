# Análise Exploratória do Dataset Titanic

Este projeto apresenta uma análise exploratória do dataset **Titanic**, utilizando a linguagem R e o ambiente RStudio. O objetivo é carregar os dados, transformar variáveis categóricas em fatores, gerar gráficos exploratórios e produzir resumos estatísticos por grupos.

## Objetivo

O principal objetivo da atividade é analisar informações dos passageiros do Titanic, observando relações entre variáveis como idade, tarifa paga, sexo, classe da passagem, porto de embarque e sobrevivência.

A análise busca responder questões como:

* Como a idade dos passageiros se distribui?
* Existe relação entre tarifa paga e classe do passageiro?
* A sobrevivência varia conforme o sexo?
* A sobrevivência varia conforme a classe?
* As médias e medianas de idade mudam entre grupos de sexo e classe?

## Dataset utilizado

Foi utilizado o dataset `titanic_train`, disponível no pacote `titanic` do R.

O conjunto de dados contém informações sobre passageiros do Titanic, incluindo variáveis como:

* `PassengerId`: identificador do passageiro;
* `Survived`: indica se o passageiro sobreviveu;
* `Pclass`: classe da passagem;
* `Name`: nome do passageiro;
* `Sex`: sexo;
* `Age`: idade;
* `SibSp`: número de irmãos/cônjuges a bordo;
* `Parch`: número de pais/filhos a bordo;
* `Ticket`: número do bilhete;
* `Fare`: tarifa paga;
* `Cabin`: cabine;
* `Embarked`: porto de embarque.

## Pacotes utilizados

Foram utilizados os seguintes pacotes em R:

```r
library(titanic)
library(ggplot2)
library(dplyr)
```

O pacote `titanic` foi usado para carregar o dataset.
O pacote `ggplot2` foi usado para gerar gráficos.
O pacote `dplyr` foi usado para manipular e agrupar os dados.

## Etapas da análise

A análise foi desenvolvida em um arquivo R Markdown (`.Rmd`) e organizada nas seguintes etapas:

1. Carregamento das bibliotecas necessárias;
2. Carregamento do dataset Titanic;
3. Visualização inicial dos dados com `head()`, `dim()`, `str()` e `summary()`;
4. Transformação de variáveis categóricas em fatores;
5. Criação de fator ordenado para a variável `Pclass`;
6. Gráfico de idade frente à tarifa;
7. Gráfico de idade frente à tarifa com diferenciação por classe;
8. Aplicação de faceting por sexo e porto de embarque;
9. Boxplot da idade agrupada por sexo;
10. Barplot da sobrevivência por classe;
11. Análise da sobrevivência em função do sexo;
12. Análise da sobrevivência em função da classe;
13. Histograma da idade;
14. Agrupamento com `dplyr` por sexo e classe, calculando média, contagem e mediana.

## Transformação de variáveis

As variáveis categóricas foram transformadas em fatores utilizando `lapply`, conforme solicitado na atividade. A variável `Pclass` foi tratada como fator ordenado, pois representa uma hierarquia entre primeira, segunda e terceira classe.

Exemplo:

```r
vars_factor <- c("Survived", "Sex", "Embarked")

df[vars_factor] <- lapply(df[vars_factor], factor)

df$Pclass <- ordered(
  df$Pclass,
  levels = c(1, 2, 3),
  labels = c("Primera", "Segunda", "Tercera")
)
```

## Principais análises gráficas

Foram gerados diferentes gráficos para explorar o comportamento dos dados:

* Gráfico de dispersão entre idade e tarifa;
* Gráfico de dispersão entre idade e tarifa colorido por classe;
* Gráfico com faceting por sexo e porto de embarque;
* Boxplot da idade por sexo;
* Barplot da sobrevivência por classe;
* Barplot da sobrevivência por sexo;
* Histograma da idade.

Esses gráficos permitiram observar padrões importantes, como maior concentração de tarifas baixas, maior tarifa média na primeira classe e diferenças de sobrevivência entre homens e mulheres.

## Agrupamento com dplyr

Foi realizada uma análise agrupando os dados por `Sex` e `Pclass`, com o objetivo de calcular medidas estatísticas da idade em cada grupo.

```r
resumen_sex_pclass <- df %>%
  group_by(Sex, Pclass) %>%
  summarise(
    media_edad = mean(Age, na.rm = TRUE),
    conteo_total = n(),
    conteo_edad_valida = sum(!is.na(Age)),
    mediana_edad = median(Age, na.rm = TRUE),
    .groups = "drop"
  )
```

Esse agrupamento permitiu comparar a idade média e a mediana entre homens e mulheres de diferentes classes.

## Conclusões

A análise mostra que a sobrevivência no Titanic esteve relacionada a variáveis como sexo e classe do passageiro. As mulheres apresentaram maior proporção de sobrevivência em relação aos homens. Além disso, os passageiros da primeira classe tiveram maior proporção de sobreviventes quando comparados aos passageiros da terceira classe.

A distribuição da idade mostrou maior concentração de passageiros adultos jovens, especialmente entre 20 e 40 anos. No entanto, a variável `Age` possui valores ausentes, o que limita parcialmente algumas conclusões.

A análise agrupada com `dplyr` mostrou diferenças entre os grupos formados por sexo e classe. Porém, nem todas as categorias possuem o mesmo número de observações, e alguns grupos possuem menos idades válidas. Portanto, as conclusões devem ser interpretadas com cautela, principalmente nos grupos com menor quantidade de dados.

## Como executar o projeto

Para executar a análise:

1. Abra o arquivo `.Rmd` no RStudio;
2. Instale os pacotes necessários, caso ainda não estejam instalados;
3. Execute os blocos de código individualmente ou clique em **Knit**;
4. O RStudio irá gerar um relatório em formato HTML com os códigos, gráficos e interpretações.

## Autor

Atividade desenvolvida como parte do estudo de análise de dados com R, utilizando o dataset Titanic.
