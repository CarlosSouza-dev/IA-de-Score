# 🚀 IA de Score de Crédito

## 📋 Sobre o Projeto
Este projeto foi desenvolvido com o objetivo de criar um modelo de Machine Learning capaz de analisar o perfil de clientes e prever o seu score de crédito (ex: Ruim, Ok, Bom). A automação dessa análise permite uma tomada de decisão mais ágil e precisa em processos de concessão de crédito.

O projeto abrange todo o pipeline de dados: desde a importação e tratamento da base histórica, passando pela transformação de variáveis categóricas (Label Encoding), até o treinamento, avaliação do modelo e previsão em novos dados.

## 📂 Estrutura dos Arquivos
* **`IA SCORE.ipynb`**: Notebook principal contendo a análise exploratória, o pré-processamento dos dados, o treinamento dos algoritmos e a avaliação de precisão.
* **`clientes.csv`**: Base de dados histórica utilizada para treinar e testar a Inteligência Artificial.
* **`novos_clientes.csv`**: Base de dados inédita simulando novos clientes que precisam ter o score de crédito avaliado.
* **`encoders.pkl`**: Arquivo contendo os transformadores de categorias salvos. Garante que os novos clientes passem exatamente pelo mesmo tratamento de dados que a base de treino, evitando erros de previsão.

## 🛠️ Tecnologias Utilizadas
* **Python**
* **Pandas** (Manipulação e análise de dados)
* **Scikit-Learn** (Construção e avaliação dos modelos de Machine Learning)
* **Jupyter Notebook** (Ambiente de desenvolvimento)

## ⚙️ Como Executar
1. Clone este repositório para a sua máquina local:
   ```bash
   git clone [https://github.com/CarlosSouza-dev/IA-de-Score.git](https://github.com/CarlosSouza-dev/IA-de-Score.git)
2. Certifique-se de ter as bibliotecas necessárias instaladas. Você pode instalá-las via pip:
   ```Bash
   (pip install pandas scikit-learn jupyter)
   
3. Abra o arquivo IA SCORE.ipynb em seu ambiente Jupyter (VS Code, Jupyter Lab, etc.) e execute as células sequencialmente.

## 📊 Resultados e Conclusões
O modelo foi avaliado com base na sua acurácia (O modelo Random Forest obteve uma acurácia de 82%) ao prever os dados de teste. (Nota: O algoritmo com melhor desempenho e a acurácia exata obtida estão detalhados ao final do notebook).

Com o modelo treinado e os encoders estruturados, o sistema conseguiu classificar com sucesso a lista de novos_clientes.csv, demonstrando viabilidade para implementação em um cenário real.
