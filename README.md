# Анализ тональности отзывов Amazon

Сравнительный анализ тональности отзывов Amazon Fine Food Reviews с использованием трёх подходов NLP.

## Описание

Проект сравнивает три метода анализа тональности текста на датасете Amazon Fine Food Reviews (1 000 отзывов):

| Метод | Тип | Модель |
|-------|-----|--------|
| **VADER** | Лексический (bag-of-words) | NLTK встроенный лексикон |
| **RoBERTa** | Трансформер (контекстный) | `cardiffnlp/twitter-roberta-base-sentiment-latest` |
| **HuggingFace Pipeline** | Трансформер (упрощённый) | `distilbert-base-uncased-finetuned-sst-2-english` |

## Установка зависимостей

```bash
pip install -r requirements.txt
```

При первом запуске ноутбука NLTK-пакеты загрузятся автоматически.

## Данные

Датасет [Amazon Fine Food Reviews](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews) загружается автоматически через Kaggle Hub.

Требуется API-ключ Kaggle: создай файл `~/.kaggle/kaggle.json`:
```json
{"username": "твой_логин", "key": "твой_api_ключ"}
```

## Запуск

```bash
jupyter notebook SentimentAnalysis.ipynb
```

Запускать ячейки строго сверху вниз.

## Структура результатов

После выполнения ноутбука для каждого отзыва вычисляются:
- `vader_neg`, `vader_neu`, `vader_pos`, `vader_compound`
- `roberta_neg`, `roberta_neu`, `roberta_pos`

Визуализации показывают сравнение методов и примеры расхождений между оценкой звёзд и предсказанной тональностью.
