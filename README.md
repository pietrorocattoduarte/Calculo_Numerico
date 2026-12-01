# Cálculo Numérico

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Unifesp](https://img.shields.io/badge/Unifesp-Ci%C3%AAncia%20da%20Computa%C3%A7%C3%A3o-1F6FEB)

Repositório de estudos e atividades da disciplina de **Cálculo Numérico** (Unifesp), com os métodos implementados do zero em **Python** e organizados em notebooks Jupyter. Cada notebook traz a teoria resumida, o código, exemplos numéricos e exercícios **com resolução completa** na seção *Soluções*, ao final.

## Sumário

- [Conteúdo](#conteúdo)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Tecnologias](#tecnologias)
- [Referências](#referências)
- [Autor](#autor)

## Conteúdo

### 1. Zeros de funções (equações não lineares)

| Notebook | Método | Convergência |
| --- | --- | --- |
| [Bissecao_TVI_Bolzano.ipynb](Bissecao_TVI_Bolzano.ipynb) | Bisseção e Teorema de Bolzano | Linear (sempre converge) |
| [Ponto_Fixo.ipynb](Ponto_Fixo.ipynb) | Ponto fixo e método babilônico | Linear (quadrática no babilônico) |
| [Newton_e_Secantes.ipynb](Newton_e_Secantes.ipynb) | Newton-Raphson e Secantes | Quadrática / ~1,618 |

### 2. Sistemas lineares

| Notebook | Método |
| --- | --- |
| [Sistemas lineares.ipynb](Sistemas%20lineares.ipynb) | Introdução à resolução de sistemas lineares |
| [Sistemas_Lineares_Gauss.ipynb](Sistemas_Lineares_Gauss.ipynb) | Eliminação de Gauss |
| [Atividade_gauss.pdf](Atividade_gauss.pdf) | Atividade sobre o método de Gauss |
| [Cholesky_e_SOR.ipynb](Cholesky_e_SOR.ipynb) | Fatoração de Cholesky (direto) e SOR (iterativo) |

### 3. Interpolação polinomial

| Notebook | Tema |
| --- | --- |
| [Polinômio de lagrange.ipynb](Polin%C3%B4mio%20de%20lagrange.ipynb) | Polinômio interpolador de Lagrange |
| [Erro interpolação.ipynb](Erro%20interpola%C3%A7%C3%A3o.ipynb) | Análise do erro de interpolação |

### 4. Integração numérica

| Notebook | Método |
| --- | --- |
| [Integracao_Numerica.ipynb](Integracao_Numerica.ipynb) | Regras do Trapézio e de Simpson 1/3 (compostas) |

### 5. Atividades e material de apoio

| Notebook | Descrição |
| --- | --- |
| [Atividade 1.ipynb](Atividade%201.ipynb) | Erros numéricos em aplicações simples |
| [Atividade 2.ipynb](Atividade%202.ipynb) | Escoamento de Couette |
| [Atividade 3.ipynb](Atividade%203.ipynb) | Métodos da bisseção, de Newton e da secante para encontrar raízes. |
| [python_comandos_basicos.ipynb](python_comandos_basicos.ipynb) | Guia de consulta rápida de comandos básicos de Python |

## Estrutura do repositório

```text
Calculo_Numerico/
├── README.md
├── requirements.txt
├── Bissecao_TVI_Bolzano.ipynb
├── Ponto_Fixo.ipynb
├── Newton_e_Secantes.ipynb
├── Sistemas lineares.ipynb
├── Sistemas_Lineares_Gauss.ipynb
├── Cholesky_e_SOR.ipynb
├── Polinômio de lagrange.ipynb
├── Erro interpolação.ipynb
├── Integracao_Numerica.ipynb
├── Atividade 1.ipynb
├── Atividade 2.ipynb
├── Atividade 3.ipynb
├── Atividade_gauss.pdf
└── python_comandos_basicos.ipynb
```

## Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/pietrorocattoduarte/Calculo_Numerico.git
   cd Calculo_Numerico
   ```
2. (Opcional) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Linux/macOS
   venv\Scripts\activate         # Windows
   ```
3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
4. Abra o Jupyter e escolha um notebook:
   ```bash
   jupyter notebook
   ```

Também é possível abrir qualquer notebook no [Google Colab](https://colab.research.google.com/) ou no VS Code, sem instalar nada.

## Tecnologias

- **Python 3**
- **NumPy**: operações com vetores e matrizes
- **Matplotlib**: gráficos de convergência e erro
- **SciPy**: usado apenas para comparações (por exemplo, `quad` e fatorações LU/Cholesky)
- **Jupyter Notebook**

## Referências

- BURDEN, R. L.; FAIRES, J. D. *Análise Numérica*. Cengage Learning.
- RUGGIERO, M. A. G.; LOPES, V. L. R. *Cálculo Numérico: Aspectos Teóricos e Computacionais*. Pearson.
- CHAPRA, S. C.; CANALE, R. P. *Métodos Numéricos para Engenharia*. McGraw-Hill.
- Notas e notebooks de aula da disciplina de Cálculo Numérico (Unifesp).

## Autor

**Pietro Rocatto**
Estudante de Ciência da Computação na Unifesp

- GitHub: [@pietrorocattoduarte](https://github.com/pietrorocattoduarte)
