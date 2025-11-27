<h1>README — Projeto de Regressão Linear em R</h1>

Este projeto apresenta uma análise simples, porém completa, utilizando regressão linear para investigar a relação entre duas variáveis: Frequência Anual (FrqAnual) e Custo Inicial (CusInic). A ideia central é entender se existe uma tendência consistente entre essas duas variáveis e, com isso, construir um modelo capaz de realizar previsões confiáveis.

O processo começa com a inspeção inicial do conjunto de dados, onde verificamos a estrutura, dimensões e primeiras linhas da base. Essa etapa é essencial para garantir que as variáveis estejam organizadas corretamente e que não haja problemas de formatação ou inconsistências que possam prejudicar a modelagem.

Em seguida, ajustamos um modelo de regressão linear simples, no qual o Custo Inicial é considerado como variável dependente e a Frequência Anual como variável explicativa. Esse modelo matemático permite quantificar a relação entre as duas variáveis por meio de coeficientes estimados, que indicam quanto o custo tende a aumentar ou diminuir conforme a frequência anual varia. Após ajustar o modelo, realizamos uma análise estatística detalhada, observando métricas como R², valores-p, erros padrão e significância dos coeficientes. Esses indicadores ajudam a avaliar a força da relação e a qualidade do ajuste.

A etapa de visualização gráfica reforça a análise quantitativa. O projeto inclui a construção de um gráfico de dispersão que ilustra todos os pontos observados, acompanhado pela reta de regressão ajustada. Essa visualização facilita a interpretação do comportamento dos dados e permite verificar visualmente a tendência linear entre a frequência e o custo.

Com o modelo treinado, realizamos uma previsão prática utilizando um valor específico de frequência anual. Essa previsão é apresentada de forma clara e formatada, permitindo identificar de maneira objetiva qual seria o custo inicial estimado para esse cenário. Além disso, também é calculado o intervalo de confiança dessa estimativa, o que fornece uma medida da incerteza envolvida na previsão e garante maior robustez à análise.

De forma geral, este projeto demonstra todo o fluxo de uma regressão linear simples: desde a leitura e exploração dos dados até a modelagem, visualização e previsão.
