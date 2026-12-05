---
description: >-
  Соберите из двух файлов собственный PHP-плагин, проверьте ZIP и выведите
  показатель на рабочем столе.
---

# Виджеты рабочего стола

Установите пример и добавьте на рабочий стол виджет **Статус сервиса**. На карточке появится число **42**. Обработчик возвращает это число из PHP и работает с демонстрационными данными.

<a href="../../../.gitbook/assets/service-status.zip" class="button primary" data-icon="download">Скачать ZIP с виджетом</a>

Для проверки нужна отдельная установка с разрешённым `native_php` и работающим обработчиком очереди рабочего стола. Администратору нужны права на установку и включение пакетов. Пользователю, который добавит карточку, нужны `admin_widgets` и `admin_statistics`. Если у вас готовый ZIP, перейдите к шагам установки виджета ниже.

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

Откройте **Плагины → Установленные плагины → Установить** и выберите **ZIP-файл**.
{% endstep %}

{% step %}
### Проверьте разрешение и включите плагин <a href="#proverte-razreshenie-i-vklyuchite-plagin" id="proverte-razreshenie-i-vklyuchite-plagin"></a>

Загрузите архив, нажмите **Проверить пакет**, проверьте разрешение `workspace-widgets:provide` и подтвердите установку. Затем включите плагин.
{% endstep %}

{% step %}
### Добавьте виджет на рабочий стол <a href="#dobavte-vidzhet-na-rabochii-stol" id="dobavte-vidzhet-na-rabochii-stol"></a>

Под пользователем с правами `admin_widgets` и `admin_statistics` откройте рабочий стол. Нажмите **Настроить → Добавить виджет** и выберите **Статус сервиса**.
{% endstep %}

{% step %}
### Проверьте значение на карточке <a href="#proverte-znachenie-na-kartochke" id="proverte-znachenie-na-kartochke"></a>

Дождитесь появления числа **42**. Если карточки нет в каталоге, проверьте права пользователя и состояние плагина. Если карточка остаётся в ожидании, попросите администратора проверить планировщик и worker очереди рабочего стола. Имя очереди задаёт `admin_workspace.queue`, по умолчанию используется `analytics`.
{% endstep %}
{% endstepper %}

Чтобы заменить число, измените `value` в обработчике, увеличьте `package.version` и обновите пакет через панель. Сохраните имя пакета, `instance_key` и ключ виджета, чтобы уже добавленная карточка продолжила открываться. [Установка и обновление пакета](../release/lifecycle.md)

{% prompt description="Создать виджет рабочего стола из примера" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь виджет metric по примеру «Статус сервиса». Уточни источник и смысл
показателя. Сохрани контракт workspace.widget v1 и выведи полные файлы
iex-plugin.json и src/Plugin.php. Начни с демонстрационного числа.
Укажи расположение файлов в ZIP и порядок установки через панель.
Объясни, какие права понадобятся, когда я подключу свой источник.
```
{% endprompt %}
