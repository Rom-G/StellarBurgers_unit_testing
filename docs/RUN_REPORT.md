# Отчёт о прогоне — Stellar Burgers (юнит-тесты)

Фактические результаты прогона юнит-тестов логики класса `Burger`
по тест-плану: [TEST_PLAN.md](../TEST_PLAN.md).
Смежные проекты: [API-тестирование](https://github.com/Rom-G/StellarBurgers_API_testing),
[UI-тестирование](https://github.com/Rom-G/StellarBurgers_UI_testing).

## Общие сведения

| Параметр | Значение |
|---|---|
| Дата прогона | 26.11.2026, 10:57 (UTC+07:00) |
| Окружение | Windows 11 10.0; Amazon Corretto 11.0.31; Maven 3.9 |
| Запуск | `mvn clean test` (maven-surefire-plugin 3.0.2) |

## Итог

**22 из 22 тестов passed, 0 failures, 0 errors, 0 skipped.** Все три тест-класса
выполнены за 1,02 с суммарного времени. Логика класса `Burger` (состав бургера,
расчёт цены, чек-лист рецепта, операции со списком ингредиентов) работает
согласно ожиданиям на всех покрытых сценариях.

Покрытие JaCoCo по классу Burger: **100%** по всем метрикам
(instructions 133/133, branches 4/4, methods 7/7, lines 23/23).

## Детализация по классам

| Тест-класс | Что проверяет | Тестов | Статус | Время |
|---|---|---|---|---|
| BurgerCallMultiplicityTest | Число вызовов зависимостей через Mockito `verify()` | 6 | passed | 0,867 с |
| BurgerChangeIngredientsTest | Операции со списком ингредиентов: добавление, удаление, перемещение | 6 | passed | 0,030 с |
| BurgerParameterizedTest | Расчёт цены и чек-лист рецепта на наборах данных (параметризация) | 10 | passed | 0,119 с |

## Детализация по кейсам (ID — по тест-плану)

### BurgerParameterizedTest — цена и чек (параметризация)

| ID | Тест-метод | Проверка | Время |
|---|---|---|---|
| TC-P-01 | `getPriceReturnsExpectedValueTest[0]–[4]` | цена бургера = булочка ×2 + ингредиенты, 5 наборов состава | 0,019 / 0,009 / 0,010 / 0,010 / 0,015 с |
| TC-P-02 | `getReceiptReturnsExpectedValueTest[0]–[4]` | чек совпадает с эталонным (эталон — `ReceiptData`), 5 наборов | 0,023 / 0,003 / 0,010 / 0,002 / 0,002 с |

10 кейсов покрываются двумя тест-методами за счёт параметризации
(`@RunWith(Parameterized.class)`).

### BurgerChangeIngredientsTest — изменение состава

| ID | Тест-метод | Проверка | Время |
|---|---|---|---|
| TC-C-01 | `removeIngredientDecreasesSizeListTest` | после удаления размер списка уменьшается | <0,001 с |
| TC-C-02 | `removeIngredientRemovesIngredientTest` | удалённый ингредиент отсутствует в списке | 0,019 с |
| TC-C-03 | `removeIngredientShiftsTheRightElementTest` | сосед справа встаёт на место удалённого | <0,001 с |
| TC-C-04 | `moveIngredientSetsToNewIndexTest` | перемещение ставит ингредиент на новый индекс | 0,006 с |
| TC-C-05 | `moveIngredientBringsListBackToOriginalSizeTest` | после перемещения размер списка не меняется | <0,001 с |
| TC-C-06 | `moveIngredientShiftsNeighboringElementTest` | порядок остальных элементов сохраняется | <0,001 с |

### BurgerCallMultiplicityTest — количество вызовов

| ID | Тест-метод | Проверка | Время |
|---|---|---|---|
| TC-M-01 | `getPriceCallsBunGetPriceOnceTest` | цена булочки учитывается 1 раз | 0,004 с |
| TC-M-02 | `getPriceCallsIngredientGetPriceOnceTest` | цена каждого ингредиента учитывается 1 раз | 0,004 с |
| TC-M-03 | `getReceiptCallsBunGetNameTwiceTest` | имя булочки запрашивается 2 раза | 0,005 с |
| TC-M-04 | `getReceiptCallsIngredientGetTypeOnceTest` | тип ингредиента запрашивается 1 раз | 0,005 с |
| TC-M-05 | `getReceiptCallsIngredientGetNameOnceTest` | имя ингредиента запрашивается 1 раз | 0,005 с |
| TC-M-06 | `getReceiptCallsBurgerGetPriceOnceTest` | расчёт цены делегируется в `getPrice()` 1 раз | 0,732 с |

## Наблюдения

1. **Unused stubbings в `BurgerParameterizedTest`.** В выводе surefire фиксируются
   MockitoHint о неиспользуемых заглушках, настроенных в `setUp` (стаббинги
   цены для тестов рецепта, которым цена не нужна). На результат не влияет —
   тесты проходят; для чистоты можно перенести стаббинги из `setUp` в конкретные
   тесты, которым они требуются. Устраняется в плановом порядке, не блокирует.
2. **Самый долгий кейс — TC-M-06 (0,73 с)** — инициализация Mockito-инфраструктуры
   в первом классе прогона; последующие классы выполняются за сотые доли секунды.
   Характерное поведение прогонов JUnit + Mockito, не является проблемой.

## Связанные документы

- [TEST_PLAN.md](../TEST_PLAN.md) — сценарии, обоснование техник, граничные случаи;
- [README.md](../README.md) — описание проекта и запуск.
