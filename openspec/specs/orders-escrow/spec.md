# orders-escrow Specification

## Purpose
Описати життєвий цикл замовлення поведінки й те, як він пов'язаний з депозитом USDT в escrow.

## Requirements

### Requirement: Створення замовлення з депозитом
Замовник SHALL створювати замовлення на `/create-order` у два ончейн-кроки:
`approve` USDT на адресу escrow, потім `createOrder(orderId, performer, referrerOrZero, amount)`.
Якщо реферера немає, SHALL передаватися нульова адреса.

#### Scenario: Депозит успішний
- **WHEN** обидві транзакції підтверджено
- **THEN** USDT SHALL бути заблоковані в escrow, а замовлення в Supabase SHALL мати статус `paid_in_escrow`

#### Scenario: Мережа не BSC
- **WHEN** MetaMask підключений до іншої мережі
- **THEN** застосунок SHALL запропонувати перемкнутися на chainId `0x38` і не надсилати транзакцію

### Requirement: Статуси замовлення
Замовлення SHALL мати один зі статусів: `paid_in_escrow`, `in_progress`, `completed_by_executor`,
`completed`, `cancelled`, `expired`, `disputed`, `resolved`.

#### Scenario: Термін вийшов
- **WHEN** виконавець не встиг виконати замовлення
- **THEN** RPC `check_and_expire_orders` SHALL перевести його в `expired`

### Requirement: Підтвердження виконання
Виконавець SHALL підтверджувати виконання підписом без газу: `signMessage` від
`keccak256("BMB_EXECUTOR_CONFIRM", chainId, escrowAddress, orderId)`.
Замовник SHALL завершувати угоду транзакцією `confirmCompletionByCustomer(orderId, executorSignature)`,
після якої контракт розподіляє кошти між виконавцем, платформою й рефералом (подія `Released`).

#### Scenario: Замовник підтверджує
- **WHEN** замовник переглянув доказ і підтвердив
- **THEN** контракт SHALL виплатити кошти, а замовлення SHALL отримати статус `completed`

### Requirement: Сповіщення замовника
Фронтенд SHALL підписуватися через Supabase Realtime на зміни `orders` з `customer_id` поточного користувача
і показувати сповіщення при переходах у `in_progress`, `cancelled`, `expired`, `completed`.

#### Scenario: Виконавець прийняв замовлення
- **WHEN** статус змінився на `in_progress`
- **THEN** замовник SHALL побачити сповіщення, що час пішов
