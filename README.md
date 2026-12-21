# Портфолио проектов — Data Science / ML Engineering

## [Музыкальные рекомендации — классические методы, нейросети и LLM](https://github.com/KsyLight/music-rec-research)

Курсовой проект по рекомендациям ранее не прослушанных треков на Last.fm 1K. Сравнил EASE, TF-IDF, SASRec, CatBoost Hybrid, LLM-признаки, прямое переранжирование и агентов ReAct и LangGraph Critic. Собрал веб-демо на FastAPI и стенд мониторинга с MLflow, Prometheus и Grafana.

- На полном тесте из **690 пользователей** лучший NDCG@10 показал **Metadata TF-IDF — 0,0875**.
- В прогоне на **150 профилях** EASE + MMR дал **NDCG@10 0,0941** и **ArtistDiv@10 0,9147**, выше обоих LLM-агентов по этим метрикам.
- При истории из пяти треков LLM Direct показал лучший HitRate@10 среди сравниваемых методов на 150 профилях (**0,2733**), а SASRec был выше по NDCG@10.

[Результаты](https://github.com/KsyLight/music-rec-research#основные-результаты-экспериментов) · [Ноутбук расширенного эксперимента](https://github.com/KsyLight/music-rec-research/blob/main/notebooks/03b_llm_150_extended.ipynb) · [Презентация](https://github.com/KsyLight/music-rec-research/blob/main/Music-Recommendations.pdf)

## ML-проекты и исследования

- [Avito Bootcamp — ранжирование объявлений](https://github.com/KsyLight/avito-bootcamp) — ансамбль CatBoost, LightGBM и XGBoost для ранжирования поисковой выдачи. Лучший результат на Stepik — **NDCG@10 = 0,32462** у трансдуктивной версии.
- [Avito — определение автоматизированного трафика](https://github.com/KsyLight/avito) — поведенческие признаки из событий и ансамбль LightGBM. Средний **precision 0,7664 при recall ≥ 70%** на трёх временных разбиениях.
- [Контур — предиктивный мониторинг](https://github.com/KsyLight/msc-hack) — прототип раннего предупреждения о неисправностях инженерного оборудования. Модели LightGBM и CatBoost, API на FastAPI и интерфейс на React.
- **Uplift-моделирование при слабом перекрытии** (закрытый) — сравнение моделей и экспериментальных дизайнов для выбора аудитории кампании при смещении исторических назначений.
- **AutoResearch на Alfa Future Hack** (закрытый) — агент разбирает постановку ML-задачи, выбирает схему валидации и проводит эксперименты с моделями.

## Основные проекты

---

## 1. RAG-сервис для поиска по корпоративному реестру

**Закрытый проект.** Прототип поиска по данным из Excel с гибридным извлечением, переранжированием и ответами на основе найденных записей.

---

## 2. [CV Analyzer — анализ ИИ-компетенций по резюме и GitHub](https://github.com/KsyLight/cv-analyzer-gazprom-neft)

**Направление:** NLP, ML-сервис, HRTech

Сервис для анализа резюме и GitHub-профиля кандидата по матрице ИИ-компетенций. Решение оценивает соответствие кандидата выбранной роли, выделяет сильные и слабые стороны профиля и формирует рекомендации.

В проекте были реализованы интерфейс кандидата и HR-интерфейс для просмотра заявок.

**Моя роль:**

- дообучение модели для анализа компетенций;
- участие в разработке Streamlit-приложения;
- докеризация сервиса;
- настройка сервера;
- участие в проработке логики продукта.

**Стек:** Python, Streamlit, Transformers, XLM-RoBERTa, PostgreSQL, Docker, GitHub API

**Результат:** 1-е место в кейс-чемпионате «ProЦифру».

---

## 3. [Классификация и кластеризация телефонного мошенничества](https://github.com/KsyLight/mts-data-analysis-school/tree/main/final-work)

**Путь:** [`mts-data-analysis-school/final-work`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/final-work)  
**Направление:** NLP, антифрод, классификация, кластеризация

Итоговая работа по задаче классификации и кластеризации телефонного мошенничества. Проект связан с обработкой текстов звонков: нужно отличать мошеннические сценарии от обычных и дополнительно выделять группы мошеннических паттернов.

**Что было сделано:**

- сбор и подготовка датасета звонков;
- очистка и обработка текстов;
- маскирование чувствительных сущностей;
- обучение модели на базе RuBERT;
- LoRA-адаптация модели;
- оценка качества по PR-AUC, precision и F1;
- кластеризация мошеннических паттернов;
- интерпретация полученных кластеров.

**Стек:** Python, Pandas, PyTorch, Transformers, DeepPavlov RuBERT, LoRA, PEFT, scikit-learn, PCA, KMeans

---

## 4. [Потоковая система антифрода](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml-ops-2)

**Путь:** [`mts-data-analysis-school/ml-ops-2`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml-ops-2)  
**Направление:** ML-сервис, потоковая обработка, MLOps

Проект потоковой системы для определения мошеннических транзакций. События транзакций поступают в поток, модель рассчитывает риск, результат сохраняется в базу данных и отображается в интерфейсе мониторинга.

**Что было реализовано:**

- генерация событий транзакций;
- передача данных через Kafka;
- ML-сервис для скоринга транзакций;
- сохранение результатов в PostgreSQL;
- Streamlit-интерфейс для мониторинга;
- контейнеризация компонентов.

**Стек:** Python, Kafka, PostgreSQL, CatBoost, Streamlit, Docker

---

## 5. [Multi-Agent Interview Coach](https://github.com/KsyLight/ITMO_megaschool_case_3)

**Репозиторий:** [`ITMO_megaschool_case_3`](https://github.com/KsyLight/ITMO_megaschool_case_3)  
**Направление:** LLM, агенты, симуляция интервью

Приложение для проведения тренировочного технического собеседования. Система анализирует профиль кандидата, задаёт вопросы, проверяет ответы и формирует итоговый отчёт с обратной связью.

Проект построен как набор агентов с разными ролями: сбор исходной информации, проведение интервью, проверка ответов и подготовка отчёта.

**Что было реализовано:**

- сценарий тренировочного интервью;
- агентная структура;
- управление состоянием диалога;
- проверка ответов через отдельный модуль;
- отчёт по итогам интервью;
- Streamlit-интерфейс.

---

**Стек:** Python, LangGraph, Streamlit, GigaChat API, Pydantic

## 6. [Rent Price Prediction — прогнозирование стоимости аренды](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml2)

**Путь:** [`mts-data-analysis-school/ml2`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml2)  
**Направление:** регрессия, оценка стоимости, классический ML

Проект по прогнозированию стоимости аренды жилья. По характеристикам объекта модель оценивает ожидаемую цену аренды.

**Что было сделано:**

- очистка и подготовка данных;
- обработка категориальных и числовых признаков;
- логарифмирование целевой переменной;
- обучение CatBoostRegressor;
- подбор гиперпараметров через Optuna;
- оценка качества по RMSE, MSE и R²;
- анализ признаков через SHAP.

**Стек:** Python, Pandas, CatBoost, scikit-learn, Optuna, SHAP, Statsmodels

**Результат:** 1-е место в Kaggle-соревновании ШАД МТС.

---

## 7. [NLP Salary Prediction](https://github.com/KsyLight/mts-data-analysis-school/tree/main/nn1)

**Путь:** [`mts-data-analysis-school/nn1`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/nn1)  
**Направление:** NLP, регрессия по текстовым данным

Проект по прогнозированию зарплаты на основе описания вакансии. Основной фокус — обработка текстов вакансий и использование текстовых признаков для оценки зарплатного диапазона.

**Что было сделано:**

- обработка текстов вакансий;
- подготовка текстовых признаков;
- сравнение классических и нейросетевых подходов;
- обучение моделей регрессии;
- оценка качества предсказаний;
- подготовка решения для Kaggle-соревнования ШАД МТС.

**Стек:** Python, PyTorch, Transformers, TF-IDF, Ridge, scikit-learn

---

## 8. [Fraud Detection — классификация мошеннических транзакций](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml1)

**Путь:** [`mts-data-analysis-school/ml1`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml1)  
**Направление:** классический ML, антифрод, классификация

Проект по выявлению мошеннических транзакций. Задача решалась как бинарная классификация: по признакам операции нужно определить, является ли транзакция подозрительной.

**Что было сделано:**

- предобработка транзакционных данных;
- создание признаков;
- обучение CatBoostClassifier;
- подбор гиперпараметров через Optuna;
- оценка качества по F1-score;
- анализ важности признаков.

**Стек:** Python, Pandas, CatBoost, scikit-learn, Optuna, SHAP

---

## 9. [Stacking Models with Uncertainty Estimation](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml3)

**Путь:** [`mts-data-analysis-school/ml3`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml3)  
**Направление:** ансамбли, регрессия, оценка неопределённости

Проект по построению ансамбля регрессионных моделей. Предсказания нескольких моделей объединяются через мета-модель, дополнительно оценивается неопределённость результата.

**Что было сделано:**

- пайплайн предобработки данных;
- обучение CatBoost, LightGBM, XGBoost, RandomForest и Ridge;
- стекинг моделей;
- подбор гиперпараметров;
- оценка неопределённости;
- анализ ошибок и доверия к предсказаниям.

**Стек:** Python, scikit-learn, CatBoost, LightGBM, XGBoost, Optuna, SHAP

---

## 10. [Определение предпочтительного изображения](https://github.com/KsyLight/mts-data-analysis-school/tree/main/nn2)

**Путь:** [`mts-data-analysis-school/nn2`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/nn2)  
**Направление:** Computer Vision, эмбеддинги, классификация

Проект по определению более предпочтительного изображения из пары. Используются эмбеддинги предобученной модели CLIP, поверх которых обучается классификатор.

**Что было сделано:**

- получение эмбеддингов изображений;
- работа с предобученной CLIP-моделью;
- подготовка признаков для пар изображений;
- обучение классификатора;
- оценка качества модели.

**Стек:** Python, PyTorch, CLIP, CatBoost

---

## Дополнительные проекты

### [RAG по PDF-документу](https://github.com/KsyLight/mts-data-analysis-school/tree/main/nn3)

**Путь:** [`mts-data-analysis-school/nn3`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/nn3)

Учебный RAG-пайплайн по PDF-документу. Реализованы разбиение текста, построение индекса, поиск релевантных фрагментов и генерация ответа по найденному контексту.

**Стек:** Python, LangChain, Chroma, BM25Retriever, EnsembleRetriever, multilingual-e5, Ollama

---

### [FastAPI Seller & Books Project](https://github.com/KsyLight/mts-data-analysis-school/tree/main/mts-shad-fastapi-project)

**Путь:** [`mts-data-analysis-school/mts-shad-fastapi-project`](https://github.com/KsyLight/mts-data-analysis-school/tree/main/mts-shad-fastapi-project)

Backend-проект на FastAPI с авторизацией, CRUD-операциями, SQLAlchemy, SQLite и тестами. Вынесен в дополнительные проекты, так как показывает базовое понимание API, но не является ключевым ML-проектом.

**Стек:** Python, FastAPI, SQLAlchemy, JWT, SQLite, pytest

## Учебные работы и эксперименты

- **Математические основы машинного обучения, ИТМО** (закрытый) — численные методы МНК, стохастическая оптимизация, ядерные модели и оценка качества.
- **Лабораторные работы магистратуры ИТМО** (закрытый) — серия работ по машинному обучению, включая реализацию нейросети на NumPy и проверку качества на разных схемах разбиения.
- [Школа анализа данных МТС](https://github.com/KsyLight/mts-data-analysis-school) — общий репозиторий курсовых работ по ML, нейросетям, анализу данных и MLOps.
- [Пакетный скоринг в Docker](https://github.com/KsyLight/mts-data-analysis-school/tree/main/ml-ops-1) — обработка входных файлов, запуск модели и сохранение результатов.
- [Регрессия для стоимости авиабилетов](https://github.com/KsyLight/mts-data-analysis-school/tree/main/math-final-project) — итоговый проект по математике с регрессионным анализом факторов стоимости билета.

## Другие материалы на GitHub

- [Портфолио Data Analytics / Product Analytics](https://github.com/KsyLight/portfolio-da-pa) — SQL, продуктовые эксперименты и прикладные исследования.
- [Профиль GitHub](https://github.com/KsyLight/KsyLight) — контакты и ссылки на работы.
- [Резюме и PDF-портфолио](https://github.com/KsyLight/my-cv) — версии на русском и английском.

