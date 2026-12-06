---
description: >-
  Соберите из двух файлов собственный PHP-плагин, проверьте ZIP и выведите
  показатель на рабочем столе.
---

# Виджеты рабочего стола

Добавьте на рабочий стол виджет **Статус сервиса**. Пакет регистрирует карточку типа `metric`, а PHP-обработчик возвращает для неё число **42**. После установки вы проверите карточку под ролью оператора и увидите, какие параметры можно изменить для своего показателя.

<a href="../../../.gitbook/assets/service-status.zip" class="button primary" data-icon="download">Скачать ZIP с виджетом</a>

## Что понадобится <a href="#chto-ponadobitsya" id="chto-ponadobitsya"></a>

| Кто или что                           | Условие                                                                                                             |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Тестовая установка                    | Разрешён runtime `native_php`, worker принимает задания очереди рабочего стола. По умолчанию это `analytics`.       |
| Администратор, устанавливающий пример | Право `admin_plugin_install`. Через одну учётную запись с этим правом можно проверить, установить и включить пакет. |
| Пользователь рабочего стола           | Право `admin_widgets` на работу с виджетами и `admin_statistics` для карточки **Статус сервиса**.                   |
| Плагин                                | Разрешение `workspace-widgets:provide` для регистрации и обработчика карточки.                                      |

{% hint style="info" %}
Для проверки готового ZIP перейдите к разделу [Установите и откройте виджет](#ustanovite-i-otkroite-vidzhet). Все шаги установки и приёмки доступны в панели управления.
{% endhint %}

***

## Файлы плагина <a href="#faily-plagina" id="faily-plagina"></a>

```
service-status/
├── iex-plugin.json
└── src/
    └── Plugin.php
```

## Создайте манифест <a href="#sozdaite-manifest" id="sozdaite-manifest"></a>

Создайте `iex-plugin.json` в корне проекта. Манифест регистрирует одну возможность `workspace.widget`, один виджет типа `metric` и его права. Имя PHP-класса в строке JSON содержит двойные обратные косые черты. [Исходник манифеста](../../../.gitbook/assets/service-status-manifest.json)

{% code title="iex-plugin.json" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "example",
    "name": "service-status",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Статус сервиса",
    "description": "Пример виджета с фиксированным значением."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Example\\ServiceStatus\\Plugin",
      "actions": {
        "health.check": {
          "abilities": []
        },
        "workspace.widget.data": {
          "abilities": [
            "workspace-widgets:provide"
          ]
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "workspace.widget",
      "api_version": "v1",
      "instance_key": "widgets",
      "permissions": [
        "workspace-widgets:provide"
      ],
      "config": {
        "widgets": [
          {
            "key": "service-status",
            "title": "Статус сервиса",
            "description": "Демонстрационный показатель.",
            "version": 1,
            "renderer": "metric",
            "permissions": [
              "admin_statistics"
            ],
            "size": {
              "width": 2,
              "height": 3
            }
          }
        ]
      }
    }
  ]
}
```
{% endcode %}

### Как манифест связывает карточку с обработчиком <a href="#kak-manifest-svyazyvaet-kartochku-s-obrabotchikom" id="kak-manifest-svyazyvaet-kartochku-s-obrabotchikom"></a>

| Поле                                                  | Значение примера                                  | Что указать для своей карточки                                                                                  |
| ----------------------------------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `package.namespace` и `package.name`                  | `example/service-status`                          | Уникальное имя пакета. Сохраняйте его при обновлениях.                                                          |
| `runtime.entrypoint` и `runtime.config.class`         | `src/Plugin.php` и `Example\ServiceStatus\Plugin` | Относительный путь от корня ZIP и полное имя PHP-класса. Оба значения должны совпасть с исходным файлом.        |
| `key`, `api_version`, `instance_key` в `capabilities` | `workspace.widget`, `v1`, `widgets`               | Первые два поля выбирают контракт. `instance_key` отличает экземпляр этого расширения внутри пакета.            |
| `widgets[].key`                                       | `service-status`                                  | Стабильный ключ карточки. Хост передаёт его обработчику в `payload.widget`.                                     |
| `widgets[].title` и `description`                     | **Статус сервиса** и описание                     | Заголовок и текст для каталога виджетов.                                                                        |
| `widgets[].version`, `renderer`, `size`               | `1`, `metric`, `2×3`                              | Версия объявления, тип представления и размеры в ячейках рабочего стола.                                        |
| `widgets[].permissions`                               | `admin_statistics`                                | Право пользователя, которому показывается карточка.                                                             |
| `widgets[].cache` и `refresh_after`                   | Пример использует настройки хоста.                | Кеш включён по умолчанию. Необязательный `refresh_after` задаёт интервал обновления в секундах от 60 до 86 400. |

Возможность запрашивает `workspace-widgets:provide` в `capabilities[].permissions`. Укажите то же разрешение в `runtime.config.actions["workspace.widget.data"].abilities`, чтобы действие выполнялось в разрешённом контексте. Общие поля `schema`, `package` и `metadata` разобраны в [справочнике по манифесту](../obzor/manifest.md).

## Добавьте PHP-обработчик <a href="#dobavte-php-obrabotchik" id="dobavte-php-obrabotchik"></a>

В той же папке создайте `src/Plugin.php`. Хост передаёт ключ виджета в `payload.widget`. Обработчик возвращает поле `value`, а состояние и время обновления добавляет сам рабочий стол. [Исходник PHP для сохранения как Plugin.php](../../../.gitbook/assets/service-status-Plugin.php.txt)

{% code title="src/Plugin.php" %}
```php
<?php

declare(strict_types=1);

namespace Example\ServiceStatus;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Возвращает фиксированный показатель для учебного рабочего стола. */
final class Plugin implements NativePluginCapabilityInterface
{
    /**
     * Поддерживает проверку состояния и загрузку данных одного виджета.
     *
     * @param PluginInvocation $invocation
     * @return PluginInvocationResult
     */
    public function invoke(PluginInvocation $invocation): PluginInvocationResult
    {
        if ($invocation->action === 'health.check') {
            return new PluginInvocationResult(true, ['healthy' => true]);
        }

        if ($invocation->action === 'workspace.widget.data'
            && ($invocation->payload['widget'] ?? null) === 'service-status') {
            return new PluginInvocationResult(true, ['value' => '42']);
        }

        return new PluginInvocationResult(
            false,
            errorCode: 'unsupported_request',
            errorMessage: 'Проверьте действие и ключ виджета.',
        );
    }
}
```
{% endcode %}

### Как проверить форму результата <a href="#kak-proverit-formu-rezultata" id="kak-proverit-formu-rezultata"></a>

| Действие                                | Вход                                      | Ожидаемая структура результата |
| --------------------------------------- | ----------------------------------------- | ------------------------------ |
| `health.check`                          | Пустой payload подходит для примера.      | `{"healthy":true}`             |
| `workspace.widget.data`                 | Поле `widget` равно `service-status`.     | `{"value":"42"}`               |
| `workspace.widget.data` с другим ключом | Поле `widget` отсутствует или отличается. | Ошибка `unsupported_request`.  |

Сохраните `value` в результате успешного вызова. Для следующего теста достаточно вернуть строку `"43"` и проверить, что после обновления и пересчёта та же карточка показывает **43**.

***

## Соберите ZIP <a href="#soberite-zip" id="soberite-zip"></a>

{% tabs %}
{% tab title="Файловый менеджер" %}
Выделите `iex-plugin.json` и папку `src` и сожмите их в ZIP средствами файлового менеджера. Откройте архив и проверьте, что `iex-plugin.json` лежит на верхнем уровне, а PHP-файл — по пути `src/Plugin.php`.
{% endtab %}

{% tab title="Терминал" %}
Выполните из каталога проекта.

{% code title="Сборка и проверка ZIP" %}
```bash
zip -X ../service-status.zip iex-plugin.json src/Plugin.php
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Установите и откройте виджет <a href="#ustanovite-i-otkroite-vidzhet" id="ustanovite-i-otkroite-vidzhet"></a>

{% stepper %}
{% step %}
### Загрузите архив <a href="#zagruzite-arkhiv" id="zagruzite-arkhiv"></a>

Откройте **«Плагины» — «Установленные плагины» — «Установить»** и выберите **ZIP-файл**.
{% endstep %}

{% step %}
### Проверьте разрешение и включите плагин <a href="#proverte-razreshenie-i-vklyuchite-plagin" id="proverte-razreshenie-i-vklyuchite-plagin"></a>

Загрузите архив, нажмите **Проверить пакет**, проверьте разрешение `workspace-widgets:provide` и подтвердите установку. Затем включите плагин.
{% endstep %}

{% step %}
### Добавьте виджет на рабочий стол <a href="#dobavte-vidzhet-na-rabochii-stol" id="dobavte-vidzhet-na-rabochii-stol"></a>

Под пользователем с правами `admin_widgets` и `admin_statistics` откройте рабочий стол. Нажмите **«Настроить» — «Добавить виджет»** и выберите **Статус сервиса**.
{% endstep %}

{% step %}
### Проверьте значение на карточке <a href="#proverte-znachenie-na-kartochke" id="proverte-znachenie-na-kartochke"></a>

Дождитесь появления числа **42**. Карточка получает значение из подготовленного снимка[^1]. Если показан статус ожидания, перейдите к диагностике после шагов.
{% endstep %}
{% endstepper %}

## Проверьте доступ и обновление <a href="#proverte-dostup-i-obnovlenie" id="proverte-dostup-i-obnovlenie"></a>

* [ ] Под ролью с `admin_widgets` и `admin_statistics` виджет есть в каталоге и показывает **42**.
* [ ] Под ролью с `admin_widgets` без `admin_statistics` карточка недоступна в каталоге.
* [ ] После тестового обновления карточка показывает **43** под разрешённой ролью.

Для обновления замените `value` на строку `"43"`, увеличьте `package.version`, соберите ZIP и обновите установленный пакет через панель. Оставьте прежними `package.namespace`, `package.name`, `instance_key` и ключ виджета. Тогда рабочий стол продолжит использовать прежнюю карточку.

{% content-ref url="../release/lifecycle.md" %}
[Установка и обновление пакета](../release/lifecycle.md)
{% endcontent-ref %}

<details>

<summary>Где искать причину, если карточка не появилась или показывает старое число</summary>

| Что видно                                          | Что проверить                                                                                              |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Виджет отсутствует в каталоге у всех пользователей | Активен ли плагин, выдано ли `workspace-widgets:provide`, совпадают ли capability и действие с манифестом. |
| Виджет отсутствует у одного пользователя           | Права `admin_widgets` и `admin_statistics` его роли.                                                       |
| Карточка долго показывает ожидание                 | Попросите администратора проверить очередь `admin_workspace.queue` и выполнение заданий на сервере.        |
| После обновления отображается **42**               | Убедитесь, что активен новый релиз с возвращаемым `"43"`, а worker построил новый снимок.                  |

</details>

***

{% prompt description="Подготовить виджет с контрольным показателем" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь виджет metric для [показатель] по примеру
https://docs.iexexchanger.com/developers/razrabotka-plaginov/interface/workspace-widget.
Сначала уточни единицу измерения, источник, требуемую свежесть, роли пользователя
и разрешённый runtime на тестовой установке. Покажи готовые iex-plugin.json
и src/Plugin.php. Для первой проверки верни фиксированное значение и ошибку на
неизвестный ключ виджета. Дай структуру ZIP и проверку в панели с двумя ролями.
Отдельно объясни, какие разрешения добавить при подключении моего источника.
Используй демонстрационные данные и укажи, какую часть проверки ты выполнил.
```
{% endprompt %}

[^1]: Снимок хранит подготовленное значение, которое рабочий стол показывает до следующего пересчёта. Открытие каталога виджетов само по себе не вызывает PHP-обработчик данных.
