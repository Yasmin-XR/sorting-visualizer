# Sorting Visualizer

🇺🇸 English · [🇧🇷 Português](README.pt-BR.md)

An interactive sorting algorithm visualizer, built to study algorithm analysis and design. It is a single page of plain HTML, CSS and JavaScript, with no dependencies and no build step.

- `index.html` — English version
- `pt-br.html` — Portuguese version

Each page has a link to switch to the other language.

## Algorithms

| Algorithm | Method | Best | Average | Worst | Stable |
|---|---|---|---|---|---|
| Bubble Sort | exchange | O(n)* | O(n²) | O(n²) | yes |
| Selection Sort | selection | O(n²) | O(n²) | O(n²) | no |
| Insertion Sort | insertion | O(n) | O(n²) | O(n²) | yes |
| Shell Sort | diminishing increment insertion | O(n log n) | ≈ O(n^1.3) | O(n²) | no |
| Quick Sort | divide and conquer | O(n log n) | O(n log n) | O(n²) | no |
| Merge Sort | divide and conquer / merging | O(n log n) | O(n log n) | O(n log n) | yes |
| Heap Sort | tree selection | O(n log n) | O(n log n) | O(n log n) | no |
| Counting Sort | distribution | O(n + k) | O(n + k) | O(n + k) | yes |
| Radix Sort | distribution by digits | O(d·(n+b)) | O(d·(n+b)) | O(d·(n+b)) | yes |

\* Only in the optimized version, which stops when a whole pass makes no swaps.

## Modes

- **Step by step:** animated bars with colors for comparing, swapping, pivot and final position, plus a plain-language narration of every step. Play, pause, step forward or back, or drag the timeline. Extra views show the Merge halves, the Heap tree, the Counting counters and the Radix buckets. Use a preset array (random, nearly sorted, reversed, already sorted, with duplicates) or type your own.
- **Race:** all 9 algorithms sort the same array side by side, counting comparisons and moves.
- **Compare:** a complexity table and a slider that shows how fast O(log n), O(n), O(n log n) and O(n²) grow.

## How to use

Download `index.html` (or `pt-br.html`) and open it in your browser.
