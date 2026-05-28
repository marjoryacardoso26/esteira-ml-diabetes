# Esteira de Aprendizado de Máquina - Predição de Diabetes

## 📋 Descrição do Projeto
Este projeto implementa uma esteira completa de Machine Learning para a classificação e predição de diagnósticos de diabetes com base em dados clínicos e exames de pacientes. O objetivo é criar um modelo preditivo utilizando o algoritmo XGBoost na nuvem da AWS (Amazon SageMaker), oferecendo uma ferramenta de suporte à decisão que pode agregar grande valor à gestão de regulação de leitos e triagem hospitalar (NIR).

A esteira cobre desde a análise descritiva inicial, tratamento e transformação de dados, divisão em subconjuntos, até o treinamento robusto na nuvem e avaliação por matriz de confusão.

## 🚀 Como Reproduzir a Execução
Siga o passo a passo abaixo dentro do ambiente do Amazon SageMaker Lab:

1. **Carregamento e Limpeza:** Execute as primeiras células para importar as bibliotecas (`pandas`, `boto3`, `sagemaker`) e carregar a base de dados de exames.
2. **Estatística Descritiva & Transformação:** O notebook aplica transformações nas linhas e colunas para isolar a variável alvo (`class`) na primeira posição da tabela, conforme exigido pelo XGBoost da AWS.
3. **Divisão dos Dados:** Execute o bloco que divide o conjunto de dados em 3 subconjuntos: Treinamento, Validação e Teste. O código enviará os arquivos automaticamente para o seu Bucket seguro do Amazon S3.
4. **Treinamento do Modelo:** Execute a célula de configuração do Estimador do SageMaker. Ela invocará o container oficial do XGBoost (`version='1.5-1'`) e disparará o método `.fit()`. Aguarde até que o status mude para `Completed`.
5. **Avaliação (Matriz de Confusão):** Execute o último bloco para gerar o gráfico visual (Heatmap) da Matriz de Confusão e analisar a acurácia dos diagnósticos gerados pelo modelo.
