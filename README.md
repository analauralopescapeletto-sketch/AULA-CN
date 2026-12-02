# Minha Literatura Matemática — Ana Laura Lopes Capeletto

**Cálculo Numérico · UNIFESP — Instituto de Ciência e Tecnologia**  
Profa. Raquel Lobosco · 2º semestre de 2026  
Aluna: Ana Laura Lopes Capeletto

Este repositório reúne o que produzi em Cálculo Numérico. Ele abre com a obra que escolhi como "literatura matemática" e segue com um relato, em primeira pessoa, do que estudei no curso.

## Sumário

1. A literatura selecionada: *Os Nove Capítulos da Arte Matemática*
2. Sobre o que vimos no curso
3. Mapa do repositório
4. Como executar
5. Noções obtidas com o curso
6. Referências

---

## 1. A literatura selecionada: *Os Nove Capítulos da Arte Matemática*

*Jiuzhang suanshu*, com comentários de Liu Hui (263 d.C.).

### 1.1 O que é

*Os Nove Capítulos da Arte Matemática* é um dos textos mais influentes da matemática chinesa. É uma coletânea de problemas práticos, como medir terrenos, repartir grãos e calcular impostos e obras, organizada em nove capítulos. Cada problema vem com o método para resolvê-lo. A obra foi composta por várias gerações de estudiosos, com origens que remontam a séculos antes da nossa era, e já existia, o mais tardar, no século I d.C. Em 263 d.C., Liu Hui editou o texto e escreveu o comentário mais antigo que chegou até nós, em que explica e justifica vários dos procedimentos.

### 1.2 O cálculo numérico envolvido

O capítulo 8 se chama *Fangcheng*, que Liu Hui explica como "retângulo de medidas". O capítulo apresenta um único procedimento, usado para resolver todos os problemas dele: sistemas de *n* equações lineares com *n* incógnitas. Quem escrevia os coeficientes em varetas sobre o tabuleiro de contagem montava cada equação como uma coluna do arranjo retangular, e eliminava as incógnitas por multiplicação cruzada, multiplicando a coluna inteira por um coeficiente da outra em vez de dividir. No fim vinha a substituição de volta. É a eliminação de Gauss, mais de um milênio e meio antes de Gauss.

Para ver isso funcionando, usei o problema dos grãos, que costuma aparecer como o primeiro do capítulo. Três feixes de safra boa, dois de safra média e um de safra ruim rendem 39 *dou*. Dois, três e um rendem 34. Um, dois e três rendem 26. Em linguagem moderna, com x, y e z como o rendimento de cada tipo:

```
3x + 2y + z = 39
2x + 3y + z = 34
x + 2y + 3z = 26
```

Eliminando por multiplicação cruzada, sem dividir:

```
L2' = 3·L2 − 2·L1 = (0, 5, 1 | 24)
L3' = 3·L3 − 1·L1 = (0, 4, 8 | 39)
L3'' = 5·L3' − 4·L2' = (0, 0, 36 | 99)
```

A última linha dá z = 99/36 = 11/4. Voltando: 5y + z = 24 leva a y = 17/4, e 3x + 2y + z = 39 leva a x = 37/4. Ou seja, 9¼, 4¼ e 2¾ *dou*. Conferi substituindo nas três equações originais.

Três pontos desse método me chamaram atenção. Primeiro, a eliminação gera coeficientes negativos, então o texto acrescenta uma regra para somar e subtrair números positivos e negativos. Segundo, toda a conta é feita com frações exatas, sem arredondar. Terceiro, o roteiro é o mesmo que programei: triangularizar e voltar substituindo.

A obra tem outros métodos que também aparecem no curso. O capítulo 4 traz a extração de raízes quadradas e cúbicas, e o capítulo 7 traz o método do excesso e déficit, uma dupla falsa posição que é parente da secante. Sobre o impacto do capítulo 8, o historiador Roger Hart sustenta que boa parte do que o Ocidente "descobriu" sobre eliminação e determinantes entre os séculos XVI e XVII já era conhecida na China.

### 1.3 Motivo de escolha

Escolhi esta obra porque nela reconheci algo que eu mesma programei. O *fangcheng* é a eliminação de Gauss, e as atividades de sistemas lineares estão no centro do meu repositório. Também me atraiu a ideia de que um método que hoje rodo com NumPy foi feito há quase dois mil anos com varetas, e que o problema por trás, transformar um sistema em outro triangular, é o mesmo. Por fim, o texto me deu um contraste útil: ele resolve em frações exatas, e o computador não.

### 1.4 O que da disciplina aparece nesta obra

| Tema do curso | Onde aparece em *Os Nove Capítulos* | Onde aparece no meu repositório |
|---|---|---|
| Erros e arredondamento | Contas em frações exatas no tabuleiro: o problema dos grãos termina em 9¼, 4¼ e 2¾, sem arredondar | `01-erros-e-aritmetica-computacional`: aqui o erro existe, porque o computador guarda um número finito de dígitos |
| Estabilidade | Com aritmética exata não há amplificação de erro de arredondamento | `02-estabilidade-e-overflow`: com precisão finita, um passo de tempo grande faz o erro explodir |
| Zeros de funções | Extração de raízes (cap. 4) e excesso e déficit (cap. 7), parente da secante | `03-zeros-de-funcoes` |
| Sistemas lineares | *Fangcheng* (cap. 8): eliminação por multiplicação cruzada e substituição de volta | `04-sistemas-lineares` |
| Interpolação | Sem correspondência direta com a obra | `05-interpolacao` |

---

## 2. Sobre o que vimos no curso

Entrei em Cálculo Numérico achando que seria "a parte de programar da matemática". Saí entendendo que é a disciplina que explica **por que e quando** um resultado calculado pelo computador pode ser confiado.

### 2.1 Erros e aritmética computacional

Começamos por uma pergunta que parece boba: o computador sabe somar? Ele soma com um número finito de dígitos. Na primeira atividade comparei **truncamento** e **arredondamento** em valores como π e 98,76543, calculando o erro absoluto, o erro relativo e o erro percentual para 0 a 4 casas decimais. O gráfico em escala logarítmica do erro contra o número de casas me mostrou o quanto cada casa extra "compra" de precisão. Foi a primeira vez que vi o erro como algo que se mede e se controla, e não como um defeito.

### 2.2 Estabilidade e overflow

Na segunda atividade simulei, por diferenças finitas explícitas, um escoamento de Couette simplificado. Descobri que o passo de tempo não é um detalhe: com r = νΔt/Δy² menor que 0,5 a solução fica estável, e acima disso os erros de arredondamento crescem exponencialmente até estourar (*overflow*). Com r = 0,8 e Δt = 0,002 s, o estouro veio no passo 121 em `float32` e no passo 917 em `float64`. Trocar o tipo apenas **adiou** o estouro, sem resolver. Isso me ensinou que precisão maior não corrige um método instável. Refinei a malha, e o passo máximo estável caiu de 0,001 s para 0,0003125 s. Por fim, conferi o perfil estacionário com a solução analítica, com erro máximo da ordem de 10⁻¹³ m/s.

### 2.3 Zeros de funções

Estudamos **bisseção**, **Newton** e **secante**. Apliquei os três a quatro funções, verifiquei a mudança de sinal nos intervalos (o teorema do valor intermediário em ação) e comparei a raiz encontrada, o valor final de |f(x)| e o número de iterações. Cheguei, por exemplo, a √2 ≈ 1,41421 e a outra raiz ≈ 0,567143. Aprendi o *trade-off* clássico: a bisseção é lenta mas garantida, e Newton é rápido mas depende de um bom chute inicial. Também gerei uma animação das iterações da bisseção.

### 2.4 Sistemas lineares

Esta parte me ligou diretamente à literatura escolhida. Implementei a **eliminação de Gauss sem pivoteamento**, com impressão de cada passo, e comparei com `numpy.linalg.solve`. Em um sistema 3×3 de solução (2, 3, −1) a diferença máxima ficou na casa de 10⁻¹⁶. Vi que o método funciona quando os pivôs não se anulam, como no sistema de equilíbrio térmico diagonalmente dominante, em que as três temperaturas deram 5, e que um pivô nulo ou muito pequeno o quebra. Por isso fiz também a versão com **pivoteamento parcial**, mostrando cada operação na matriz aumentada junto com a interpretação geométrica (retas no plano e planos no espaço) e gerando um GIF da resolução.

### 2.5 Interpolação

Estudei **interpolação polinomial**, a unicidade do polinômio interpolador e quando interpolar é pouco confiável. Por exemplo, os pontos (−2, 9), (−1, 4), (0, 1) e (1, 0) determinam o polinômio x² − 2x + 1. Testei o **fenômeno de Runge** com 5, 9 e 15 nós e comparei com **splines cúbicas** e **nós de Chebyshev**. Na tarefa investigativa reconstruí a temperatura de uma barra aquecida de 6 m a partir de sensores, comparando o polinômio de Lagrange global com a spline cúbica, com dados exatos e com ruído. Medi o erro de várias formas (com sinal, máximo, médio e RMSE) e avaliei entre os nós e não só neles, porque o interpolador passa exatamente pelos pontos.

### 2.6 Outros tópicos do curso

O material da disciplina inclui ainda bases numéricas, ponto fixo e método babilônico, fatoração LU, Cholesky, SOR e integração numérica. Esses tópicos estão nos notebooks da professora (link nas referências) e não têm atividade própria neste repositório.

---

## 3. Mapa do repositório

```
├── 01-erros-e-aritmetica-computacional/   Atividade 1: truncamento, arredondamento e erros
├── 02-estabilidade-e-overflow/            Atividade 2: Couette por diferenças finitas, estabilidade e overflow
├── 03-zeros-de-funcoes/                   Atividade 3: bisseção, Newton e secante
├── 04-sistemas-lineares/                  Eliminação de Gauss sem e com pivoteamento
├── 05-interpolacao/                       Interpolação polinomial e tarefa da barra aquecida
├── CRIANDO GITHUB                         Material de apoio da criação do repositório
└── requirements.txt
```

| Pasta | Arquivo principal | Tema | Autoria |
|---|---|---|---|
| `01-erros-e-aritmetica-computacional` | `atividade1_truncamento_arredondamento.ipynb` | Erros e precisão | Ana Laura e Ranielly Hisamori |
| `02-estabilidade-e-overflow` | `atividade2_estabilidade_overflow_couette.ipynb` | Estabilidade e overflow | Ana Laura e colega (nomes no notebook) |
| `03-zeros-de-funcoes` | `atividade3_bissecao_newton_secante.ipynb` | Bisseção, Newton e secante | Grupo de três (nomes no notebook) |
| `04-sistemas-lineares` | `exercicios_gauss_sem_pivoteamento.ipynb` e `gauss_pivoteamento_parcial_visualizacao.ipynb` | Eliminação de Gauss | Ana Laura; a versão com pivoteamento com Ranielly Hisamori |
| `05-interpolacao` | `atividade_interpolacao_polinomial.ipynb` e `tarefa_erros_interpolacao_resolvida.ipynb` | Interpolação, Runge, splines e erros | Ana Laura |

Cada pasta tem um `README.md` próprio, com o objetivo, o conteúdo e os principais resultados do trabalho.

---

## 4. Como executar

Todas as atividades são notebooks Jupyter (`.ipynb`), que abrem no Google Colab ou no Jupyter. Para rodar localmente:

```
git clone https://github.com/analauralopescapeletto-sketch/AULA-CN.git
cd AULA-CN
pip install -r requirements.txt
jupyter notebook
```

---

## 5. Noções obtidas com o curso

Cada parte do curso me deu uma ferramenta para avaliar se um resultado numérico é confiável:

- a análise de erro, para saber quantos algarismos são confiáveis;
- a análise de estabilidade, para saber se o método está amplificando o erro;
- a ordem de convergência, para escolher entre um método seguro e lento e um rápido e exigente;
- a comparação com uma referência, como `numpy.linalg.solve` ou a solução analítica, para validar a resposta;
- a diferença entre interpolar e ajustar, para lidar com dados que têm ruído.

*Os Nove Capítulos* junta tudo isso de um jeito curioso. Os calculistas chineses tinham o método, a eliminação, e a vantagem de contar com frações exatas. Nós temos a velocidade do computador e o preço dela: a precisão finita, que obriga a pensar em pivoteamento, estabilidade e erro. Para mim, o cálculo numérico é o que faz essa ponte.

---

## 6. Referências

### Literatura selecionada

*Jiuzhang suanshu* (*Os Nove Capítulos da Arte Matemática*), com comentários de Liu Hui, 263 d.C.

### Sobre a obra e o *fangcheng*

- HART, Roger. *The Chinese Roots of Linear Algebra*. Johns Hopkins University Press, 2011.
- The Nine Chapters on the Mathematical Art. Wikipedia. Acesso em 2 dez. 2026.
- Fangcheng (mathematics). Wikipedia. Acesso em 2 dez. 2026.

### Material do curso

LOBOSCO, R. J. Notebooks de aula de Cálculo Numérico (UNIFESP). <https://github.com/rjlobosco/unifesp>

### Declaração de uso de IA

Para a pesquisa de literaturas candidatas, a organização das pastas e dos nomes dos arquivos e a redação e formatação dos arquivos README, usei o Claude (Anthropic). Os notebooks foram produzidos por mim e por meus colegas ao longo da disciplina. O relato da seção 2 foi redigido com apoio da IA a partir dos meus notebooks.
