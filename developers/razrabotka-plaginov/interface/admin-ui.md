---
description: >-
  Создайте страницу плагина в панели управления с помощью ui.admin, JSON-блоков
  и локализованного меню.
---

# Административные страницы

Установите пример, чтобы добавить в меню **Плагины → Демонстрация → Состояние**. Страница покажет уведомление и надпись **Демонстрационные данные доступны**. Для примера достаточно одного `iex-plugin.json` в корне ZIP.

<a href="../../../.gitbook/assets/admin-status-demo.zip" class="button primary" data-icon="download">Скачать ZIP с административной страницей</a>

Подготовьте тестовую установку и две учётные записи. Первая должна позволять устанавливать, включать и выполнять плагины. Второй выдайте только право просмотра плагинов, чтобы проверить доступ к странице без запуска обработчика. [Установка и права](../release/lifecycle.md)

## Создайте манифест страницы <a href="#sozdaite-manifest-stranicy" id="sozdaite-manifest-stranicy"></a>

Сохраните манифест как `iex-plugin.json` в пустом каталоге. Блок уведомления описан в `blocks`, а показатель читает поле `status` из результата `demo.status.load`. [Исходник манифеста](../../../.gitbook/assets/admin-status-demo-manifest.json)

{% code title="iex-plugin.json" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "client-demo",
    "name": "admin-status-demo",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Демонстрационная страница",
    "description": "Проверка административной страницы только для чтения."
  },
  "runtime": {
    "kind": "declarative",
    "config": {
      "actions": {
        "health.check": {
          "abilities": [],
          "result": { "healthy": true }
        },
        "demo.status.load": {
          "abilities": [],
          "result": { "status": "Демонстрационные данные доступны" }
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "ui.admin",
      "api_version": "v1",
      "instance_key": "admin",
      "permissions": ["admin-ui:contribute"],
      "config": {
        "views": [
          {
            "id": "status",
            "title": "Состояние интеграции",
            "translations": {
              "en": { "title": "Integration status" }
            },
            "layout": "dashboard",
            "load_action": "demo.status.load",
            "refresh_seconds": 0,
            "blocks": [
              {
                "id": "demo-notice",
                "type": "alert",
                "variant": "info",
                "text": "Страница использует демонстрационные данные."
              },
              {
                "id": "demo-state",
                "type": "stat",
                "title": "Состояние",
                "data_key": "status"
              }
            ]
          }
        ]
      }
    }
  ],
  "adminNavigation": {
    "version": 1,
    "contributions": [
      {
        "kind": "category",
        "id": "admin-status-demo-category",
        "tab": "plugins",
        "order": 100,
        "definition": {
          "id": "admin-status-demo",
          "name": { "ru": "Демонстрация", "en": "Demo" },
          "icon": "puzzle",
          "children": [
            {
              "id": "admin-status-demo-page",
              "name": { "ru": "Состояние", "en": "Status" },
              "permission": "admin_plugin_view|admin_plugin_install",
              "link": "/iexadmin/plugins/extensions/external/admin-status-demo/admin/status"
            }
          ]
        }
      }
    ]
  }
}
```
{% endcode %}

## Установите и проверьте страницу <a href="#ustanovite-i-proverte-stranicu" id="ustanovite-i-proverte-stranicu"></a>

{% stepper %}
{% step %}
### Подготовьте ZIP с манифестом <a href="#podgotovte-zip-s-manifestom" id="podgotovte-zip-s-manifestom"></a>

Если вы внесли изменения, сожмите `iex-plugin.json` в ZIP средствами файлового менеджера. Манифест должен находиться в корне архива.
{% endstep %}

{% step %}
### Проверьте пакет и включите плагин <a href="#proverte-paket-i-vklyuchite-plagin" id="proverte-paket-i-vklyuchite-plagin"></a>

Откройте **Плагины → Установленные плагины → Установить**, выберите **ZIP-файл**, загрузите архив и нажмите **Проверить пакет**. Проверьте разрешение `admin-ui:contribute`, подтвердите установку и включите плагин.
{% endstep %}

{% step %}
### Проверьте загрузку показателя <a href="#proverte-zagruzku-pokazatelya" id="proverte-zagruzku-pokazatelya"></a>

Откройте **Плагины → Демонстрация → Состояние** под первой учётной записью. Проверьте уведомление и показатель **Демонстрационные данные доступны**.
{% endstep %}

{% step %}
### Проверьте доступ для роли просмотра <a href="#proverte-dostup-dlya-roli-prosmotra" id="proverte-dostup-dlya-roli-prosmotra"></a>

Откройте ту же страницу под учётной записью с правом просмотра. Проверьте, что уведомление из схемы видно без запуска загрузки динамического показателя.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Если пункта нет в меню, проверьте состояние плагина и право просмотра. Если уведомление видно, а показатель пуст, проверьте право запуска, настройку чувствительных операций и совпадение `load_action` с зарегистрированным действием.
{% endhint %}

## Структура экрана и обработчик <a href="#struktura-ekrana-i-obrabotchik" id="struktura-ekrana-i-obrabotchik"></a>

Для демонстрации используется `declarative`. Для динамических данных `ui.admin` также поддерживает `remote_http` и `native_php`.

В `config.views` одной capability `ui.admin` можно объявить до 30 страниц, до 50 блоков на страницу. Поддерживаются `stat`, `text`, `alert`, `table`, `form` и `actions`. Для страницы допустимы макеты `dashboard`, `form`, `table` и `detail`. Клиентский ZIP использует эти представления без пересборки Vue. Собственные компоненты панели требуют изменений в поставке фронтенда.

Объявите каждое используемое действие в `runtime.config.actions`. Для `remote_http` и `native_php` обработчик загрузки получает `view_id` и `parameters`, а обработчик формы или кнопки — `view_id` и `input`. Данные успешного результата должны содержать ключи `data_key`, заданные в схеме блоков.

`refresh_seconds: 0` отключает периодический опрос. Положительный интервал ограничен снизу настройкой сервера, минимум 60 секунд, и сверху 3600 секундами. Хост может переиспользовать результат параллельных чтений с одинаковыми параметрами. Выносите изменения данных в отдельные действия, а загрузку страницы оставляйте операцией чтения.

## Меню и локализация <a href="#menyu-i-lokalizaciya" id="menyu-i-lokalizaciya"></a>

Корневой объект `adminNavigation` версии `1` описывает вклады в меню. `category` создаёт категорию, `menu` добавляет пункт в категорию по `categoryId`, `node` добавляет дочерний пункт по `parentId`. Ссылка ведёт на собственную страницу расширения в форме `/iexadmin/plugins/extensions/<тип>/<имя-пакета>/<instance_key>/<view_id>`. Для примера только с `ui.admin` тип — `external`. При установке система привязывает объявленную ссылку к фактическому slug пакета.

Для пунктов меню используйте локализованный объект `name`, для подписей страницы и блоков — `translations` по языкам. В базовых `title`, `text` и `label` оставляйте исходный текст. Сохраняйте стабильными технические идентификаторы: ключи capability и действий, `instance_key`, идентификаторы страниц, блоков и пунктов меню.

## Права просмотра и запуска <a href="#prava-prosmotra-i-zapuska" id="prava-prosmotra-i-zapuska"></a>

| Операция                                         | Право в панели                                                                                    |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Просмотр схемы страницы без вызова обработчика   | `admin_plugin_view` или `admin_plugin_install`                                                    |
| Загрузка данных, отправка формы, действие кнопки | `admin_plugin_execute` или `admin_plugin_install`, с применением настроек чувствительных операций |

`admin-ui:contribute` относится к разрешениям плагина, а `admin_plugin_view` и `admin_plugin_execute` — к роли администратора. Для простого экрана достаточно `admin-ui:contribute`. Доступ к хранилищу, секретам или данным обменника оформляйте отдельно для нужного действия. Связь между правом capability, scope и ability описана в [руководстве по runtime](../obzor/runtime.md).

{% prompt description="Создать страницу плагина в панели управления" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Добавь в мой пакет административную страницу только для чтения.
Сначала проверь существующий runtime и совместимость с ui.admin v1. Опиши экран
в config.views, локализуй отображаемые подписи и свяжи пункт adminNavigation
с собственной страницей пакета. Проверь, что права просмотра и запуска
разделены. Для проверки используй тестовые данные и отдельную установку.
Верни манифест, состав ZIP, порядок проверки в панели и ожидаемый результат для обеих
ролей. Если проверку в панели провести нельзя, напиши, что удалось проверить.
```
{% endprompt %}
