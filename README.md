# 🍞 Consumo de pães, torradas e biscoitos na pandemia de COVID-19

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Quarto](https://img.shields.io/badge/Quarto-revealjs-75AADB)
![Amostra](https://img.shields.io/badge/amostra-2.155%20adultos-green)

**Projeto I** da disciplina **Prática Estatística II** (Bacharelado em Estatística, UFF). Apresentação em slides que investiga quais características sociodemográficas, econômicas, antropométricas, da pandemia e emocionais estão associadas à **mudança no consumo de pães, torradas e biscoitos** durante a pandemia.

## 🎯 Pergunta de pesquisa

Quais fatores se associam à mudança no consumo desses alimentos, que são práticos, de longa validade e muito ligados a *comfort food*?

- **Dados:** questionário online (2022) do programa de pós-graduação em Nutrição da UFF, com **2.155 adultos** e sem dados faltantes.
- **Resposta:** mudança no consumo, em 4 categorias (diminuiu, não alterou, aumentou, não consome).
- **Explicativas:** 15 variáveis qualitativas e 4 quantitativas (idade, peso, altura e IMC).

## 📐 Metodologia

**Variáveis qualitativas x resposta**

- Teste **qui-quadrado** de independência, ou **exato de Fisher** quando alguma frequência esperada é menor que 5.
- **V de Cramér** para medir a intensidade da associação.
- **Resíduos padronizados**: caselas com $|z| > 1{,}96$ ficam acima ou abaixo do esperado.

**Variáveis quantitativas x resposta (4 grupos)**

- Normalidade por gráficos e Shapiro-Wilk; homocedasticidade pelo teste de **Levene**.
- Variâncias iguais: **ANOVA + Tukey**. Variâncias diferentes: **ANOVA de Welch + Games-Howell**.
- Nível de significância de 5%.

## 📌 Principais resultados

- **43%** aumentaram o consumo, **42%** não alteraram, **13%** diminuíram e **2%** não consomem.
- 8 das 15 variáveis qualitativas se associaram à resposta: dificuldade financeira, consulta com nutricionista, ansiedade, depressão, insônia, isolamento social, gênero e renda. Todas com intensidade fraca ($V < 0{,}15$); a maior foi dificuldade financeira ($V = 0{,}148$).
- Entre as quantitativas, **idade** e **IMC** diferiram entre os grupos: quem aumentou o consumo era mais jovem e tinha IMC maior que quem não alterou.
- O aumento foi mais frequente entre quem relatou dificuldade financeira e sofrimento emocional, compatível com a alimentação como resposta ao estresse (hipótese, não causa).

**Limitações:** amostra online não probabilística, respostas autorrelatadas e categoria "não consome" com só 38 pessoas.

## 📁 Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Apresentação renderizada (abra no navegador) |

## 🛠️ Tecnologias

R, Quarto (revealjs), `rstatix`, `kableExtra`, `ggplot2`, `dplyr`, `openxlsx`.

## 📚 Referência

Steele, E. M. et al. Mudanças alimentares na coorte NutriNet Brasil durante a pandemia de covid-19. *Revista de Saúde Pública*, v. 54, art. 91, 2020. DOI: [10.11606/s1518-8787.2020054002950](https://doi.org/10.11606/s1518-8787.2020054002950)

## 👤 Autor

**Gabriel Gonçalves** · [GitHub](https://github.com/Gonbriel)
