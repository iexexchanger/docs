---
description: >-
  Готовые примеры плагинов для курсов, платежей, AML, KYC, уведомлений, прокси и
  собственных интеграций iEXExchanger.
---

# Интеграции плагинов

Начинайте с процесса, в котором обменник должен обратиться к вашему коду. От него зависят действия обработчика, настройки в панели и формат данных.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Источники курсов</strong></td><td>Импортируйте тестовую пару и получите котировку.</td><td><a href="./integrations/rates-example.md">Источники курсов</a></td></tr><tr><td><strong>Мерчанты и выплаты</strong></td><td>Выдайте реквизиты, проверьте оплату или отправьте выплату через тестовый аккаунт.</td><td><a href="./integrations/payment-integrations.md">Мерчанты и выплаты</a></td></tr><tr><td><strong>AML-провайдеры</strong></td><td>Получите результат проверки тестового адреса или транзакции.</td><td><a href="./integrations/aml-providers.md">AML-провайдеры</a></td></tr><tr><td><strong>KYC-провайдеры</strong></td><td>Создайте проверку личности на стенде и прочитайте её итог.</td><td><a href="./integrations/kyc-providers.md">KYC-провайдеры</a></td></tr><tr><td><strong>Каналы уведомлений</strong></td><td>Проверьте подключение и доставку сообщения на тестовых данных.</td><td><a href="./integrations/notification-providers.md">Каналы уведомлений</a></td></tr><tr><td><strong>Прокси-провайдеры</strong></td><td>Проверьте выбор провайдера на отдельной установке с оператором.</td><td><a href="./integrations/proxy-providers.md">Прокси-провайдеры</a></td></tr><tr><td><strong>Универсальные интеграции</strong></td><td>Вызовите собственное действие из согласованного потребителя или по расписанию.</td><td><a href="./integrations/capabilities.md">Универсальные интеграции</a></td></tr></tbody></table>

Если одна интеграция обслуживает несколько процессов, один ZIP может объявить несколько совместимых возможностей. Одинаковый ключ capability в одном манифесте объявляют один раз. [Манифест плагина](./obzor/manifest.md)

{% prompt description="Найти контракт для своей интеграции" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Мой сервис должен [описать операцию]. По документации iEXExchanger
выбери capability, действие обработчика и формат ответа. Назови пример,
который можно собрать до подключения поставщика. Для каждого поля,
которое нужно изменить, укажи источник значения и проверку на стенде.
```
{% endprompt %}
