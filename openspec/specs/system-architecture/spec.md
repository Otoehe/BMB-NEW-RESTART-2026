# system-architecture Specification

## Purpose
Описати, з яких частин складається BMB (Buy My Behavior), щоб кожна зміна враховувала
фронтенд, Supabase, смартконтракт escrow і сервер.

## Requirements

### Requirement: Склад системи
Система SHALL складатися з чотирьох частин: фронтенд `my-behavior/`, Supabase, смартконтракт escrow у BNB Smart Chain, сервер `bmb-server/`.

#### Scenario: Що входить у кожну частину
- **WHEN** зміна торкається однієї з частин
- **THEN** вона SHALL лишатися в межах цієї частини:
  `my-behavior/` — PWA на React 19 + Vite (rolldown-vite) + TypeScript + Tailwind + antd, react-router-dom;
  Supabase — Auth (email + пароль), таблиці `profiles`, `scenarios`, `orders`, `reviews` і таблиця голосів спору, RPC, Realtime, Storage (`avatars`, `order-proofs`);
  escrow — контракт `0x18e2B6D90E388D7AA86bAb9c524A153A379Af635` (chainId 56), USDT `0x55d398326f99059fF775485246999027B3197955`, гаманець MetaMask;
  `bmb-server/` — Express з клієнтом Supabase на service role key

#### Scenario: Фронтенд звертається до даних
- **WHEN** сторінка читає або змінює дані
- **THEN** вона SHALL робити це через `src/lib/supabaseClient.tsx` з anon key (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`)

### Requirement: Ключі й секрети
Service role key Supabase SHALL використовуватися лише в `bmb-server` (`SUPABASE_SERVICE_ROLE_KEY`) і MUST NOT потрапляти у фронтенд або в репозиторій.

#### Scenario: Додається нова змінна середовища
- **WHEN** фронтенду потрібна нова змінна
- **THEN** вона SHALL мати префікс `VITE_` і SHALL NOT бути секретом

### Requirement: Маршрути застосунку
Фронтенд SHALL мати маршрути: `/` → `/MapPages`, `/Register`, `/EnterPage`, `/manifestPage`, `/UsProfile`,
`/GetScenario`, `/MapPages`, `/MyOrders`, `/create-order`, `/order-details/:orderId`, `/edit-order/:orderId`,
`/dispute/:orderId`, `/dispute/not-found`.

#### Scenario: Додається сторінка
- **WHEN** з'являється нова сторінка
- **THEN** її маршрут SHALL бути доданий у `src/main.tsx` і в цей список

### Requirement: Відомі розриви в коді
Специфікація SHALL фіксувати відомі розриви, доки їх не закрито:
- `bmb-server/src/index.ts` імпортує `./routes/paymentRoutes`, якого немає в репозиторії;
- у `bmb-server` немає `package.json`, тому сервер не збирається з цього репозиторію;
- автоматичне закінчення замовлень викликається з браузера (RPC `check_and_expire_orders` щохвилини), а не на сервері.

#### Scenario: Закрито розрив
- **WHEN** зміна закриває один із розривів
- **THEN** вона SHALL прибрати його з цього списку
