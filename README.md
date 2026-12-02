# Minha Literatura Matemática — Cálculo Numérico (UNIFESP)

**Autora:** Ana Laura Lopes Capeletto
**Disciplina:** Cálculo Numérico — UNIFESP/ICT, Profa. Raquel Lobosco
**Material da professora:** <https://github.com/rjlobosco/unifesp>

---

## Literatura escolhida: *Os Nove Capítulos da Arte Matemática* (Jiuzhang suanshu)

Para esta atividade final escolhi como literatura principal *Os Nove Capítulos da Arte Matemática*, um clássico da matemática chinesa. A obra foi composta ao longo de várias gerações de estudiosos e já existia, o mais tardar, no século I d.C. Em 263 d.C., Liu Hui editou o texto e escreveu comentários que o acompanham até hoje.

O que me levou até ela foi o **capítulo 8, o *fangcheng***. Ele descreve um procedimento para resolver sistemas de *n* equações com *n* incógnitas. Os coeficientes eram dispostos em um arranjo retangular sobre o tabuleiro de contagem, e as incógnitas eram eliminadas coluna a coluna, multiplicando a coluna inteira por um dos coeficientes. No fim vinha a substituição de volta. Em linguagem moderna, é o que hoje chamamos de **eliminação de Gauss**, usado séculos antes de Gauss.

Isso conversa com o que fiz no curso. Quando programei a eliminação com e sem pivoteamento (pasta `04-sistemas-lineares`), eu estava repetindo, com Python e NumPy, a mesma ideia que um calculista chinês executava com varetas. Vi que o problema central do cálculo numérico não mudou: transformar um sistema difícil em outro triangular, mais fácil de resolver. Só mudaram as ferramentas e a preocupação com o erro de arredondamento, que ao calcular com varetas ninguém precisava ter e que o computador nos obriga a ter.

---

## Meu relato sobre o curso

Entrei em Cálculo Numérico achando que seria "a parte de programar da matemática". Saí entendendo que é a disciplina que explica **por que e quando** um resultado calculado pelo computador pode ser confiado. Organizei este repositório na ordem em que o raciocínio do curso foi se construindo para mim.

### 1. Erros e aritmética computacional
Começamos por uma pergunta que parece boba: o computador sabe somar? A resposta é que ele soma com um número finito de dígitos. Na primeira atividade comparei **truncamento** e **arredondamento** em valores como π e 98,76543, calculando o erro absoluto, o erro relativo e o erro percentual para 0 a 4 casas decimais. O gráfico em escala logarítmica do erro contra o número de casas me mostrou o quanto cada casa extra "compra" de precisão. Foi a primeira vez que vi o erro como algo que se mede e se controla, e não como um defeito.

### 2. Estabilidade e overflow
Na segunda atividade simulei, por diferenças finitas explícitas, um escoamento de Couette simplificado. Descobri que o passo de tempo não é um detalhe: com r = νΔt/Δy² menor que 0,5 a solução fica estável, e acima disso os erros de arredondamento crescem exponencialmente até estourar (*overflow*). Trocar `float32` por `float64` apenas **adiou** o estouro, sem resolver. Isso me ensinou que precisão maior não corrige um método instável. Também refinei a malha para ver o passo máximo estável diminuir e conferi o perfil estacionário com a solução analítica.

### 3. Zeros de funções
Estudamos **bisseção**, **Newton** e **secante**. Apliquei os três a quatro funções, verifiquei a mudança de sinal nos intervalos (o teorema do valor intermediário em ação) e comparei a raiz encontrada, o valor final de |f(x)| e o número de iterações. Cheguei, por exemplo, a √2 ≈ 1,41421 e a outra raiz ≈ 0,567143. Aprendi o *trade-off* clássico: a bisseção é lenta mas garantida, e Newton é rápido mas depende de um bom chute inicial. Também gerei uma animação das iterações da bisseção.

### 4. Sistemas lineares
Esta parte me ligou diretamente à literatura escolhida. Implementei a **eliminação de Gauss sem pivoteamento**, com impressão de cada passo, e comparei com `numpy.linalg.solve`. A diferença máxima ficou na casa de 10⁻¹⁶. Vi que ela funciona quando os pivôs não se anulam, como no sistema térmico diagonalmente dominante, e que um pivô nulo ou muito pequeno a quebra. Por isso fiz também a versão com **pivoteamento parcial**, mostrando cada operação na matriz aumentada junto com a interpretação geométrica (retas no plano e planos no espaço) e gerando um GIF da resolução.

### 5. Interpolação
Por fim estudei **interpolação polinomial** (Lagrange), a unicidade do polinômio interpolador e quando interpolar é pouco confiável. Testei o **fenômeno de Runge** com 5, 9 e 15 nós e comparei com **splines cúbicas** e **nós de Chebyshev**. Na tarefa investigativa reconstruí a temperatura de uma barra aquecida a partir de sensores, medindo o erro (máximo, médio e RMSE) entre os nós e não só neles, com dados exatos e com ruído. A conclusão que levo é que o interpolador passa exatamente pelos pontos, e por isso o erro precisa ser avaliado **entre** eles.

### Visão geral
Se eu tivesse que resumir o curso em uma frase: todo método numérico é um acordo entre **custo**, **precisão** e **estabilidade**, e a minha tarefa como engenheira é saber qual dessas três coisas estou pagando.

---

## Estrutura do repositório

| Pasta | Arquivo | O que é |
|---|---|---|
| `01-erros-e-aritmetica-computacional/` | `atividade1_truncamento_arredondamento.ipynb` | Truncamento × arredondamento e cálculo de erro absoluto, relativo e percentual |
| `02-estabilidade-e-overflow/` | `atividade2_estabilidade_overflow_couette.ipynb` | Escoamento de Couette por diferenças finitas, estabilidade e *overflow* em `float32` e `float64` |
| `03-zeros-de-funcoes/` | `atividade3_bissecao_newton_secante.ipynb` | Raízes de quatro funções com bisseção, Newton e secante |
| `04-sistemas-lineares/` | `exercicios_gauss_sem_pivoteamento.ipynb` | Eliminação de Gauss sem pivoteamento, comparada com NumPy |
| `04-sistemas-lineares/` | `gauss_pivoteamento_parcial_visualizacao.ipynb` | Eliminação de Gauss com pivoteamento parcial, passo a passo, com gráficos e GIF |
| `05-interpolacao/` | `atividade_interpolacao_polinomial.ipynb` | Interpolação polinomial, fenômeno de Runge, splines e nós de Chebyshev |
| `05-interpolacao/` | `tarefa_erros_interpolacao_resolvida.ipynb` | Tarefa investigativa: erros de Lagrange e spline na temperatura de uma barra |

Os notebooks foram feitos no Google Colab, em Python (NumPy, Matplotlib, SciPy). Algumas atividades foram feitas em dupla ou em grupo, com os nomes dos integrantes no início de cada notebook.

---

## Referências

- *Os Nove Capítulos da Arte Matemática* (Jiuzhang suanshu), com comentários de Liu Hui, 263 d.C. Sobre o *fangcheng*: Hart, Roger. *The Chinese Roots of Linear Algebra*. Johns Hopkins University Press, 2011.
- Material da disciplina: <https://github.com/rjlobosco/unifesp>
