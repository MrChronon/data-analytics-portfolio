# Data Analytics Portfolio

<p align="center">
  <img src="./assets/portfolio-overview.svg" alt="Data Analytics, Research and AI Automation portfolio overview" width="100%">
</p>

Портфолио проектов по аналитике данных и AI: Python, SQL, Excel, SPSS, статистика, очистка данных, расчёт метрик, API-интеграции, LLM и формализация требований для систем компьютерного зрения.

## Стек

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![VBA](https://img.shields.io/badge/VBA-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![SPSS](https://img.shields.io/badge/SPSS-5B5B9F?style=for-the-badge)
![Statistics](https://img.shields.io/badge/Statistics-6F42C1?style=for-the-badge)
![REST API](https://img.shields.io/badge/REST_API-005571?style=for-the-badge)
![LLM](https://img.shields.io/badge/LLM-7C3AED?style=for-the-badge)
![BPMN](https://img.shields.io/badge/BPMN-FF6B35?style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-2D7D9A?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## О чём это портфолио

- **Аналитика данных:** очистка, EDA, расчёт метрик, проверка качества данных, визуализация и интерпретация результатов.
- **Статистика и исследования:** проверка гипотез, корреляции, регрессии, A/B, SPSS и работа с исследовательскими данными.
- **AI и автоматизация:** REST API, PostgreSQL, LLM, CRM-интеграции, Speech-to-Text и проектирование AI-workflows.
- **Computer Vision и процессы:** работа с неструктурированной технической информацией, формализация требований, чек-листы, BPMN и перевод логики машинного зрения в понятные рабочие регламенты.

## Карта портфолио

```mermaid
flowchart TB
    P[Data Analytics Portfolio]
    P --> D[Data Analytics]
    P --> R[Research & Statistics]
    P --> A[AI & Automation]

    D --> D1[Salary EDA]
    D --> D2[YouTube Statistics]
    D --> D3[TopFace Prolongation]
    D --> D4[Data Quality / Excel Tests]
    D --> D5[Ride-Hailing Funnel / A-B Hypotheses]
    D --> D6[RKC Data Quality / VBA]
    D --> D7[AIDA64 Inventory ETL]

    R --> R1[EEG Analysis - SPSS]
    R --> R2[Hypotheses / Correlations / Regression]
    R --> R3[A-B and ML Metrics]

    A --> A1[CityCar AI Agent Test]
    A --> A2[BULL - Local LLM Benchmark]
    A --> A3[API and CRM Automation]
    A --> A4[NVI - Machine Vision Regulations]
```

**Вектор развития:** Data Analyst → Behavioral Analytics → Applied AI / LLM systems. Мой основной интерес - задачи, где данные, поведение пользователей и AI соединяются в одном рабочем процессе.

## Проекты

| Проект | О чём проект | Стек | Результат |
|---|---|---|---|
| [AIDA64 Inventory Parser](./aida64-inventory-parser/) | Практический ETL-проект для инвентаризации IT-активов: пакетный парсинг CSV/ZIP, нормализация характеристик оборудования, проверки качества данных и автоматизация Excel | Python, pandas, openpyxl, Jupyter Notebook, ETL, Data Quality | Обработаны 44 реальных отчёта и синтетический пакет из 160 отчётов без потери строк; сформирован реестр из 20 столбцов, журнал проверок и статистика полноты |
| [Ride-Hailing Product Funnel & A/B Hypotheses](./ride-hailing-product-analysis/) | Продуктовый анализ 101 500 сессий ride-hailing приложения: воронка, сегментация, проблемные сценарии и подготовка гипотез для A/B-тестов | Python, pandas, SciPy, Matplotlib, Product Analytics, A/B, ICE | Найдены ключевые точки потерь и проблемные сегменты, выполнена парная проверка Android/iOS критерием Уилкоксона, сформированы 7 SMART-гипотез, ICE-рейтинг и мини-дизайн TOP-3 A/B-тестов |
| [Salary EDA](./salary-eda/) | Анализ учебного датасета о зарплатах: очистка, распределения, факторы дохода, верхний зарплатный дециль | Python, pandas, Matplotlib, Seaborn, statsmodels | Подготовлена очищенная выборка, построены визуализации и OLS-модели, описан профиль верхних зарплат |
| [Global YouTube Statistics Analysis](./youtube-statistics-analysis/) | EDA и статистический анализ популярных YouTube-каналов: пропуски, распределения, корреляции, линейная и логистическая регрессия | Python, pandas, SciPy, scikit-learn, Matplotlib, Seaborn, missingno | Сравнены Pearson/Spearman, проведена диагностика остатков, классификация оценена по accuracy и macro F1 с stratify и baseline |
| [Horse Colic Data Quality EDA](./horse-colic-eda/) | Проверка качества табличного датасета: коды категорий, пропуски, выбросы, стратегия заполнения | Python, pandas, NumPy, SciPy, Matplotlib | Сохранены все строки, исправлена ошибка кодирования, итоговая таблица приведена к состоянию без пропусков |
| [Effective Mobile Data Analyst Test](./effective-mobile/) | Полное тестовое задание для аналитика: вероятность, Python, SQL, статистика, A/B-тесты и ML-метрики | Python, SQL, statistics, ML metrics | Оформлены решения с пояснениями, оценкой сложности, SQL-запросами и ручными расчётами метрик |
| [TopFace Prolongation Analysis](./top-face/) | Анализ клиентских проектов и финансовых данных для расчёта пролонгаций по отделу, менеджерам и месяцам | Python, pandas, Jupyter Notebook, Excel | Рассчитаны коэффициенты пролонгации за 2023 год, найдены проблемные зоны и подготовлен Excel-отчёт |
| [OctopusTech SPSS EEG Analysis](./octopustech-spss-eeg-analysis/) | Статистический анализ EEG-данных: сравнение baseline и stimulus по alpha, beta и theta | SPSS, Excel, statistics | Проверены гипотезы, описаны ограничения выборки, выделены стимулы с более выраженным откликом |
| [RKC Billing Data Quality & VBA](./rkc-excel-data-quality/) | Проверка качества Excel-выгрузки по 3 990 ЛС: пропуски, расчётные зависимости, восстановление классификации, реконструкция начислений и VBA-свод по дебиторской задолженности | Excel, INDEX/MATCH, COUNTIFS, SUMIF, SUMPRODUCT, VBA, Data Quality | Выявлено 330 проблемных ЛС, восстановлено 23 пропуска типа строения, после реконструкции осталось 81 ЛС с недостаточными первичными данными |
| [Data Management 365 Excel Test](./data-management-365-excel-test/) | Тестовое Excel-задание: сопоставление двух таблиц по составному ключу, агрегация, поиск отсутствующих записей и классификация по размеру файла | Excel, XLOOKUP, AVERAGEIF, MINIFS, COUNTIFS, FILTER, IF | Рассчитаны метрики, найдены и добавлены 5 пропущенных файлов, подготовлен двуязычный отчёт в DOCX и PDF |
| [Excel Test Assignment](./gbuz-gvv3-excel-test/) | Excel-тестовое: уникальные значения, частоты, поиск, дубликаты, диаграмма и преобразование таблицы | Excel, formulas, dynamic arrays | Подготовлен итоговый Excel-файл, нормализованная таблица и сопроводительное письмо с допущениями |
| [NVI Machine Vision Regulations](./nvi-machine-vision-regulations/) | Извлечение требований из 35-минутного неструктурированного видео и формализация логики промышленной системы машинного зрения | Computer Vision, BPMN, requirements analysis, technical documentation | Неструктурированная техническая информация преобразована в регламент, чек-лист, схему расположения камеры и BPMN-логику события детектируемого системой компьютерного зрения |
| [CityCar AI Agent Test](./citycar-ai-agent-test/) | Архитектура AI-системы для анализа продаж: amoCRM, телефония, Speech-to-Text, LLM-анализ разговоров и управленческий отчёт | Python, REST API, amoCRM, SQL, PostgreSQL, LLM, Speech-to-Text | Спроектирована архитектура, описаны риски и human-in-the-loop, добавлен Python-пример для amoCRM и ссылка на мой AI-проект [BULL](https://github.com/MrChronon/bull) |

## Основные навыки

- Python и pandas для анализа данных;
- ETL-процессы, пакетный парсинг CSV/ZIP, контроль качества и автоматизация Excel-отчётности;
- SQL для аналитических запросов;
- REST API и интеграции внешних сервисов;
- локальные LLM, AI-assisted workflows и сравнительное тестирование моделей;
- работа с неструктурированной информацией и перевод её в формальные требования;
- формализация требований, BPMN и проектирование логики процессов;
- работа с кейсами компьютерного зрения и подготовка технических регламентов;
- Excel для расчётов, поиска, агрегации, проверки качества данных и преобразования таблиц;
- VBA для автоматизации повторяемых Excel-операций;
- SPSS для статистического анализа исследовательских данных;
- статистика, проверка гипотез и интерпретация результатов;
- подготовка выводов для принятия решений.

## Контакты

- Telegram: @MrChronos
- Email: mr.e.anisimov@gmail.com
