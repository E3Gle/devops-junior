# Effective Mobile Web App

Простое веб-приложение, состоящее из Python-бэкенда и Nginx reverse-proxy, упакованное в Docker-контейнеры.

## Архитектура
Схема работы приложения:
`Клиент (браузер/curl) -> [Порт 80] Nginx (Reverse Proxy) -> [Внутренняя сеть Docker] Backend (Python, Порт 8080)`

1. **Nginx** принимает внешние HTTP-запросы на порт `80`.
2. **Nginx** проксирует запросы во внутреннюю Docker-сеть на сервис `backend`.
3. **Backend** (Python HTTP-сервер) обрабатывает запрос и возвращает текстовый ответ.
4. Порт бэкенда (`8080`) изолирован и недоступен извне хоста напрямую.

## Требования
- Docker
- Docker Compose

## Как запустить проект
1. Клонируйте репозиторий:
	* git clone git@gitlab.com:E3Gle/junior-devops.git
	* cd junior-devops
2. Соберите и запустите контейнеры в фоновом режиме:
	* docker-compose up -d --build

## Как проверить запущенное приложение
1. Выполните запрос curl http://localhost - сервер вернёт ответ 200 с сообщением "Hello from Effective Mobile!".
2. Попробуйте выполнить запрос к любой некорневой локации, например, curl http://localhost/api - сервер вернёт ответ 404 "Not Found".
