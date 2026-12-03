# Stellar Burgers · UI-автотесты на Selenium

Регрессионные UI-проверки входа и профиля на [учебном стенде Stellar Burgers](https://stellarburgers.education-services.ru/). Тесты написаны на Python с pytest, Page Object и шагами Allure.

## Покрытие

- Отображение элементов главной страницы и переход к форме входа.
- Вход с корректными данными и сообщение об ошибке при неверных данных.
- Открытие личного кабинета и выход из учётной записи.

[Реализация тех же основных сценариев на Playwright](https://github.com/ParamonovMO/stellarburgers-tests-playwright).

## Локальный запуск

Используйте Python 3.12, как в CI. Браузер — Google Chrome. Переменные `USER_EMAIL` и `USER_PASSWORD` читаются при загрузке набора. Для полного прогона укажите действующую тестовую учётную запись учебного стенда. Создайте `.env` в корне репозитория по образцу ниже.

```dotenv
USER_EMAIL=qa@example.com
USER_PASSWORD=replace_with_test_password
```

Из корня репозитория в виртуальном окружении выполните следующие команды.

```bash
python -m pip install -r requirements.txt
python -m pytest tests --alluredir=allure-results
```

Для просмотра отчёта используйте `allure serve allure-results` с установленным Allure CLI. Браузер открывается с интерфейсом при локальном запуске и в headless-режиме при `CI=true`.

## Код и CI

- [tests](tests) — сценарии главной страницы, входа и профиля.
- [pages](pages) и [locators](locators) — Page Object и локаторы.
- [conftest.py](conftest.py) и [helpers/user_data.py](helpers/user_data.py) — браузерные фикстуры, подготовка авторизации и загрузка учётных данных.
- [GitHub Actions](https://github.com/ParamonovMO/stellarburgers-tests/actions/workflows/allure-report.yml) — workflow для push и pull request в `main` и `dev`. Для полного прогона используются секреты `USER_EMAIL` и `USER_PASSWORD`. После успешного прогона workflow собирает Allure-отчёт и публикует его в `gh-pages`.
