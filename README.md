# Классификация англоязычных текстов

Как предобработка и способ представления текста влияют на качество классификации? В проекте сравниваются частотные признаки, обученные векторы слов и эмбеддинги трансформеров на двух корпусах.

- **Emotion** - 20 000 коротких сообщений, 6 классов эмоций.
- **20 Newsgroups** - 3 906 документов из 4 технических категорий.

IMDb используется в примерах предобработки и векторизации.

## Ход исследования

1. **Предобработка и признаки.** Сравнил [токенизацию, стемминг и лемматизацию](01_text_normalization/), [бинарную векторизацию](02_count_vectorization/), [очистку и фильтрацию по частям речи](03_text_cleaning_pos_filtering/).
2. **Классические модели.** Обучил [дерево решений и случайный лес](04_tree_based_text_classification/), сравнил [Gradient Boosting и AdaBoost](05_boosting_text_classification/), проверил [подбор гиперпараметров и LSA](06_hyperparameter_tuning_lsa/), оценил [разброс по фолдам](07_cross_validation/).
3. **Эмбеддинги и темы.** Обучил [BiLSTM и Word2Vec](08_lstm_and_word2vec/), сравнил [Word2Vec, BERT CLS и BERT mean pooling](09_embedding_classifiers/), проверил [LDA, BERT и DistilBERT](10_lda_and_transformer_embeddings/).

Основная метрика - **macro-F1**. Настройки выбирались на validation или кросс-валидации внутри train. Итоговые оценки получены на официальных test-разбиениях.

## Результаты

| Конфигурация | Emotion | 20 Newsgroups |
| --- | ---: | ---: |
| BiLSTM | **0,8435** | 0,5972 |
| Gradient Boosting после подбора | 0,8377 | **0,7803** |
| Word2Vec mean + Logistic Regression | 0,5114 | 0,7586 |
| BERT mean pooling + LinearSVC | 0,5409 | 0,6676 |
| Первый токен DistilBERT + LinearSVC | 0,5462 | 0,6797 |
| LDA + Logistic Regression | - | 0,5236 |
| `bhadresh-savani/bert-base-uncased-emotion` + LinearSVC | 0,8841 | - |

Последняя строка использует готовый внешний чекпойнт `bhadresh-savani/bert-base-uncased-emotion`. LinearSVC обучен в проекте на его CLS-эмбеддингах.

## Основные достижения

- **Emotion.** Macro-F1 вырос с **0,5264** у Word2Vec mean + LinearSVC до **0,8841 (+68,0%)** у `bhadresh-savani/bert-base-uncased-emotion` + LinearSVC. Использовал CLS-эмбеддинги готового BERT, ранее дообученного на Emotion.
- **20 Newsgroups, 4 категории.** Macro-F1 вырос с **0,5025** у LDA + LinearSVC до **0,7803 (+55,3%)** у Gradient Boosting после подбора гиперпараметров.
- **BERT на Emotion.** При одинаковой связке CLS + LinearSVC переход с `bert-base-uncased` на `bhadresh-savani/bert-base-uncased-emotion` повысил macro-F1 с **0,4563** до **0,8841 (+93,8%)**.
- **Mean pooling.** Замена CLS на усреднение эмбеддингов токенов базового `bert-base-uncased` повысила macro-F1 на Emotion с **0,4563** до **0,5409 (+18,5%)** с LinearSVC, а на четырёх категориях 20 Newsgroups с **0,6453** до **0,6862 (+6,3%)** с Logistic Regression.
- **Подбор гиперпараметров.** Настройка Gradient Boosting повысила macro-F1 на Emotion с **0,7952** до **0,8377 (+5,3%)**, а на 20 Newsgroups с **0,7469** до **0,7803 (+4,5%)**.

## Запуск

Открой нужный ноутбук в Jupyter и выполни все ячейки. Команда установки зависимостей приведена в начале каждого ноутбука.
