# Тональность отзывов на казахском (KazSAnDRA)

Финальный проект NLP-course, Autumn 2026.

## Запуск
Открыть `kazsandra_project.ipynb` в Google Colab (GPU T4) и выполнить все ячейки.
Данные скачиваются из https://github.com/IS2AI/KazSAnDRA (CC BY 4.0).

## Результаты (test, macro F1)
| Модель | F1 |
|---|---|
| TF-IDF + LogReg | 0.7725 |
| XLM-RoBERTa | 0.8034 |
| KazRoBERTa | 0.8041 |
| RemBERT | 0.8060 |
| Ансамбль 2 | 0.8114 |
| Ансамбль 3 | 0.8133 |
| Ансамбль 4 | **0.8173** |

Лучший опубликованный результат: около 0.814 (RemBERT, KazSAnDRA).
