# SQL Injection Demo — ASP.NET Core

![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Security](https://img.shields.io/badge/topic-security-CC2927?style=flat-square&logo=shield&logoColor=white)
![Identity](https://img.shields.io/badge/ASP.NET%20Core-Identity-512BD4?style=flat-square&logo=.net&logoColor=white)

Учебно-демонстрационный проект по **безопасности веб-приложений**: полноценное приложение с аутентификацией (ASP.NET Core Identity) и **намеренно уязвимыми эндпоинтами**, на которых показаны классические SQL-инъекции — от утечки данных до уничтожения таблицы.

> Проект демонстрационный: уязвимости созданы специально в учебных целях.

## Часть 1. Безопасная аутентификация (ASP.NET Core Identity)

В `Program.cs` настроено:

- Жёсткая парольная политика: минимум 8 символов, цифры, верхний/нижний регистр, спецсимволы
- Блокировка аккаунта: 5 неудачных попыток → lockout на 5 минут
- Хранение пользователей и ролей через EF Core + SQL Server
- Cookie-аутентификация (`/Account/Login`, `/Account/AccessDenied`)

## Часть 2. Демонстрация SQL-инъекций

Эндпоинты `Account/RedirectToUserOrder` и `Orders/search` принимают параметр без параметризации запроса. В комментариях `Program.cs` описаны примеры атак (запускать по очереди):

1. **Утечка данных** — `?userId=' OR '1'='1` возвращает чужое первое заказ из базы
2. **Массовая утечка** — тот же payload выводит все заказы
3. **Модификация данных** — `'; UPDATE Orders SET Price = 1 --` меняет цену всех заказов
4. **Уничтожение данных** — `'; DROP TABLE Orders --`

## Чему учит проект

- Почему строковая конкатенация SQL — уязвимость, а параметризованные запросы / ORM — защита
- Как выглядит атака «изнутри» и какой ущерб она наносит
- Как правильно настраивать Identity: парольные политики и lockout

## Запуск

1. Клонировать репозиторий:
   ```bash
   git clone https://github.com/ZemNyux/AspNetCoreInjection.git
   cd AspNetCoreInjection
   ```
2. Указать строку подключения к SQL Server в `appsettings.json`.
3. Запустить (в Development база инициализируется автоматически):
   ```bash
   dotnet run
   ```

## Связанные проекты

- [StoringPassword](https://github.com/ZemNyux/StoringPassword) — хеширование паролей
- [ASP.NET-Core](https://github.com/ZemNyux/ASP.NET-Core) — курс, тема 17: Vulnerabilities
