# disputes Specification

## Purpose
Описати, як замовник оскаржує виконання і як спільнота вирішує спір.

## Requirements

### Requirement: Відкриття спору
Замовник SHALL відкривати спір ончейн транзакцією `openDispute(orderId)` (подія `DisputeOpened`),
після чого замовлення SHALL мати статус `disputed`.

#### Scenario: Замовник не згоден з доказом
- **WHEN** замовник натискає «оскаржити» на `/MyOrders`
- **THEN** спочатку SHALL пройти транзакція `openDispute`, і лише після її успіху змінюється статус у Supabase

### Requirement: Голосування за спором
Сторінка `/dispute/:orderId` SHALL показувати доказ із бакета `order-proofs` і дозволяти голосувати;
голос SHALL записуватися через RPC `increment_vote(row_id, column_name)`.

#### Scenario: Спору немає
- **WHEN** спір за `orderId` не знайдено
- **THEN** користувач SHALL потрапити на `/dispute/not-found`

### Requirement: Завершення спору
Результат спору SHALL завершуватися ончейн-виплатою (`Released`) або поверненням коштів замовнику (`Refunded`);
підпис рішення робить адреса `voteSigner` контракту. Замовлення після цього SHALL мати статус `resolved`.

#### Scenario: Спір вирішено на користь замовника
- **WHEN** голосування завершено проти виконавця
- **THEN** контракт SHALL повернути USDT замовнику (подія `Refunded`)
