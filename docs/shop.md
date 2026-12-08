# shop

<!-- Шаблон для docs/shop.md (ДЗ 2). Скопіюйте: cp lessons/02-git/shop.template.md docs/shop.md
     і замініть усе в кутових дужках <…>. Усе потрібне — у конспекті заняття 1, слайди про shop.
     Перевірка: make check HW=02. -->

Наскрізний застосунок курсу «DevOps Engineer with AI». Поки що shop — лише опис і структура репозиторію;
кодом він стане на занятті 8.

## Що це

Принимает и проксироует запросы , отдает продукты из базы или мокает если бд не подключена

## Компоненти

| Компонент | Що це | Порт | Що вміє |
|---|---|---|---|
| web | nginx | 80 |  віддає статичну сторінку і проксіює запити /api/ на api:8000 |
| api | Python | 8000 |  /api/health , /api/products , /version |
| Postgres | з блоку Kubernetes | 5432 | api підключається через змінну DATABASE_URL |

## Як іде запит

віддає статичну сторінку і проксіює запити /api/ на api:8000


## Що з'явиться далі

shop стає кодом: Dockerfile для web і api, docker compose, реєстр
10–14 shop у Kubernetes на minikube: Deployment, Service, конфігурація, Helm
15–26 shop в AWS: EC2, Terraform, EKS, Flux, CI/CD одним комітом
