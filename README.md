# Автотесты для сервиса оформления заказов

[![Java CI with Gradle](https://github.com/orderservicetest/order-service-tests/actions/workflows/gradle.yml/badge.svg)](https://github.com/orderservicetest/order-service-tests/actions/workflows/gradle.yml)

## Описание

Проект с автотестами для тестирования веб-интерфейса сервиса оформления заказов (app-order.jar).

## Технологии

- Java 11
- JUnit 5
- Selenium WebDriver
- WebDriver Manager
- Gradle
- GitHub Actions

## Запуск тестов

### Локальный запуск

1. Запустите SUT:
```bash
java -jar artifacts/app-order.jar