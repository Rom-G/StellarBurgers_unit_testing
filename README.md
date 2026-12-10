# Stellar Burgers — юнит-тестирование

Юнит-тесты сервиса заказа бургеров: логика класса `Burger` — расчёт цены,
чек рецепта, операции со списком ингредиентов — в изоляции от зависимостей.

Один из трёх репозиториев, закрывающих уровни тестирования одного приложения:
изолированная логика (unit) → HTTP-контракт
([API-тестирование](https://github.com/Rom-G/StellarBurgers_API_testing)) →
интерфейс ([UI-тестирование](https://github.com/Rom-G/StellarBurgers_UI_testing)).

## Технологии

![Java](https://img.shields.io/badge/Java-11-orange)
![Maven](https://img.shields.io/badge/Maven-3.9-blue)
![JUnit](https://img.shields.io/badge/JUnit-4.13.2-red)
![Mockito](https://img.shields.io/badge/Mockito-3.12.4-green)
![JaCoCo](https://img.shields.io/badge/coverage-100%25-brightgreen)

## Структура проекта

    src
    ├── main
    │   └── java/ru/stellarburgers        — код программы: Bun, Burger, Ingredient, IngredientType, Database
    └── test
        └── java/ru/stellarburgers
            ├── dto                       — тестовые данные: BunData, IngredientData
            ├── BurgerParameterizedTest   — цена и чек: 5 параметризованных наборов
            ├── BurgerChangeIngredientsTest — removeIngredient, moveIngredient
            ├── BurgerCallMultiplicityTest  — verify: количество вызовов зависимостей
            └── ReceiptData               — эталонные чеки для сравнения

    docs
    ├── jacoco        — отчёт о покрытии (JaCoCo)
    └── RUN_REPORT.md — сводка прогона: статусы по кейсам, наблюдения

## Как запустить

1. Клонировать репозиторий:

        git clone https://github.com/Rom-G/StellarBurgers_unit_testing.git

2. Запустить тесты:

        mvn clean test

3. Собрать отчёт о покрытии:

        mvn verify

4. Посмотреть результаты:
   - **JaCoCo** (покрытие): `docs/jacoco/index.html` — актуальный отчёт лежит в репозитории;
   - **Статусы тестов**: [docs/RUN_REPORT.md](docs/RUN_REPORT.md).

## Что покрыто

Сценарии, обоснование техник и граничные случаи — в [TEST_PLAN.md](TEST_PLAN.md).

| Тестовый класс | Методы Burger | Приёмы |
|---|---|---|
| BurgerParameterizedTest | getPrice, getReceipt | параметризация, моки, стабы |
| BurgerChangeIngredientsTest | removeIngredient, moveIngredient | моки, Assume для граничного случая |
| BurgerCallMultiplicityTest | getPrice, getReceipt | verify, spy |

## Покрытие

**100%** по классу Burger (JaCoCo): 133/133 instructions, 4/4 branches, 7/7 methods, 23/23 lines.

![Отчёт JaCoCo](docs/jacoco-report.png)

## Результаты

`mvn clean test` — **22 из 22 тестов passed, 0 failures, 0 errors, 0 skipped**,
суммарное время 1,02 с. Детализация по кейсам с привязкой к ID тест-плана —
в [RUN_REPORT.md](docs/RUN_REPORT.md).

## Контакты

Роман Данилов — [Telegram: @RVDanilov](https://t.me/RVDanilov) — rom-goldberg@ya.ru