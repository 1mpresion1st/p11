# Описание проекта: Планировщик бюджета (Budget Planner)

## Общая информация

**Название:** pr11 (Budget Planner)  
**Тип:** Flutter мобильное приложение для управления личными финансами  
**Архитектура:** Clean Architecture с разделением на Domain, Data и Presentation слои  
**State Management:** MobX  
**Навигация:** GoRouter  
**Dependency Injection:** GetIt  

## Назначение приложения

Приложение "Ало бизнес? Да-да, деньги!" предназначено для:
- Учета доходов и расходов (транзакций)
- Управления финансовыми целями
- Контроля бюджетов по категориям
- Управления регулярными платежами
- Хранения чеков и вложений (attachments)
- Анализа статистики расходов

## Архитектура проекта

### Структура слоев

#### 1. Domain Layer (`lib/domain/`)
**Независимый слой бизнес-логики**

**Entities (Сущности):**
- `Transaction` - транзакция (доход/расход) с полями: id, amount, date, type (income/expense), category, note, goalId, budgetId, attachmentId
- `Goal` - финансовая цель с полями: id, name, targetAmount, targetDate, icon, description, createdAt
- `GoalSubtask` - подзадача цели: id, goalId, name, targetAmount, order
- `CategoryBudget` - бюджет по категории
- `RecurringPayment` - регулярный платеж
- `Attachment` - вложение/чек
- `Statistics` - статистика

**Repositories (Интерфейсы):**
- `TransactionsRepository` - работа с транзакциями
- `GoalsRepository` - работа с целями
- `CategoryBudgetsRepository` - работа с бюджетами
- `RecurringPaymentsRepository` - работа с регулярными платежами
- `AttachmentsRepository` - работа с вложениями

**Use Cases (Бизнес-логика):**

**Transactions:**
- `GetAllTransactions` - получить все транзакции
- `GetTransactions` - получить транзакции с фильтрами
- `GetTransactionById` - получить транзакцию по ID
- `AddTransaction` - добавить транзакцию
- `UpdateTransaction` - обновить транзакцию
- `DeleteTransaction` - удалить транзакцию

**Goals:**
- `GetAllGoals` - получить все цели
- `GetGoalById` - получить цель по ID
- `GetGoalSubtasks` - получить подзадачи цели
- `SaveGoal` - сохранить цель (создать/обновить)
- `DeleteGoal` - удалить цель

**Category Budgets:**
- `GetAllBudgets` - получить все бюджеты
- `GetBudgetById` - получить бюджет по ID
- `SaveBudget` - сохранить бюджет
- `DeleteBudget` - удалить бюджет

**Recurring Payments:**
- `GetAllRecurringPayments` - получить все регулярные платежи
- `GetRecurringPaymentById` - получить платеж по ID
- `SaveRecurringPayment` - сохранить платеж
- `DeleteRecurringPayment` - удалить платеж

**Attachments:**
- `GetAllAttachments` - получить все вложения
- `GetAttachmentById` - получить вложение по ID
- `AddAttachment` - добавить вложение
- `DeleteAttachment` - удалить вложение

**Statistics:**
- `GetCategoryStats` - статистика по категориям
- `GetBalanceDynamics` - динамика баланса
- `GetTotalAmount` - общая сумма

#### 2. Data Layer (`lib/data/`)
**Слой работы с данными**

**Data Sources (Источники данных):**
- `TransactionsLocalDataSource` - локальное хранение транзакций (in-memory)
- `GoalsLocalDataSource` - локальное хранение целей
- `CategoryBudgetsLocalDataSource` - локальное хранение бюджетов
- `RecurringPaymentsLocalDataSource` - локальное хранение регулярных платежей
- `AttachmentsLocalDataSource` - локальное хранение вложений

**Models (DTO):**
- Модели для сериализации/десериализации данных

**Repositories (Реализации):**
- `TransactionsRepositoryImpl` - реализация репозитория транзакций
- `GoalsRepositoryImpl` - реализация репозитория целей
- `CategoryBudgetsRepositoryImpl` - реализация репозитория бюджетов
- `RecurringPaymentsRepositoryImpl` - реализация репозитория регулярных платежей
- `AttachmentsRepositoryImpl` - реализация репозитория вложений

**Legacy (Устаревшие сервисы):**
- `TransactionsService` - старый сервис транзакций (для обратной совместимости)
- `GoalsService` - старый сервис целей
- `CategoryBudgetsService` - старый сервис бюджетов
- `RecurringPaymentsService` - старый сервис регулярных платежей
- `AttachmentsService` - старый сервис вложений
- `StatisticsService` - старый сервис статистики

**Demo Data:**
- `demo_data.dart` - демонстрационные данные для инициализации (50 транзакций за последние 5 месяцев)

#### 3. Presentation Layer (`lib/ui/`)
**Слой пользовательского интерфейса**

**Основные модули:**

**1. Home (`ui/home/`)**
- `HomeScreen` - главный экран с балансом и навигацией ко всем функциям
  - Показывает текущий баланс (доходы - расходы)
  - Быстрый обзор по категориям
  - Кнопки навигации ко всем разделам

**2. Transactions (`ui/transactions/`)**
- **Screens:**
  - `TransactionsListScreen` - список всех транзакций
  - `AddTransactionScreen` - добавление/редактирование транзакции
  - `TransactionDetailsScreen` - детали транзакции
  - `TransactionItem` - виджет элемента транзакции в списке
- **Stores (MobX):**
  - `TransactionsListStore` - состояние списка транзакций
  - `AddTransactionStore` - состояние формы добавления транзакции
  - `TransactionDetailsStore` - состояние деталей транзакции
- **Routes:**
  - `routes.dart` - определение маршрутов для транзакций

**3. Goals (`ui/goals/`)**
- **Screens:**
  - `GoalsListScreen` - список финансовых целей
  - `GoalDetailsScreen` - детали цели с подзадачами
  - `AddGoalScreen` - добавление/редактирование цели
- **Stores:**
  - `GoalsListStore` - состояние списка целей
  - `GoalDetailsStore` - состояние деталей цели
  - `AddGoalStore` - состояние формы добавления цели
- **Models:**
  - `GoalWithProgress` - модель цели с информацией о прогрессе

**4. Category Budgets (`ui/category_budgets/`)**
- **Screens:**
  - `CategoryBudgetsScreen` - список бюджетов по категориям
  - `EditCategoryBudgetScreen` - редактирование бюджета категории
  - `CategoryBudgetItem` - виджет элемента бюджета
  - `BudgetProgressBar` - индикатор прогресса бюджета
- **Stores:**
  - `CategoryBudgetsStore` - состояние списка бюджетов
  - `EditCategoryBudgetStore` - состояние формы редактирования бюджета
- **Models:**
  - `CategoryBudgetWithProgress` - модель бюджета с информацией о прогрессе

**5. Recurring Payments (`ui/recurring_payments/`)**
- **Screens:**
  - `RecurringPaymentsListScreen` - список регулярных платежей
  - `AddRecurringPaymentScreen` - добавление/редактирование регулярного платежа
- **Stores:**
  - `RecurringPaymentsListStore` - состояние списка регулярных платежей
  - `AddRecurringPaymentStore` - состояние формы добавления платежа

**6. Attachments (`ui/attachments/`)**
- **Screens:**
  - `AttachmentsGalleryScreen` - галерея всех вложений/чеков
  - `AttachmentFullScreen` - полноэкранный просмотр вложения
- **Stores:**
  - `AttachmentsGalleryStore` - состояние галереи вложений
  - `AttachmentFullStore` - состояние просмотра вложения
- **Models:**
  - `AttachmentWithMeta` - модель вложения с метаданными

**7. Statistics (`ui/statistics/`)**
- **Screens:**
  - `StatisticsScreen` - экран статистики
  - `CategoryPieChart` - круговая диаграмма по категориям
  - `BalanceLineChart` - линейный график динамики баланса
  - `StatisticsSummaryCard` - карточка с общей статистикой
  - `StatisticsModeSelector` - выбор режима статистики
  - `StatisticsPeriodSelector` - выбор периода статистики
- **Stores:**
  - `StatisticsStore` - состояние статистики

**8. Models (`ui/models/`)**
- Модели для представления данных в UI (с дополнительными вычисляемыми полями)

#### 4. Core (`lib/core/`)
**Общие компоненты**

- **DI (`core/di/`):**
  - `injection_container.dart` - настройка Dependency Injection (GetIt)
    - Регистрация всех data sources
    - Регистрация всех репозиториев
    - Регистрация всех use cases
    - Регистрация legacy сервисов (для обратной совместимости)
    - Инициализация демо-данных

- **Constants (`core/constants/`):**
  - Константы приложения

- **Errors (`core/errors/`):**
  - Обработка ошибок

## Навигация

Приложение использует GoRouter для навигации. Все маршруты определены в `main.dart`:

- `/` - HomeScreen (главный экран)
- `/transactions` - список транзакций
- `/transactions/add` - добавление транзакции
- `/transactions/:id` - детали транзакции
- `/statistics` - статистика
- `/category-budgets` - бюджеты по категориям
- `/category-budgets/edit` - редактирование бюджета
- `/goals` - список целей
- `/goals/add` - добавление цели
- `/goals/:id` - детали цели
- `/recurring-payments` - список регулярных платежей
- `/recurring-payments/add` - добавление регулярного платежа
- `/attachments` - галерея вложений
- `/attachments/:id` - просмотр вложения

## Технологический стек

- **Flutter SDK:** ^3.9.2
- **State Management:** MobX (^2.5.0) с code generation
- **Navigation:** GoRouter (^14.2.7)
- **Dependency Injection:** GetIt (^7.7.0)
- **Charts:** fl_chart (^0.66.0)
- **Images:** cached_network_image (^3.4.1), image_picker (^1.0.0)

## Особенности реализации

1. **Clean Architecture:** Строгое разделение на слои с соблюдением правил зависимостей
2. **Use Cases Pattern:** Вся бизнес-логика инкапсулирована в use cases
3. **Repository Pattern:** Абстракция работы с данными через интерфейсы
4. **MobX Stores:** Реактивное управление состоянием UI
5. **Legacy Support:** Старые сервисы сохранены для обратной совместимости со старыми экранами
6. **Demo Data:** Приложение инициализируется с демонстрационными данными (50 транзакций)

## Текущее состояние

- ✅ Реализована Clean Architecture
- ✅ Все основные use cases созданы
- ✅ Репозитории и data sources реализованы
- ✅ UI экраны созданы с MobX stores
- ✅ Навигация настроена
- ⚠️ Legacy сервисы еще используются в некоторых местах (планируется миграция)
- ⚠️ Данные хранятся in-memory (планируется персистентное хранение)

## Основные сущности и их связи

- **Transaction** может быть связана с:
  - `goalId` - финансовой целью
  - `budgetId` - бюджетом категории
  - `attachmentId` - вложением/чеком

- **Goal** может иметь подзадачи (`GoalSubtask`)

- **CategoryBudget** отслеживает лимиты расходов по категориям

- **RecurringPayment** - шаблоны для регулярных платежей

- **Attachment** - изображения чеков и документов, привязанные к транзакциям

## Поток данных

1. **UI (Screen/Widget)** → вызывает метод в **Store (MobX)**
2. **Store** → вызывает **Use Case**
3. **Use Case** → вызывает метод **Repository Interface**
4. **Repository Implementation** → вызывает **Data Source**
5. **Data Source** → возвращает данные
6. Данные проходят обратно по цепочке и обновляют состояние в Store
7. **Store** уведомляет UI через MobX реактивность

## Зависимости между модулями

- **Domain** ← не зависит ни от чего
- **Data** ← зависит от Domain
- **UI** ← зависит от Domain
- **Core** ← может использоваться всеми слоями

