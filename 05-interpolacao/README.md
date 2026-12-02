# 05 — Interpolação

| Arquivo | Autoria | O que é |
|---|---|---|
| `atividade_interpolacao_polinomial.ipynb` | Ana Laura Lopes Capeletto | Interpolação polinomial, fenômeno de Runge, splines e nós de Chebyshev |
| `tarefa_erros_interpolacao_resolvida.ipynb` | Ana Laura Lopes Capeletto (integrantes no início do notebook) | Tarefa investigativa sobre erros de interpolação na temperatura de uma barra aquecida |

## `atividade_interpolacao_polinomial.ipynb`

O notebook tem as seções 1 a 11, uma célula extra e um checklist. Os temas são:

- quando uma estimativa entre pontos é confiável e o efeito de acrescentar um ponto;
- a unicidade do polinômio interpolador: os pontos (−2, 9), (−1, 4), (0, 1) e (1, 0) determinam o polinômio x² − 2x + 1;
- estimativas dentro do intervalo e o efeito de alterar um dado;
- o **fenômeno de Runge**, testado com 5, 9 e 15 nós;
- alternativas: **splines cúbicas**, **nós de Chebyshev** e regressão;
- comparação com GeoGebra e WolframAlpha e uma síntese final.

Código principal: `np.polynomial.Polynomial.fit` para o polinômio interpolador, `CubicSpline` (SciPy) para as splines e nós de Chebyshev calculados com `np.cos`.

## `tarefa_erros_interpolacao_resolvida.ipynb`

**Tarefa investigativa: erros em métodos de interpolação.**

- **Problema:** reconstruir a temperatura de uma barra aquecida de comprimento L = 6 m a partir de leituras de sensores em posições discretas, estimando a temperatura onde não há sensor.
- **Referência:** um perfil estacionário analítico, com uma parte linear que satisfaz as temperaturas de contorno (18 °C e 20,4 °C) e uma parte senoidal que representa o aquecimento interno. Assim o erro pode ser medido contra uma resposta conhecida.
- **Métodos comparados:** polinômio de Lagrange global e spline cúbica, primeiro com dados exatos e depois com medições com ruído.
- **Métricas de erro:** erro com sinal e(x) = p(x) − T(x), erro absoluto máximo, erro absoluto médio (MAE) e raiz do erro quadrático médio (RMSE). Como o interpolador passa exatamente pelos pontos, o erro é avaliado também entre os nós.
- **Pergunta central:** como o resultado depende do número e da posição dos sensores e do ruído de medição.

[Voltar ao README principal](../README.md)
