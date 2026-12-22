# pytest-booker-platform-api

[![API tests](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/ci.yml/badge.svg)](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/ci.yml) [![Deploy docs](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/deploy-docs.yml/badge.svg)](https://github.com/lobanov-qa/pytest-booker-platform-api/actions/workflows/deploy-docs.yml)

Тесты для платформы [RESTful Booker](https://github.com/mwinteringham/restful-booker-platform). Учебная платформа: бронирование отелей, шесть Java-микросервисов с REST API. Тестовый фреймворк сделал на Python, pytest, HTTPX.

## Как устроено

- Клиенты разложены по сервисам, а также на public и private. Файлы тестов дублируют деление: test_public_booking.py, test_private_booking.py.
- Ответы проверяются Pydantic-моделью и JSON Schema.
- Данные генерирует Faker через фабрики.
- Маркеры smoke, regression и e2e, прогоны по слоям.
- Сквозной сценарий в tests/e2e: админ заводит комнату, она появляется в публичном списке, гость бронирует, бронь попадает в отчёт продаж.
- Хук HTTPX пишет в Allure запрос и готовую curl-команду.
- В отчётах каждый тест помечен epic/story и severity, каждый HTTP-запрос отдельным шагом, видно критичность и место падения.
- GitHub Actions: собирает сервисы Booker из Maven-исходников, поднимает docker compose, запускает pytest и выкладывает отчёты.

Allure с историей прогонов, покрытие по шести сервисам, документация: [lobanov-qa.github.io/pytest-booker-platform-api](https://lobanov-qa.github.io/pytest-booker-platform-api/).

![Отчёт](https://github.com/user-attachments/assets/b280e5ab-d742-4582-a392-15157f923e0f)

## Пример теста

Фикстура создаёт бронь, тест проверяет код, схему и совпадение данных с созданной бронью:

```python
@allure.story(AllureStory.BOOKING_RETRIEVAL)
@allure.tag(AllureTag.GET_ENTITY)
@allure.severity(Severity.BLOCKER)
def test_get_booking_success(
    self, booking_private_client: PrivateBookingClient, created_booking: BookingFixture
):
    booking_id = created_booking.response.bookingid
    response = booking_private_client.get_booking_api(booking_id)
    allure.dynamic.title(f"GET /booking/{booking_id} - Retrieve specific booking by ID")

    assert_status_code(response.status_code, HTTPStatus.OK)
    response_data = BookingSchema.model_validate_json(response.text)
    validate_json_schema(response.json(), response_data.model_json_schema())
    assert_get_booking_response(response_data, created_booking.response.booking)
```

## Запуск

Нужны Python 3.11+, Java и Maven (платформа собирается под JDK 26, Maven 3.9), Docker с docker compose, Git.

1. Собрать и поднять микросервисы:

```bash
git clone https://github.com/mwinteringham/restful-booker-platform.git
cd restful-booker-platform
mvn clean package -DskipTests -pl auth,booking,room,report,branding,message -am
docker compose up -d
```

2. Установить фреймворк:

```bash
cd ..
git clone https://github.com/lobanov-qa/pytest-booker-platform-api.git
cd pytest-booker-platform-api
python3 -m venv venv && source venv/bin/activate
pip install -e .
cp .env.example .env
```

На Windows активация venv\Scripts\activate.

3. Дождаться готовности сервисов и запустить тесты:

```bash
python scripts/wait_for_services.py
pytest tests/ --alluredir=allure-results -v
allure serve allure-results
```

## Структура

```
src/
├── clients/        # клиенты по сервисам: routes, схемы, public/private
│   ├── api_client.py    # базовый клиент, allure-шаги
│   ├── event_hooks.py   # лог запроса и curl в отчёт
│   └── api_coverage.py  # трекер покрытия на каждый сервис
├── data_factories/ # Faker-фабрики данных
└── utils/          # ассерты, curl, логгер, allure-конфиг
tests/
├── <сервис>/       # auth, booking, room, report, branding, message
├── e2e/            # сквозной сценарий
└── test_api_health.py
fixtures/           # фикстуры pytest
scripts/            # wait_for_services.py
.github/workflows/  # ci.yml, deploy-docs.yml
```
