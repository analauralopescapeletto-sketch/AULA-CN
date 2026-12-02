# 04 — Sistemas lineares

Esta pasta tem os dois notebooks de eliminação de Gauss. É a parte do curso que se liga diretamente à literatura escolhida: o procedimento *fangcheng* de *Os Nove Capítulos da Arte Matemática* é a eliminação de Gauss.

| Arquivo | Autoria | O que é |
|---|---|---|
| `exercicios_gauss_sem_pivoteamento.ipynb` | Ana Laura Lopes Capeletto | Eliminação de Gauss sem pivoteamento, comparada com `numpy.linalg.solve` |
| `gauss_pivoteamento_parcial_visualizacao.ipynb` | Ana Laura Lopes e Ranielly Hisamori | Eliminação de Gauss com pivoteamento parcial, passo a passo, com gráficos e GIF |

## `exercicios_gauss_sem_pivoteamento.ipynb`

- Função `gauss_sem_pivoteamento(A, b)`: monta a matriz aumentada, faz a eliminação imprimindo cada passo, levanta `ZeroDivisionError` se o pivô for quase zero e termina com a substituição regressiva.
- **Exercício 4:** sistema 3×3 do exercício 2, com solução (2, 3, −1). A diferença máxima para o `numpy.linalg.solve` ficou na casa de 10⁻¹⁶.
- **Exercício 5B:** sistema 3×3 de equilíbrio térmico. As três temperaturas dão 5, igual à solução manual e à do NumPy. A matriz é diagonalmente dominante, então não precisa de pivoteamento.
- Observação do notebook: sem pivoteamento, um pivô nulo ou muito pequeno quebra o método ou causa instabilidade numérica.

## `gauss_pivoteamento_parcial_visualizacao.ipynb`

- Resolve $Ax = b$ por eliminação de Gauss com pivoteamento parcial, com troca de linhas, escolha do pivô, zeragem abaixo do pivô e substituição regressiva.
- `desenhar_painel_passo`: desenha, a cada passo, um painel com a matriz aumentada, a operação atual com a solução parcial e a interpretação geométrica (retas no plano para 2×2 e planos no espaço para 3×3).
- `resolver_e_gerar_gif`: junta os painéis em um GIF animado (`resolucao_sistemas.gif`).
- Sistemas de teste: um 2×2 e um 3×3 com solução x₁ = 2, x₂ = 3, x₃ = −1.
- Bibliotecas: NumPy, Matplotlib, imageio e mpl_toolkits (gráficos 3D).

[Voltar ao README principal](../README.md)
