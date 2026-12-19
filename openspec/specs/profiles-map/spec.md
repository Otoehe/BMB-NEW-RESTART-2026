# profiles-map Specification

## Purpose
Описати профілі користувачів, живу карту виконавців, сценарії й відгуки.

## Requirements

### Requirement: Профіль
Кожен користувач SHALL мати запис у `profiles` (`display_name`, `avatar_url`, `bio`, `role`, `location`,
`is_location_public`); аватар SHALL зберігатися в бакеті `avatars`.

#### Scenario: Користувач ховає локацію
- **WHEN** `is_location_public` = false
- **THEN** користувач SHALL NOT показуватися на карті

### Requirement: Жива карта
Сторінка `/MapPages` SHALL отримувати користувачів для карти через RPC `get_public_map_users`
і показувати їх на MapLibre/Mapbox разом із середнім рейтингом з `reviews`.

#### Scenario: Відкрито профіль на карті
- **WHEN** користувач натискає на іншого користувача
- **THEN** SHALL показатися його рейтинг і відгуки, і можна SHALL залишити відгук

### Requirement: Сценарії
Виконавець SHALL публікувати сценарії поведінки в `scenarios` (`title`, `description`, `price`, `creator_id`),
а свої отримані й створені замовлення бачити через RPC `get_my_received_orders` і `get_my_created_orders`.

#### Scenario: Виконавець переглядає замовлення
- **WHEN** виконавець відкриває `/GetScenario`
- **THEN** SHALL показатися отримані замовлення з можливістю підписати виконання
