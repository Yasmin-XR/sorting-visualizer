# Sorting Visualizer — Ordenação Visual

Visualizador interativo de algoritmos de ordenação, feito para estudar Análise e Projeto de Algoritmos. É uma página única em HTML, CSS e JavaScript puro, sem dependências nem build.

## Algoritmos

| Algoritmo | Método | Melhor | Médio | Pior | Estável |
|---|---|---|---|---|---|
| Bubble Sort | troca | O(n)* | O(n²) | O(n²) | sim |
| Selection Sort | seleção | O(n²) | O(n²) | O(n²) | não |
| Insertion Sort | inserção | O(n) | O(n²) | O(n²) | sim |
| Shell Sort | inserção por incrementos | O(n log n) | ≈ O(n^1,3) | O(n²) | não |
| Quick Sort | divisão e conquista | O(n log n) | O(n log n) | O(n²) | não |
| Merge Sort | divisão e conquista / intercalação | O(n log n) | O(n log n) | O(n log n) | sim |
| Heap Sort | seleção em árvore | O(n log n) | O(n log n) | O(n log n) | não |
| Counting Sort | distribuição | O(n + k) | O(n + k) | O(n + k) | sim |
| Radix Sort | distribuição por dígitos | O(d·(n+b)) | O(d·(n+b)) | O(d·(n+b)) | sim |

\* Só na versão otimizada, que para quando uma passagem inteira não faz nenhuma troca.

## Modos

- **Passo a passo:** barras animadas com cores para comparação, troca, pivô e posição final, e uma narração em português de cada passo. Dá para reproduzir, pausar, avançar ou voltar um passo e arrastar a linha do tempo. Também mostra visualizações extras: as metades do Merge, a árvore do Heap, os contadores do Counting e os baldes do Radix. Aceita vetores prontos (aleatório, quase ordenado, inverso, já ordenado, com repetidos) ou digitados por você.
- **Corrida:** os 9 algoritmos ordenam o mesmo vetor lado a lado, contando comparações e movimentos.
- **Comparar:** tabela de complexidades e um controle deslizante que mostra quanto O(log n), O(n), O(n log n) e O(n²) crescem.

## Como usar

Baixe o `index.html` e abra no navegador.
