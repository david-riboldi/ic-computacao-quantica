# ic-computacao-quantica

Este repositório compila os cadernos desenvolvidos durante a Iniciação Científica *"Transformada de Fourier Quântica e Estimação de Fase: Fundamentos, Simulação e Efeitos de Ruído"*, cujo objetivo é investigar a implementação e o desempenho da Transformada de Fourier Quântica (QFT) e da Estimação Quântica de Fase (QPE), com ênfase na relação com conceitos de processamento de sinais e na influência de modelos de ruído e técnicas de mitigação de erros.

## Organização do Projeto

- **`notebooks/`** — Cadernos Jupyter com os fundamentos teóricos e as implementações em NumPy e Qiskit.
- **`figuras/`** — Gráficos exportados para o relatório intermediário.
- **`relatorio/`** — Arquivos em LaTeX (`.tex`) e PDF do relatório.

### Conteúdo dos Cadernos

- **[`01_algebra_linear.ipynb`](notebooks/01_algebra_linear.ipynb)**: Fundamentos matemáticos da computação quântica: vetores e matrizes complexas, produto interno, norma, ortogonalidade, bases, autovalores e autovetores, matrizes Hermitianas e unitárias, e notação de Dirac.
- **[`02_qubit_numpy.ipynb`](notebooks/02_qubit_numpy.ipynb)**: Representação dos estados $\vert 0\rangle$ e $\vert 1\rangle$, superposição, amplitudes de probabilidade, normalização, fase global versus fase relativa e implementação matricial das portas $X$, $Y$, $Z$ e Hadamard ($H$) em NumPy.
- **[`03_medidas_qiskit.ipynb`](notebooks/03_medidas_qiskit.ipynb)**: Regra de Born, medições na base computacional, probabilidades de transição e colapso do estado; estrutura básica de circuitos no Qiskit e conceito de *shots*.
- **[`04_multiplos_qubits.ipynb`](notebooks/04_multiplos_qubits.ipynb)**: Produto tensorial, extensão de operadores para sistemas de múltiplos qubits e funcionamento de portas controladas, com ênfase na porta $\text{CNOT}$.
- **[`05_bell_entanglement.ipynb`](notebooks/05_bell_entanglement.ipynb)**: Distinção entre estados separáveis e emaranhados, construção dos quatro estados de Bell, medições em sistemas compostos e correlações em diferentes bases.
- **[`06_teleportation.ipynb`](notebooks/06_teleportation.ipynb)**: Protocolo de teleportação quântica, papel do emaranhamento, medições realizadas por Alice, comunicação clássica e operações de correção aplicadas por Bob.
- **[`07_bernstein_vazirani.ipynb`](notebooks/07_bernstein_vazirani.ipynb)**: Computação reversível, construção de oráculos de fase, mecanismo de *phase kickback* e implementação dos algoritmos de Deutsch e Bernstein–Vazirani.
- **[`08_grover.ipynb`](notebooks/08_grover.ipynb)**: Problema de busca não estruturada, oráculo de inversão de fase, operador de difusão, amplificação de amplitude e escolha do número ótimo de iterações.

*(Os cadernos referentes à Transformada de Fourier Quântica, Estimação Quântica de Fase e simulação com modelos de ruído serão adicionados nas próximas etapas do projeto).*

## Como Executar os Códigos

1. **Abra o ambiente Jupyter:**
   - **Via VS Code:** abra a pasta `ic-computacao-quantica` no editor (com as extensões *Python* e *Jupyter* instaladas), abra o caderno desejado em `notebooks/` e selecione o interpretador `.venv` no canto superior direito.
   - **Via navegador:** com o ambiente virtual ativado no terminal, execute:
     ```bash
     jupyter notebook notebooks/
     ```
2. **Execute as células em ordem:** utilize a opção **Restart & Run All** (ou *Clear All Outputs* seguido de *Run All*) para garantir que todas as variáveis e circuitos sejam inicializados sequencialmente do início ao fim.
3. **Reprodutibilidade:** todas as simulações estocásticas utilizam sementes controladas via `numpy.random.SeedSequence`, permitindo reproduzir exatamente os pontos experimentais e as tabelas apresentadas no relatório.
