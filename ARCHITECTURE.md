# Clean Architecture - Структура проекта

Проект реорганизован по принципам Clean Architecture. Структура разделена на три основных слоя:

## Структура проекта

```
lib/
├── core/                    # Общие компоненты
│   ├── di/                 # Dependency Injection
│   ├── constants/          # Константы приложения
│   └── errors/             # Обработка ошибок
│
├── domain/                 # Domain Layer (Бизнес-логика)
│   ├── entities/           # Бизнес-сущности (чистые модели)
│   ├── repositories/      # Интерфейсы репозиториев
│   └── usecases/           # Use Cases (бизнес-логика)
│
├── data/                   # Data Layer (Данные)
│   ├── datasources/        # Источники данных (local/remote)
│   ├── models/             # DTOs (Data Transfer Objects)
│   ├── repositories/       # Реализации репозиториев
│   └── demo_data.dart      # Демо-данные
│
└── presentation/           # Presentation Layer (UI)
    ├── features/           # Фичи приложения
    │   ├── transactions/
    │   ├── goals/
    │   ├── statistics/
    │   └── ...
    └── models/             # Presentation models (для UI)
```

## Слои архитектуры

### 1. Domain Layer (lib/domain/)
**Независимый слой** - не зависит от других слоев.

- **Entities**: Чистые бизнес-модели без зависимостей от фреймворков
- **Repositories**: Интерфейсы для работы с данными
- **Use Cases**: Бизнес-логика приложения

### 2. Data Layer (lib/data/)
**Зависит от Domain Layer**.

- **Data Sources**: Реализация источников данных (локальные, удаленные)
- **DTOs**: Модели для сериализации/десериализации
- **Repository Implementations**: Реализация интерфейсов из Domain

### 3. Presentation Layer (lib/presentation/)
**Зависит от Domain Layer**.

- **Stores**: State management (MobX stores)
- **Screens**: Экраны приложения
- **Widgets**: Переиспользуемые виджеты
- **Models**: Модели для представления данных в UI

## Принципы

1. **Dependency Rule**: Внутренние слои не зависят от внешних
2. **Separation of Concerns**: Каждый слой отвечает за свою задачу
3. **Testability**: Легко тестировать каждый слой независимо
4. **Maintainability**: Легко изменять и расширять функциональность

## Использование

### Добавление новой фичи

1. **Domain Layer**:
   - Создать entity в `domain/entities/`
   - Создать repository interface в `domain/repositories/`
   - Создать use cases в `domain/usecases/`

2. **Data Layer**:
   - Создать DTO в `data/models/`
   - Создать data source в `data/datasources/`
   - Реализовать repository в `data/repositories/`

3. **Presentation Layer**:
   - Создать store в `presentation/features/[feature]/stores/`
   - Создать screens в `features/[feature]/screens/`
   - Создать widgets в `features/[feature]/widgets/`

4. **Dependency Injection**:
   - Зарегистрировать в `core/di/injection_container.dart`

## Миграция

Старые файлы в `lib/features/` постепенно обновляются для использования новой архитектуры. 
Новые stores находятся в `lib/presentation/features/` и используют use cases вместо прямого обращения к services.

## Пример использования

```dart
// В Store
class TransactionsListStore {
  final GetAllTransactions _getAllTransactions;
  
  Future<void> load() async {
    final transactions = await _getAllTransactions();
    // ...
  }
}

// В DI
getIt.registerLazySingleton<GetAllTransactions>(
  () => GetAllTransactions(getIt()),
);
```

