
<img width="751" height="500" alt="synthetic-identity-fraud-detection-ai" src="https://github.com/user-attachments/assets/668ede7d-59f1-408d-8867-f7f8b7d1c496" />


# SparkML
Este repositório foi criado para armazenar alguns exemplos e projetos realizados da matéria de Big Data da Unicamp, abaixo vou deixxar o link do dataset para vocês baixarem e realizar a execução dos blocos de código do Notbook, não subir o arquivo csv no repositório porque o dataset é grande.

https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Bem Pessoal este é um Pipeline de Pyspark com Machine Learning, neste repositório está o meu Baseline o projeto sem Tuning e sem ajustes de Hiperparâmetros, e é algo que vou ajustando com o tempo, utilizei o algoritmo chamado RandomForest no meu baseline, onde obteve uma Acurácia de 99% o que é legal, mas é bastante intrigante, pelo fato de os dados ter mais transações não fraudulentas do que fraudulentas, mostra que essa não é uma métrica que devemos fixar os nossos olhos para avaliar o nosso modelo, partindo desse pressuposto analisei outras métricas para chegar a uma conclusão, observei o Recall, a Precisão e a AUC, e ambos estão convergindo ali na casa dos 70 a 77%, o que mostra um bom desempenho levando em conta o fato de eu não realizar ajustes de hiperparâmetros até o momento, significa que estamos no caminho certo e não posso descartar totalmente esse meu baseline que é o ponto de partida para realizar uma previsão consistente, irei fazer outros testes com outros algoritmos a exemplo da Regressão Logística, para fazer a comparação entre os dois modelos.
