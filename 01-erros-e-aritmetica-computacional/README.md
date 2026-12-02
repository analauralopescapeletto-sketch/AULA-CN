# 01 — Erros e aritmética computacional

**Arquivo:** `atividade1_truncamento_arredondamento.ipynb` (Google Colab)  
**Autoria:** Ana Laura Lopes Capeletto e Ranielly Hisamori

## Objetivo

Comparar **truncamento** e **arredondamento** como formas de aproximar um número e medir o erro cometido em cada uma.

## Conteúdo

- Função `truncar(x, n)`, que corta `x` em `n` casas decimais sem arredondar.
- Função `calcular_erros(x_ref, x_aprox)`, que devolve o erro absoluto, o erro relativo e o erro percentual.
- Três valores de teste: π (≈ 3,14159), 98,76543 e 0,00498765, aproximados com 0 a 4 casas decimais, por truncamento e por arredondamento (`round`).
- Tabela comparativa com os resultados (pandas).
- Gráfico em escala logarítmica do erro absoluto contra o número de casas decimais, para cada valor e cada método.

Além da parte de truncamento e arredondamento, o notebook traz as demais partes da atividade (B a E e a questão 8), que ficam no próprio arquivo.

[Voltar ao README principal](../README.md)
