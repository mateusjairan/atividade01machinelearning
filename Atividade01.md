---

### **Trabalho de Introdução ao Machine Learning**

**Nome:** Mateus Jairan de Sousa Rodrigues
**Data:** 13 de setembro de 2025

---

### **1. Explique, com suas palavras, o que é machine learning.**

**Machine Learning** (ou Aprendizado de Máquina) é um campo da inteligência artificial focado em desenvolver algoritmos que permitem aos computadores aprender a partir de dados. Em vez de serem programados com regras explícitas para resolver um problema, os sistemas de machine learning são "treinados" com grandes volumes de dados, identificando padrões e criando seus próprios modelos de decisão. O objetivo é que, após o treinamento, a máquina seja capaz de fazer previsões ou tomar decisões sobre novos dados que nunca viu antes.

### **2. Explique o conceito de conjunto de treinamento, conjunto de validação e conjunto de teste em machine learning.**

Para desenvolver um modelo confiável, o conjunto de dados total é dividido em três partes, cada uma com um propósito específico, de forma análoga à preparação de um estudante para uma prova:

* **Conjunto de Treinamento:** Corresponde a maior parte dos dados (cerca de 70-80%). É o *material de estudo* do modelo. O algoritmo utiliza esses dados para aprender os padrões e ajustar seus parâmetros internos.
* **Conjunto de Validação:** É uma porção menor de dados (10-15%) usada como um *simulado*. Durante a fase de otimização, o desempenho do modelo é verificado neste conjunto para ajustar suas configurações (hiperparâmetros) e evitar que ele apenas "decore" os dados de treino sem conseguir generalizar.
* **Conjunto de Teste:** É a última parte dos dados (10-15%), usada apenas uma vez, no final. Funciona como a *prova final*, fornecendo uma avaliação imparcial de como o modelo se comportará em um cenário real com dados completamente novos.

### **3. Explique como você lidaria com dados ausentes em um conjunto de dados de treinamento.**

Lidar com dados ausentes é uma etapa crucial no pré-processamento de dados. As abordagens mais comuns são:

1.  **Remoção:** A estratégia mais simples. Pode-se remover as linhas inteiras que contêm dados faltantes (se forem poucas) ou remover a coluna inteira (se uma grande porcentagem dos seus valores estiver ausente), embora isso possa levar à perda de informações.
2.  **Imputação (Preenchimento):** Consiste em substituir os valores ausentes por estimativas.
    * **Imputação Simples:** Para dados numéricos, pode-se usar a média ou a mediana da coluna. Para dados categóricos (texto), usa-se a moda (o valor mais frequente).
    * **Imputação Preditiva:** Uma técnica mais avançada onde um outro modelo de machine learning é usado para prever qual seria o valor ausente com base nas outras características daquela observação.

A escolha da melhor técnica depende da quantidade de dados ausentes e da natureza do problema.

### **4. O que é uma matriz de confusão e como ela é usada para avaliar o desempenho de um modelo preditivo?**

A **Matriz de Confusão** é uma tabela que resume o desempenho de um modelo de classificação. Ela mostra uma visão detalhada dos acertos e erros do modelo, comparando os valores reais com as previsões feitas. A matriz é dividida em quatro quadrantes:

* **Verdadeiro Positivo (VP):** O modelo previu "positivo" e o valor real era "positivo". (*Acerto*)
* **Verdadeiro Negativo (VN):** O modelo previu "negativo" e o valor real era "negativo". (*Acerto*)
* **Falso Positivo (FP):** O modelo previu "positivo", mas o valor real era "negativo". (*Erro, "alarme falso"*)
* **Falso Negativo (FN):** O modelo previu "negativo", mas o valor real era "positivo". (*Erro, "deixou passar"*)

Ela é usada para calcular métricas de avaliação mais precisas do que a simples acurácia, como **Precisão** (mede a qualidade das previsões positivas) e **Recall** (mede a capacidade do modelo de encontrar todos os casos positivos). Isso é vital em cenários onde o custo de um tipo de erro é maior que o outro, como em diagnósticos médicos.

### **5. Em quais áreas (tais como construção civil, agricultura, saúde, manufatura, entre outras) você acha mais interessante aplicar algoritmos de machine learning?**

Embora todas as áreas citadas possuam um enorme potencial para se beneficiar do machine learning, considero as aplicações na **Saúde** e na **Agricultura** as mais interessantes e de maior impacto.

Na **Saúde**, o machine learning tem o potencial de revolucionar a medicina. Algoritmos de visão computacional podem analisar exames de imagem (raios-x, ressonâncias) para detectar doenças, como o câncer, em estágios iniciais com uma precisão impressionante. Além disso, a capacidade de analisar dados genéticos e clínicos permite o desenvolvimento de tratamentos personalizados, aumentando a eficácia e salvando vidas.

Na **Agricultura**, a aplicação de IA, conhecida como "Agricultura de Precisão", é fundamental para a sustentabilidade global. Modelos de machine learning podem analisar imagens de drones e satélites para monitorar a saúde das plantações, prever safras e otimizar o uso de recursos como água e fertilizantes. Isso não só aumenta a produtividade, mas também reduz custos e o impacto ambiental, ajudando a garantir a segurança alimentar para uma população crescente.

Portanto, por seu impacto direto no bem-estar humano e na sustentabilidade do planeta, acredito que a saúde e a agricultura são as fronteiras mais promissoras para a aplicação do machine learning.