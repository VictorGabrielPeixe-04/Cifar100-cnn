# CIFAR-100: classificação de imagens com CNN

Projeto da disciplina **Tendências em Ciência da Computação (Ciência de Dados e Aprendizagem de Máquina)**, da Universidade Cruzeiro do Sul. O objetivo é classificar as imagens do **CIFAR-100** (60.000 imagens coloridas de 32x32 pixels, em 100 classes) usando redes neurais convolucionais (CNN) com Keras/TensorFlow.

## Sobre o dataset
- 50.000 imagens de treino e 10.000 de teste
- 100 classes, com 500 imagens de treino e 100 de teste por classe
- Imagens RGB de 32x32 pixels (valores de 0 a 255)
- Baixado automaticamente pelo Keras: `keras.datasets.cifar100.load_data()`

## Etapas do projeto
1. **Análise exploratória e pré-processamento** (`enun2.ipynb`): estrutura do dataset, balanceamento das classes, mosaico de imagens, variação intraclasse, normalização (divisão por 255) e codificação *one-hot* dos rótulos.
2. **CNN base**: três blocos convolucionais, camada densa e *Dropout*, treinada por 30 épocas (643.492 parâmetros). Apresentou *overfitting*.
3. **Otimização e avaliação final**: comparação entre *Data Augmentation* e *Batch Normalization* com *Dropout*, avaliação no conjunto de teste e análise dos erros mais comuns.

> Os notebooks das etapas 2 e 3 serão adicionados ao repositório.

## Resultados no conjunto de teste

| Modelo | Acurácia |
|---|---|
| CNN base | 38,56% |
| CNN + *Data Augmentation* | **43,55%** |
| CNN + *Batch Normalization* + *Dropout* | 35,85% |

O *Data Augmentation* foi a melhor abordagem (+5,0 pontos percentuais sobre o baseline). A combinação de *Batch Normalization* com *Dropout* piorou o resultado nesta configuração.

## Como rodar
1. Clone o repositório e instale as dependências:
   ```bash
   pip install tensorflow numpy matplotlib jupyter
   ```
2. Abra o notebook (`jupyter notebook enun2.ipynb`) ou envie-o ao Google Colab.
3. Execute as células em ordem. Na primeira execução, o Keras baixa o CIFAR-100 (cerca de 170 MB).

As figuras geradas são salvas na pasta `figuras/`.

## Limitações
- Cada modelo foi treinado uma única vez, sem repetição com sementes diferentes.
- O baseline foi retreinado na etapa de otimização.
- O treino foi limitado a 30 épocas. Mais épocas e *transfer learning* tendem a melhorar os resultados.

## Tecnologias
Python, TensorFlow/Keras, NumPy, Matplotlib e Jupyter.
