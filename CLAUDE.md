# CLAUDE.md

Этот файл содержит инструкции для Claude Code (claude.ai/code) при работе с данным репозиторием.

## Язык

Общайся со мной на русском языке.

## Запуск ноутбука

Открой и запусти `SentimentAnalysis.ipynb` в Jupyter. Ячейки выполняются строго сверху вниз — каждая последующая зависит от переменных предыдущих.

```bash
jupyter notebook SentimentAnalysis.ipynb
# или
jupyter lab SentimentAnalysis.ipynb
```

При первом запуске датасет автоматически скачивается через Kaggle Hub. Требуется API-ключ Kaggle (`~/.kaggle/kaggle.json`) или активная сессия `kagglehub`.

NLTK-пакеты загружаются inline при первом запуске:
- `punkt`, `punkt_tab`, `averaged_perceptron_tagger_eng`
- `maxent_ne_chunker_tab`, `words`, `vader_lexicon`

## Архитектура

Ноутбук — линейный EDA-пайплайн без модулей, классов и локальных импортов:

```
CSV с Kaggle (1 000 отзывов Amazon Fine Food Reviews)
  → Разведочный анализ (токенизация, POS-теггинг, NER через NLTK)
  → VADER (лексический подход, быстрый, bag-of-words)
  → RoBERTa (cardiffnlp/twitter-roberta-base-sentiment-latest, контекстно-зависимый)
  → HuggingFace pipeline (distilbert-base-uncased-finetuned-sst-2-english, упрощённый)
  → Объединённый DataFrame + визуализации
```

Ключевые выходные поля на каждый отзыв: `vader_neg/neu/pos/compound`, `roberta_neg/neu/pos`.

## Известные проблемы

- 6 отзывов вызывают `RuntimeError` при инференсе RoBERTa — они молча пропускаются через `try/except`.
- RoBERTa работает только на CPU, GPU-ускорение не настроено.
- Размер выборки жёстко задан: 1 000 строк.
