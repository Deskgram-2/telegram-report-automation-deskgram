# Автоматизация жалоб в Telegram через Deskgram 2

Модуль отправки жалоб в Deskgram 2 помогает строить сценарии репортинга, выбирать причины, подключать AI-слой для текста, распределять нагрузку по аккаунтам и держать весь процесс под контролем через статистику и логи.

[Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation) · [Сайт](https://deskgram2.com/) · [Telegram-бот](https://t.me/DG2welcomebot) · [Web preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=ru)

## Интерактивный Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Freporter&lang=ru)

Попробовать модуль в браузере: [Открыть веб-превью](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Freporter&lang=ru)

Так можно заранее посмотреть причины жалоб, AI-блок и распределение по аккаунтам до реального запуска сценария.

## Скриншоты

![Основной экран](assets/screenshots/reporter__main__ru.png)

![Блок причин](assets/screenshots/reporter__reason-section__ru.png)

![AI-секция](assets/screenshots/reporter__ai-section__ru.png)

![Аккаунты](assets/screenshots/reporter__accounts__ru.png)

## Кратко о модуле

| Параметр | Что внутри |
|---|---|
| Основная задача | Автоматизация сценариев отправки жалоб в Telegram |
| Важные блоки | Причины, AI-секция, дополнительные опции, аккаунты, логи |
| Полезен для | Операционных процессов, массового исполнения сценариев, системной работы с потоками |
| Связанные модули | Панель аккаунтов, Прокси, Диспетчер задач, Настройки |

## Что умеет модуль

- выбирать типы и причины жалоб;
- подключать AI-генерацию текста внутри процесса;
- распределять исполнение по аккаунтам;
- контролировать задержки, ограничения и статистику;
- встраиваться в общую операционную панель Deskgram 2.

## Быстрый старт

1. Выберите тип сценария и нужные причины.
2. Настройте AI-блок и дополнительные параметры.
3. Подключите аккаунты и ограничения.
4. Запустите сценарий и отслеживайте статистику в логах.
5. При необходимости вынесите процесс в общую очередь задач.

## Смежные репозитории

- [Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation)
- [Панель аккаунтов](https://github.com/Deskgram-2/telegram-account-manager-deskgram)
- [Прокси-менеджер](https://github.com/Deskgram-2/telegram-proxy-manager-deskgram)
- [Диспетчер задач](https://github.com/Deskgram-2/telegram-task-manager-deskgram)
- [Настройки автоматизации](https://github.com/Deskgram-2/telegram-automation-settings-deskgram)

## FAQ

### Можно ли сначала посмотреть интерфейс до запуска?

Да. В веб-превью уже видны причины жалоб, AI-секция и блок подключения аккаунтов.

### Это отдельный operational-маршрут или часть других модулей?

Это отдельный маршрут с собственными настройками, логикой исполнения и операционным смыслом.
