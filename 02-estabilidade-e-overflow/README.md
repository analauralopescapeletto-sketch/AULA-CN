# 02 — Estabilidade e overflow

**Arquivo:** `atividade2_estabilidade_overflow_couette.ipynb` (Google Colab)  
**Autoria:** Ana Laura Lopes Capeletto, em dupla (os nomes estão no início do notebook)

## Objetivo

Estudar como o passo de tempo, o espaçamento da malha e o tipo numérico (`float32` e `float64`) afetam a estabilidade e o *overflow* em uma simulação simplificada do escoamento de Couette, resolvida por um esquema explícito de diferenças finitas (difusão).

## Parâmetros

H = 0,01 m, ν = 10⁻⁴ m²/s, 21 pontos na malha e velocidade da placa U = 1 m/s.

## Estrutura do notebook

1. Verificação da estabilidade, com o passo máximo e o parâmetro r = νΔt/Δy².
2. Função de simulação `simular(dt, tipo, passos, pontos)` e execução de quatro testes.
3. Interpretação física.
4. Capacidade de representação numérica.
5. Refinamento da malha.
6. Verificação do perfil de velocidade estacionário.

## Principais resultados

- Δt = 0,001 s dá r = 0,4 (estável). Δt = 0,002 s dá r = 0,8 (instável).
- Com Δt = 0,002 s, o *overflow* ocorre no passo 121 em `float32` (t ≈ 0,242 s) e no passo 917 em `float64` (t ≈ 1,834 s). Com Δt = 0,001 s, os dois tipos rodam 2000 passos sem estourar.
- Quando r > 0,5, o coeficiente (1 − 2r) fica negativo e pequenos erros de arredondamento crescem até o estouro. Trocar para `float64` só adia o problema.
- Com 41 pontos, o passo máximo estável cai para 0,0003125 s. Com Δt = 0,001 s (r = 1,6) há *overflow* no passo 426. Com Δt = 0,0001 s (r = 0,16) a simulação roda 5000 passos estável.
- O perfil estacionário (21 pontos, Δt = 0,001 s, 3000 passos) coincide com a solução analítica u(y) = U(1 − y/H), com erro máximo de cerca de 8×10⁻¹⁴ m/s.

[Voltar ao README principal](../README.md)
