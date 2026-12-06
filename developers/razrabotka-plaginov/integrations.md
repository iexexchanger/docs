---
description: >-
  Готовые примеры плагинов для курсов, платежей, AML, KYC, уведомлений, прокси и
  собственных интеграций iEXExchanger.
---

# Интеграции плагинов

Начните с операции, которую должен выполнять плагин. Например, для чтения котировки нужен источник курсов, для выдачи реквизитов клиенту — мерчант, для перевода денег клиенту — подключение выплат. На странице выбранного сценария есть рабочий контракт, исходники и проверка результата на стенде.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Источники курсов</strong></td><td>Импортируйте тестовую пару и получите котировку.</td><td><a href="integrations/rates-example.md">integrations/rates-example.md</a></td></tr><tr><td><strong>Мерчанты и выплаты</strong></td><td>Выдайте реквизиты, проверьте оплату или отправьте выплату через тестовый аккаунт.</td><td><a href="integrations/payment-integrations.md">integrations/payment-integrations.md</a></td></tr><tr><td><strong>AML-провайдеры</strong></td><td>Получите результат проверки тестового адреса или транзакции.</td><td><a href="integrations/aml-providers.md">integrations/aml-providers.md</a></td></tr><tr><td><strong>KYC-провайдеры</strong></td><td>Создайте проверку личности на стенде и прочитайте её итог.</td><td><a href="integrations/kyc-providers.md">integrations/kyc-providers.md</a></td></tr><tr><td><strong>Каналы уведомлений</strong></td><td>Проверьте подключение и доставку сообщения на тестовых данных.</td><td><a href="integrations/notification-providers.md">integrations/notification-providers.md</a></td></tr><tr><td><strong>Прокси-провайдеры</strong></td><td>Проверьте выбор провайдера на отдельной установке с оператором.</td><td><a href="integrations/proxy-providers.md">integrations/proxy-providers.md</a></td></tr><tr><td><strong>Универсальные интеграции</strong></td><td>Вызовите собственное действие из согласованного потребителя или по расписанию.</td><td><a href="integrations/capabilities.md">integrations/capabilities.md</a></td></tr></tbody></table>

## Подготовьте первую проверку <a href="#podgotovte-pervuyu-proverku" id="podgotovte-pervuyu-proverku"></a>

{% columns %}
{% column width="50%" %}
### Автор плагина <a href="#avtor-plagina" id="avtor-plagina"></a>

Выберите capability и зафиксируйте действие, входные поля и результат. Соберите учебный ZIP, затем внесите одно изменение и повторите проверку. [Структура манифеста](obzor/manifest.md)
{% endcolumn %}

{% column %}
### Администратор стенда <a href="#administrator-stenda" id="administrator-stenda"></a>

Проверьте пакет в панели, включите его и назначьте тестовому источнику, валюте или событию по руководству. Если прав на установку нет, передайте администратору ZIP и ожидаемый результат. [Установка и управление плагином](release/lifecycle.md)
{% endcolumn %}
{% endcolumns %}

{% hint style="info" %}
Кнопка **«Проверить работу»** проверяет целостность пакета и запускает проверку возможностей. Если у возможности объявлен `health.check`, результат встроенной проверки зависит от ответа этого действия. Для проверки интеграции выполните рабочее действие отдельно. Например, запросите одну котировку, откройте тестовый счёт или отправьте уведомление на тестовый адрес.
{% endhint %}

***

## Плагин для нескольких операций <a href="#plagin-dlya-neskolkikh-operacii" id="plagin-dlya-neskolkikh-operacii"></a>

Укажите все нужные возможности в одном манифесте. У мерчанта и выплат собственные действия и настройки, даже когда код обоих сценариев лежит в одном ZIP. Каждый ключ capability можно объявить один раз в манифесте. Проверьте список возможностей и разрешений в предпросмотре ZIP.

{% content-ref url="obzor.md" %}
[Справочник возможностей](obzor.md)
{% endcontent-ref %}
