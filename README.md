<div align="center">
  <img src="imagens/logouececentcolor.png" alt="Logo da Universidade Estadual do Ceará" width="150" />
  <h1>TrabalhoFinalPI</h1>
  <h3>Segmentação de Estradas em Imagens Aéreas utilizando Processamento Digital de Imagens e Aprendizado de Máquina</h3>
  <p>Universidade Estadual do Ceará (UECE) · Ciência da Computação<br>Disciplina: Processamento de Imagens · Prof. Matheus Araújo<br>2026</p>
</div>



## Sobre o projeto

Este projeto é desenvolvido como trabalho final da disciplina de Processamento de Imagens, no tema de **Sensoriamento Remoto (Mapeamentos Aéreos)**. A proposta consiste em identificar automaticamente pixels pertencentes a estradas em imagens aéreas, combinando técnicas clássicas de processamento digital de imagens com um classificador Random Forest.

O estudo investiga a contribuição de características de cor, suavização, detecção de bordas e pós-processamento morfológico para a qualidade da segmentação. As máscaras previstas são comparadas com as máscaras de referência do dataset.

## Objetivos

- Implementar manualmente técnicas de processamento de imagens com NumPy.
- Extrair características espaciais e realizar análise descritiva das imagens.
- Treinar um classificador supervisionado para distinguir estrada de fundo.
- Comparar configurações de processamento e hiperparâmetros do modelo.
- Avaliar quantitativamente e visualmente as segmentações produzidas.

## Dataset

O **Massachusetts Roads Dataset**, apresentado por Volodymyr Mnih, contém imagens aéreas de regiões urbanas, suburbanas e rurais do estado de Massachusetts, nos Estados Unidos, acompanhadas de máscaras de estradas.

| Característica | Descrição |
| --- | --- |
| Total | 1.171 pares de imagens e máscaras |
| Treinamento | 1.108 |
| Validação | 14 |
| Teste | 49 |
| Resolução original | 1500 × 1500 pixels |
| Resolução espacial original | 1 m/pixel |
| Área por imagem | 2,25 km² |
| Cobertura total | Mais de 2.600 km² |
| Máscaras | Linhas centrais de estradas do OpenStreetMap, rasterizadas com espessura nominal de 7 pixels |
| Classes | Estrada e não estrada |

- [Dataset original](https://www.cs.toronto.edu/~vmnih/data/)
- [Versão Kaggle configurada no notebook](https://www.kaggle.com/datasets/balraj98/massachusetts-roads-dataset).

## Metodologia

```mermaid
flowchart TD
    A[Imagens aéreas e máscaras] --> B[Redimensionamento e normalização]
    B --> C[Escala de cinza e filtro da média]
    C --> D[Histograma e entropia]
    C --> E[Operador Sobel e características por pixel]
    E --> F[Random Forest]
    F --> G[Máscara prevista]
    G --> H[Fechamento morfológico]
    G --> I[Avaliação comparativa]
    H --> I
    A --> I
```

### 1. Pré-processamento

As imagens RGB são redimensionadas para 512 × 512 pixels com interpolação bilinear e normalizadas para o intervalo [0, 1]. As máscaras são binarizadas antes do redimensionamento por vizinho mais próximo, preservando as classes. Ambas as interpolações são implementadas manualmente com NumPy, com mapeamento pelos centros dos pixels. A interpolação bilinear pontual não inclui filtragem antialiasing. A resolução de trabalho pode ser alterada pela variável `TAMANHO`.

A redução da resolução diminui o custo computacional, mas pode eliminar detalhes de estradas estreitas. A resolução espacial efetiva passa a aproximadamente 2,93 m/pixel, mantendo a área de cobertura da imagem.

### 2. Transformações e análise descritiva

| Técnica | Implementação e finalidade |
| --- | --- |
| Escala de cinza | Luminância ponderada: 0,299R + 0,587G + 0,114B |
| Convolução | Implementação vetorizada com NumPy e padding reflexivo |
| Filtro da média | Kernel 3 × 3 para suavização |
| Histograma | Contagem manual de intensidades em 256 níveis |
| Entropia | Entropia de Shannon das intensidades, antes e depois da suavização |
| Sobel | Gradientes horizontal e vertical e magnitude das bordas |
| Morfologia | Erosão, dilatação, abertura e fechamento com elemento quadrado 3 × 3 e padding por replicação |

Os testes sintéticos dos algoritmos foram aprovados na execução registrada. Pillow é utilizado exclusivamente para leitura e escrita de imagens. Redimensionamento, conversão para cinza, convolução, filtragem, histograma, entropia, Sobel, morfologia e métricas são implementados manualmente com NumPy. Scikit-learn é utilizado para o Random Forest; não são utilizadas funções prontas de processamento do OpenCV.

### 3. Aprendizado de máquina

O Random Forest realiza classificação binária supervisionada por pixel. O vetor completo contém seis características: R, G, B, intensidade em cinza, intensidade suavizada e magnitude do gradiente Sobel.

No treinamento, são amostrados até 100 pixels de cada classe por imagem de treino, sem reposição. Essa estratégia reduz o custo e busca equilibrar as classes. A validação seleciona configurações por IoU agregado; o conjunto de teste não é usado para selecionar hiperparâmetros. A semente aleatória é 42. A execução completa produziu 221.600 amostras de treinamento (110.800 por classe), cada uma com seis características.

### 4. Experimentos

| Configuração | Características | Árvores | Profundidade máxima |
| --- | --- | ---: | ---: |
| E1_RGB | RGB | 30 | 10 |
| E2_media | RGB + cinza + média | 30 | 10 |
| E3_base | E2 + Sobel | 30 | 10 |
| E3_arvores | E2 + Sobel | 50 | 10 |
| E3_profundidade | E2 + Sobel | 30 | 16 |
| E4_fechamento | Melhor E3 + fechamento morfológico | Conforme validação | Conforme validação |

Todos os modelos usam `min_samples_leaf=5`. O fechamento morfológico é aplicado à máscara prevista para tentar conectar pequenas interrupções. A abertura também é implementada, mas não integra os experimentos finais.

Na execução completa, as 1.171 imagens receberam pré-processamento e análise descritiva. Os quatro finalistas e o E3 base foram avaliados nas 49 imagens de teste. O modelo selecionado na validação (E3_profundidade) também produziu previsões para todas as imagens de treinamento e validação, com máscaras gravadas para os três conjuntos.

## Métricas de avaliação

| Métrica | Definição |
| --- | --- |
| Acurácia | (TP + TN) / (TP + TN + FP + FN) |
| Precisão | TP / (TP + FP) |
| Recall | TP / (TP + FN) |
| Dice / F1 | 2TP / (2TP + FP + FN) |
| IoU | TP / (TP + FP + FN) |

TP, TN, FP e FN representam verdadeiros positivos, verdadeiros negativos, falsos positivos e falsos negativos, respectivamente, considerando estrada como classe positiva. As métricas agregadas são calculadas a partir da soma dessas contagens. Denominadores nulos produzem NaN.

IoU e Dice são especialmente relevantes devido à predominância de pixels de fundo. O tempo registrado também auxilia na análise de custo, mas a inferência compartilha cache entre configurações e não constitui um benchmark isolado.

## Tecnologias

- Python 3
- NumPy, Pandas e Matplotlib
- Pillow
- Scikit-learn e Joblib
- KaggleHub
- Jupyter Notebook / Google Colab

## Estrutura do repositório

```text
TrabalhoFinalPI/
├── imagens/
│   └── logouececentcolor.png  # Logo oficial da UECE
├── README.md                 # Documentação do projeto
├── Trabalho_FinalPI.ipynb      # Notebook completo
├── artigo.pdf                # Adicionar artigo final no formato SBC
└── apresentacao.pdf          # Adicionar slides finais
```

A estrutura acima representa a organização prevista para a entrega; mantenha o nome do notebook e o caminho da logo consistentes com os arquivos publicados. O artigo e a apresentação devem ser adicionados após sua finalização. O dataset não precisa ser versionado no GitHub.

## Como executar

1. Clone ou baixe o repositório e abra `Trabalho_FinalPI.ipynb` no [Google Colab](https://colab.research.google.com/).
2. Caso faltem dependências, execute `%pip install numpy pandas matplotlib pillow scikit-learn joblib kagglehub` em uma célula.
3. Na seção de configuração, mantenha os parâmetros abaixo para o experimento completo.

```python
SEED = 42
RAPIDO = False
TAMANHO = 512
AMOSTRAS_POR_CLASSE = 100
```

4. Autorize a montagem do seu Google Drive. O notebook prioriza a pasta extraída definida em `DATA` (`/content/drive/MyDrive/datasets/massachusetts_roads`). Se ela não existir, utiliza KaggleHub (`USAR_ZIP = False`) ou o ZIP do seu Drive (`USAR_ZIP = True`, ajustando `ZIP_PATH`). Para reproduzir em outra conta, ajuste os caminhos conforme necessário; não é preciso acessar o Drive dos autores. Se a pasta existir, mas estiver incompleta, corrija-a ou altere `DATA` antes de executar.
5. Execute as células em ordem. O notebook verifica o pareamento e as contagens de imagens e máscaras. Se a estrutura da versão baixada for diferente, ajuste o pareamento antes de prosseguir.
6. Ao finalizar, descomente as duas linhas de download da última célula de código ou execute:

```python
from google.colab import files
files.download(zip_path)
```

> `RAPIDO = True` limita cada divisão a até cinco imagens e serve apenas para diagnóstico. Utilize `False` para a execução final exigida pela disciplina. A duração depende dos recursos disponíveis no Colab.

## Resultados gerados

Na execução completa, o notebook grava os resultados em `/content/drive/MyDrive/TrabalhoFinalPI/resultados/` e gera `/content/drive/MyDrive/TrabalhoFinalPI/resultados_Resultados.zip`. No modo rápido, usa a pasta `resultados_rapido`.

```text
resultados/
├── figuras/
│   ├── preprocessamento.png
│   ├── histograma.png
│   ├── comparacao_*.png
│   └── metricas.png
├── mascaras/                 # Previsões do modelo selecionado por divisão
├── modelos/                  # Configurações finalistas serializadas (.joblib)
├── descritores.csv
├── validacao.csv
├── metricas_por_imagem.csv
├── metricas_agregadas.csv
└── configuracao.json
```

São produzidas comparações visuais das cinco primeiras imagens de teste em ordem de nome, evitando selecionar apenas exemplos com bom desempenho.

### Resultados experimentais

Os resultados abaixo foram extraídos das saídas da execução completa do notebook com NumPy. A seleção foi feita por IoU agregado na validação, antes da avaliação no teste.

#### Validação (14 imagens)

| Experimento | Árvores | Profundidade | IoU |
| --- | ---: | ---: | ---: |
| E1_RGB | 30 | 10 | 17,89% |
| E2_media | 30 | 10 | 18,43% |
| E3_base | 30 | 10 | 18,05% |
| E3_arvores | 50 | 10 | 18,04% |
| **E3_profundidade** | **30** | **16** | **18,72%** |
| E4_fechamento | 30 | 16 | 15,38% |

#### Teste (49 imagens)

| Experimento | IoU | Dice | Precisão | Recall | Acurácia |
| --- | ---: | ---: | ---: | ---: | ---: |
| E1 — RGB | 16,03% | 27,63% | 16,63% | 81,56% | 79,93% |
| E2 — Média | 16,68% | 28,59% | 17,35% | 81,23% | 80,94% |
| E3 — Sobel base | 16,21% | 27,90% | 16,81% | 81,98% | 80,09% |
| **E3 — Profundidade 16** | **17,40%** | **29,64%** | **18,04%** | 83,04% | **81,48%** |
| E4 — Fechamento | 14,24% | 24,93% | 14,49% | **89,28%** | 74,73% |

#### Discussão

O E3_profundidade foi selecionado na validação e apresentou o maior IoU no teste. O E2 superou o E1 em IoU, enquanto a adição do Sobel com hiperparâmetros fixos (E3 base) reduziu o IoU em relação ao E2. Portanto, não é possível atribuir todo o ganho do E3 ajustado ao Sobel: a profundidade do classificador também foi alterada. O fechamento aumentou o recall, mas reduziu a precisão e o IoU, indicando aumento de falsos positivos. A acurácia isolada não representa adequadamente a qualidade da segmentação devido ao desbalanceamento das classes.

As figuras reais podem ser consultadas nas saídas do notebook e na pasta `figuras/` do ZIP exportado, incluindo o pré-processamento, o histograma, cinco comparações de máscaras e o gráfico de métricas.

## Limitações

- A resolução reduzida pode prejudicar estradas estreitas e detalhes das bordas.
- Sombras, vegetação, telhados e outras superfícies podem dificultar a classificação.
- As máscaras representam linhas centrais rasterizadas, não necessariamente a largura real das estradas.
- O Random Forest classifica pixels a partir de características locais, sem modelar explicitamente toda a conectividade da malha viária.
- A precisão e o IoU permanecem baixos; a amostragem balanceada pode contribuir para a ocorrência de falsos positivos.
- A interpolação bilinear pontual não aplica antialiasing.
- O tempo do E4 no teste reutiliza previsões em cache e não representa o custo integral da inferência.

## Entregáveis acadêmicos

- Código-fonte completo, README e link do dataset.
- Artigo em PDF no [formato SBC](https://www.overleaf.com/latex/templates/sbc-conferences-template-updated-sbc-template-dot-sty-v2017/pyhttxftxjqn), com introdução, metodologia, resultados, discussão e conclusão.
- Slides da apresentação em PDF ou PowerPoint.

## Equipe

| Integrante | Matrícula |
| --- | --- |
| Sérgio Nunes Sampaio Junior | 1568078 |

<!-- Adicione os demais integrantes, se necessário. -->

## Referências

MNIH, Volodymyr. *Machine Learning for Aerial Image Labeling*. Tese de doutorado, University of Toronto, 2013. Disponível em: <https://www.cs.toronto.edu/~vmnih/docs/Mnih_Volodymyr_PhD_Thesis.pdf>.

MNIH, Volodymyr. *Massachusetts Roads Dataset*. Disponível em: <https://www.cs.toronto.edu/~vmnih/data/>.

BREIMAN, Leo. Random Forests. *Machine Learning*, v. 45, p. 5–32, 2001.

OpenStreetMap contributors. <https://www.openstreetmap.org/copyright>.

---

<div align="center">Trabalho acadêmico — Universidade Estadual do Ceará (UECE)</div>
