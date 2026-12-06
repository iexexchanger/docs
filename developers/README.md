---
description: >-
  Как выбрать точку расширения iEXExchanger, собрать первый ZIP, проверить
  плагин в панели и передать его администратору.
---

# Разработка плагинов iEXExchanger

Соберите плагин, чтобы добавить источник курсов, подключить провайдера или вывести данные на рабочем столе. Начните с проверенного учебного пакета и выполните одно действие на тестовом обменнике. Когда результат совпадёт с ожидаемым, замените учебные данные контрактом своей интеграции.

<a href="razrabotka-plaginov/integrations/rates-example.md" class="button primary" data-icon="arrow-right">Собрать первый плагин</a> <a href="../.gitbook/assets/docs-demo-rates.zip" class="button secondary" data-icon="download">Скачать учебный ZIP</a>

## Начните с одного результата <a href="#nachnite-s-odnogo-rezultata" id="nachnite-s-odnogo-rezultata"></a>

Для первого запуска нужен тестовый обменник с работающей очередью. Понадобятся права на проверку, установку и включение плагина, а также на управление источниками курсов. Если панелью управляет администратор, передайте ему ZIP и ожидаемый результат. Проверку пакета можно пройти в панели.

{% stepper %}
{% step %}
### Откройте архив <a href="#otkroite-arkhiv" id="otkroite-arkhiv"></a>

Возьмите учебный ZIP. В его корне один манифест[^1] `iex-plugin.json`. В файле задана синтетическая пара XDEMO - YDEMO и котировка `1.25`.
{% endstep %}

{% step %}
### Проверьте пакет и установите его на стенде <a href="#proverte-paket-i-ustanovite-ego-na-stende" id="proverte-paket-i-ustanovite-ego-na-stende"></a>

Откройте **«Плагины» — «Установленные плагины»**. В сценарии установки выберите «ZIP-файл» и нажмите «Проверить пакет». В предпросмотре проверьте название **Демонстрационный источник курсов** и импорт одной пары. Подтвердите установку, дождитесь завершения импорта и включите пакет.
{% endstep %}

{% step %}
### Обновите учебную котировку дважды <a href="#obnovite-uchebnuyu-kotirovku-dvazhdy" id="obnovite-uchebnuyu-kotirovku-dvazhdy"></a>

Откройте **«Парсер курсов» — «Курсы из источников»**, выберите **Демонстрационный источник курсов** и включите строку **XDEMO - YDEMO**. Нажмите **Управление**, раскройте источник и выберите **Обновить курсы**. Дождитесь результата **«Обновлено: 1 из 1. Ошибок: 0.»** и повторите обновление. В таблице этого источника должна остаться одна пара с прямым курсом `1.25`. [Проверка источника курсов](razrabotka-plaginov/integrations/rates-example.md)
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Первый пример пройден, когда после двух обновлений на стенде видна одна учебная пара с ожидаемым курсом. Перед изменением кода сохраните ZIP, который дал этот результат.
{% endhint %}

{% content-ref url="razrabotka-plaginov/release/lifecycle.md" %}
[Установка плагина](razrabotka-plaginov/release/lifecycle.md)
{% endcontent-ref %}

***

## Что вы хотите разработать? <a href="#chto-vy-khotite-razrabotat" id="chto-vy-khotite-razrabotat"></a>

Выбирайте возможность плагина по действию, которое должен вызвать обменник. Совместимые среды выполнения и требования к правам указаны в каждой инструкции.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h4><i class="fa-code">:code:</i> Основы разработки</h4></td><td>Выберите среду выполнения. Соберите манифест, укажите действие и проверьте границы доступа.</td><td><a href="razrabotka-plaginov/obzor.md">razrabotka-plaginov/obzor.md</a></td></tr><tr><td><h4><i class="fa-plug">:plug:</i> Интеграции плагинов</h4></td><td>Подключите курсы, оплату, выплаты, AML, KYC, уведомления или прокси.</td><td><a href="razrabotka-plaginov/integrations.md">razrabotka-plaginov/integrations.md</a></td></tr><tr><td><h4><i class="fa-table-cells-large">:table-cells-large:</i> Интерфейс и автоматизация</h4></td><td>Добавьте виджет или административную страницу. Подпишитесь на событие либо подключите расписание.</td><td><a href="razrabotka-plaginov/interface.md">razrabotka-plaginov/interface.md</a></td></tr><tr><td><h4><i class="fa-box-archive">:box-archive:</i> Проверка и выпуск</h4></td><td>Проверьте скачанный ZIP, завершите профильный тест и подготовьте пакет к установке.</td><td><a href="razrabotka-plaginov/release.md">razrabotka-plaginov/release.md</a></td></tr></tbody></table>

{% columns %}
{% column %}
### Если вы пишете плагин <a href="#esli-vy-pishete-plagin" id="esli-vy-pishete-plagin"></a>

Сверьте манифест с публичным контрактом. Подготовьте ZIP, тестовые значения и короткий сценарий, по которому администратор проверит результат. [Манифест плагина](razrabotka-plaginov/obzor/manifest.md)
{% endcolumn %}

{% column %}
### Если вы устанавливаете пакет <a href="#esli-vy-ustanavlivaete-paket" id="esli-vy-ustanavlivaete-paket"></a>

Посмотрите в предпросмотре, что пакет меняет, какие права запрашивает и применимы ли указанные требования. Проверьте одно профильное действие на стенде. [Тестирование и диагностика](razrabotka-plaginov/release/testing.md)
{% endcolumn %}
{% endcolumns %}

***

## Рабочие примеры <a href="#rabochie-primery" id="rabochie-primery"></a>

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Мерчанты и выплаты</strong></td><td>Выдайте реквизиты и проверьте оплату. Для выплаты отдельно проверьте исход одной тестовой попытки.</td><td><a href="razrabotka-plaginov/integrations/payment-integrations.md">razrabotka-plaginov/integrations/payment-integrations.md</a></td></tr><tr><td><strong>Виджет рабочего стола</strong></td><td>Добейтесь, чтобы в рабочем столе появилась карточка с показателем из PHP-обработчика.</td><td><a href="razrabotka-plaginov/interface/workspace-widget.md">razrabotka-plaginov/interface/workspace-widget.md</a></td></tr><tr><td><strong>Внешний HTTPS-обработчик</strong></td><td>Запустите обработчик на тестовом адресе и проверьте вызов <code>health.check</code> из обменника.</td><td><a href="razrabotka-plaginov/obzor/remote-example.md">razrabotka-plaginov/obzor/remote-example.md</a></td></tr></tbody></table>

[^1]: Манифест описывает содержимое ZIP и объявляет действия, которые обменник может вызвать у плагина.
