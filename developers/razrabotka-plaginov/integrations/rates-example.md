---
description: >-
  Установите тестовый источник курсов, проверьте первую котировку и подключите
  внешний API.
---

# Источники курсов

Соберите ZIP с одной синтетической парой `XDEMO → YDEMO`, добавьте её в штатный парсер и обновите курс. После обновления в таблице останется одна строка со значением `1.25`. Этот пример работает без сети и ключей. Для проверки нужна тестовая установка с правами на управление плагинами и источниками курсов.

{% hint style="warning" %}
Оставьте тестовую пару вне рабочих направлений обмена.
{% endhint %}

## Соберите пакет <a href="#soberite-paket" id="soberite-paket"></a>

Скачайте [готовый ZIP с фиксированной котировкой](../../../.gitbook/assets/docs-demo-rates.zip) или соберите его сами. Для сборки создайте пустой каталог `demo-rates` и сохраните в нём следующий файл под именем `iex-plugin.json`.

{% code title="iex-plugin.json" lineNumbers="true" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "docs-example",
    "name": "demo-rates",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Демонстрационный источник курсов",
    "description": "Фиксированная котировка синтетической пары XDEMO / YDEMO."
  },
  "runtime": {
    "kind": "declarative",
    "config": {
      "actions": {
        "health.check": {
          "abilities": [],
          "result": {
            "status": "ok"
          }
        },
        "rates.fetch": {
          "abilities": [],
          "result": {
            "rates": [
              {
                "from": "XDEMO",
                "to": "YDEMO",
                "buy": "1.25000000"
              }
            ]
          }
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "rates.source",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": ["rates:write"]
    }
  ],
  "rateParser": {
    "discoverOnInstall": false,
    "pairs": [
      {
        "from": "XDEMO",
        "to": "YDEMO",
        "type": 0,
        "number_format": 8,
        "status": false
      }
    ]
  }
}
```
{% endcode %}

В `rateParser.pairs` описана строка, которую система импортирует при установке. `type: 0` задаёт серверный тип пары, `number_format: 8` — точность отображения, `status: false` — начальное отключённое состояние. В `rates.fetch.result.rates` задано значение для обновления этой строки. Коды `from` и `to` должны совпадать в обоих местах. `buy` — положительная цена, заданная десятичной строкой.

{% tabs %}
{% tab title="Файловый менеджер" %}
Выделите файл `iex-plugin.json` в каталоге `demo-rates` и добавьте его в ZIP. Затем откройте архив и проверьте его корень.
{% endtab %}

{% tab title="Терминал" %}
Выполните команды из каталога `demo-rates`.

```bash
zip ../demo-rates.zip iex-plugin.json
unzip -Z1 ../demo-rates.zip
```
{% endtab %}
{% endtabs %}

В списке должна быть ровно одна строка `iex-plugin.json`. Если вывод начинается с `demo-rates/`, пересоберите ZIP из файла внутри папки.

## Установите источник и опубликуйте тестовую котировку <a href="#ustanovite-istochnik-i-opublikuite-testovuyu-kotirovku" id="ustanovite-istochnik-i-opublikuite-testovuyu-kotirovku"></a>

{% stepper %}
{% step %}
#### Проверьте ZIP в панели <a href="#proverte-zip-v-paneli" id="proverte-zip-v-paneli"></a>

Откройте **Плагины → Установленные плагины → Установить**, выберите **ZIP-файл** и нажмите **Проверить пакет**. Ожидаемый результат — **Пакет можно установить**. Сверьте название **Демонстрационный источник курсов**, действие импорта одной пары и разрешение `rates:write`.
{% endstep %}

{% step %}
#### Установите и включите плагин <a href="#ustanovite-i-vklyuchite-plagin" id="ustanovite-i-vklyuchite-plagin"></a>

Подтвердите установку. Дождитесь завершения импорта в карточке плагина и нажмите **Включить**. Если доступна команда **Проверить работу**, она проверит `health.check`. Сам курс проверяется отдельным обновлением в парсере.
{% endstep %}

{% step %}
#### Включите импортированную пару <a href="#vklyuchite-importirovannuyu-paru" id="vklyuchite-importirovannuyu-paru"></a>

Перейдите в **Парсер курсов → Курсы из источников**. Выберите **Демонстрационный источник курсов** над таблицей. Включите импортированную строку **XDEMO → YDEMO**.
{% endstep %}

{% step %}
#### Выполните обновление котировки <a href="#vypolnite-obnovlenie-kotirovki" id="vypolnite-obnovlenie-kotirovki"></a>

Нажмите **Управление**, раскройте сведения этого источника и выберите **Обновить курсы**. Ожидаемый итог — **Обновлено: 1 из 1. Ошибок: 0.** Прямой курс пары — `1.25`, конечные нули зависят от формата отображения.
{% endstep %}

{% step %}
#### Повторите обновление <a href="#povtorite-obnovlenie" id="povtorite-obnovlenie"></a>

Повторите обновление. Курс должен сохраниться, количество строк — остаться равным одному.
{% endstep %}
{% endstepper %}

| Что видно в панели                        | Что проверить                                                                                                           |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Предпросмотр отклоняет ZIP                | Имя и положение `iex-plugin.json` в архиве. Сверьте ошибку поля со [структурой манифеста](../obzor/manifest.md). |
| Источник есть, но строка ещё не появилась | Состояние импорта пар в карточке плагина. Ожидание и отказ в установке имеют разные статусы.                            |
| Обновлено 0 пар                           | Включена ли строка, совпадают ли коды и их порядок в `rateParser.pairs` и в возвращённой котировке.                     |
| Обновление долго в ожидании               | Состояние фоновой операции и работу обработчика очереди на тестовой установке.                                          |

После проверки отключите пакет через [карточку установленного плагина](../release/lifecycle.md).

## Подключите данные своего провайдера <a href="#podklyuchite-dannye-svoego-provaidera" id="podklyuchite-dannye-svoego-provaidera"></a>

Сохраните тестовую пару в декларации и начните с одного запроса на обновление. Если провайдер отдаёт обратную котировку, приведите её к ориентации `from → to` с десятичной арифметикой до передачи в iEXExchanger. Чтобы использовать данные внешнего API, замените `declarative` на `remote_http` и укажите HTTPS-адрес обработчика. В декларации действий сохраните `health.check` и `rates.fetch`, уберите фиксированные `result`. После проверки подлинности вызова обработчик на `invocation.action = "rates.fetch"` возвращает, например:

{% code title="Ответ HTTPS-обработчика" %}
```json
{
  "successful": true,
  "data": {
    "rates": [
      {
        "from": "XDEMO",
        "to": "YDEMO",
        "buy": "1.25000000",
        "sell": "1.27000000"
      }
    ]
  }
}
```
{% endcode %}

Это тело ответа для [HTTPS-обработчика](../obzor/remote-example.md). `buy` используется как базовая цена, `sell` передавайте, когда провайдер действительно поставляет отдельную цену продажи. Превратите ответ поставщика в эту структуру, ограничьте время запроса и проверяйте валюты, положительность цены и свежесть данных. При тайм-ауте или при ответе без пригодных котировок возвращайте ошибку runtime с диагностическим сообщением без секретов. Проверьте, что такой сбой сохраняет последнюю успешную цену и отражается в состоянии обновления.

## Соберите PHP-парсер с локальным ответом поставщика <a href="#soberite-php-parser-s-lokalnym-otvetom-postavshika" id="soberite-php-parser-s-lokalnym-otvetom-postavshika"></a>

[Скачайте готовый ZIP с PHP-парсером](../../../.gitbook/assets/docs-demo-php-rates.zip) или соберите его из трёх файлов ниже. Парсер загружает сохранённый JSON поставщика из архива и сопоставляет поля `base`, `quote`, `bid`, `ask` с контрактом платформы. В панели можно выбрать рынок. При значении `demo-spot` одна пара `XPHP → YPHP` обновится по базовой цене `1.375`.

```
demo-php-rates/
├── iex-plugin.json
├── src/
│   └── Parser.php
└── fixtures/
    └── quotes.json
```

### Манифест `iex-plugin.json` <a href="#manifest-iex-plugin.json" id="manifest-iex-plugin.json"></a>

{% code title="iex-plugin.json" lineNumbers="true" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "docs-example",
    "name": "demo-php-rates",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Демонстрационный PHP-источник",
    "description": "Тестовая котировка из сохранённого ответа поставщика."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Parser.php",
    "config": {
      "class": "DocsExample\\PhpRates\\Parser",
      "actions": {
        "health.check": {
          "abilities": []
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "rates.source",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": ["rates:write"],
      "config_schema": [
        {
          "key": "market",
          "label": "Код рынка",
          "type": "text",
          "required": true,
          "default": "demo-spot"
        }
      ]
    }
  ],
  "rateParser": {
    "discoverOnInstall": false,
    "pairs": [
      {
        "from": "XPHP",
        "to": "YPHP",
        "type": 0,
        "number_format": 8,
        "status": false
      }
    ]
  }
}
```
{% endcode %}

`runtime.entrypoint` указывает на PHP-файл, `runtime.config.class` совпадает с полным именем класса. Для `native_php` источник реализует `rates()`, а действующий PHP SDK предоставляет интерфейс, контекст и тип результата. Поле `market` объявлено в `config_schema` и доступно парсеру в настройках возможности `rates.source`.

### Парсер `src/Parser.php` <a href="#parser-src-parser.php" id="parser-src-parser.php"></a>

{% code title="src/Parser.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\PhpRates;

use iEXPackages\PluginManager\Modules\Rates\Contracts\RateParserPluginInterface;
use iEXPackages\PluginManager\Modules\Rates\DTO\RateParserContext;
use iEXPackages\PluginManager\Modules\Rates\DTO\RateParserRuntimeRate;
use JsonException;
use RuntimeException;

/**
 * Преобразует локальный образец ответа поставщика в котировку штатного парсера.
 */
final class Parser implements RateParserPluginInterface
{
    /**
     * Читает выбранный рынок и сохраняет цены в десятичном строковом формате.
     *
     * @param RateParserContext $context
     * @return iterable<int, RateParserRuntimeRate>
     * @throws RuntimeException Если образец отсутствует или рынок не содержит котировку.
     */
    public function rates(RateParserContext $context): iterable
    {
        $market = $context->config['rates.source']['market'] ?? 'demo-spot';
        $path = $context->pluginPath('fixtures/quotes.json');

        if (! is_file($path) || ! is_readable($path)) {
            throw new RuntimeException('Файл с тестовыми котировками недоступен.');
        }

        $contents = file_get_contents($path);
        if ($contents === false) {
            throw new RuntimeException('Не удалось прочитать тестовые котировки.');
        }

        try {
            $markets = json_decode($contents, true, 16, JSON_THROW_ON_ERROR);
        } catch (JsonException $exception) {
            throw new RuntimeException('Файл с котировками содержит неверный JSON.', previous: $exception);
        }

        $quote = is_array($markets) && is_string($market) ? ($markets[$market] ?? null) : null;
        if (
            ! is_array($quote)
            || ! is_string($quote['base'] ?? null)
            || ! is_string($quote['quote'] ?? null)
            || ! is_string($quote['bid'] ?? null)
            || ! is_string($quote['ask'] ?? null)
        ) {
            throw new RuntimeException('Данные выбранного рынка не содержат ожидаемую котировку.');
        }

        yield new RateParserRuntimeRate(
            from: $quote['base'],
            to: $quote['quote'],
            buy: $quote['bid'],
            sell: $quote['ask'],
        );
    }
}
```
{% endcode %}

### Тестовый ответ поставщика `fixtures/quotes.json` <a href="#testovyi-otvet-postavshika-fixtures-quotes.json" id="testovyi-otvet-postavshika-fixtures-quotes.json"></a>

{% code title="fixtures/quotes.json" %}
```json
{
  "demo-spot": {
    "base": "XPHP",
    "quote": "YPHP",
    "bid": "1.37500000",
    "ask": "1.41000000"
  }
}
```
{% endcode %}

### Проверьте результат в панели <a href="#proverte-rezultat-v-paneli" id="proverte-rezultat-v-paneli"></a>

{% stepper %}
{% step %}
#### Упакуйте исходники <a href="#upakuite-iskhodniki" id="upakuite-iskhodniki"></a>

Если собираете пакет сами, упакуйте все три файла по указанным путям. Существующую папку `demo-php-rates` оставьте снаружи ZIP.
{% endstep %}

{% step %}
#### Проверьте PHP-пакет <a href="#proverte-php-paket" id="proverte-php-paket"></a>

Загрузите ZIP из окна установки плагина и нажмите **Проверить пакет**. Проверьте название **Демонстрационный PHP-источник**, runtime `native_php` и возможность `rates.source`.
{% endstep %}

{% step %}
#### Включите плагин и выберите рынок <a href="#vklyuchite-plagin-i-vyberite-rynok" id="vklyuchite-plagin-i-vyberite-rynok"></a>

Установите пакет. В его карточке проверьте значение **Код рынка** `demo-spot` и включите плагин.
{% endstep %}

{% step %}
#### Подтвердите расчёт котировки <a href="#podtverdite-raschyot-kotirovki" id="podtverdite-raschyot-kotirovki"></a>

В парсере курсов выберите новый источник, включите импортированную пару `XPHP → YPHP` и запустите **Обновить курсы**. Ожидаемый итог — **Обновлено: 1 из 1. Ошибок: 0.** Прямой курс — `1.375`. Повторное обновление должно сохранить одну строку.
{% endstep %}

{% step %}
#### Воспроизведите ошибку источника <a href="#vosproizvedite-oshibku-istochnika" id="vosproizvedite-oshibku-istochnika"></a>

Для проверки ошибки укажите несуществующий код рынка в настройках плагина и повторите обновление. Ожидаемый итог — **Обновлено: 0 из 1. Ошибок: 1.** В таблице сохранится последний курс. Верните `demo-spot` и убедитесь, что обновление снова проходит.
{% endstep %}
{% endstepper %}

Заменяя файл на вызов API, сохраните преобразование в `RateParserRuntimeRate` и проверку данных до возврата результата. Если поставщик предоставляет меняющийся каталог, проверьте поддержку `rateParser.discoverOnInstall` в своей установке. В этом примере `discoverOnInstall: false` и состав пар известен при сборке. [Способы исполнения и SDK](../obzor/runtime.md)

{% prompt description="Собрать и проверить плагин источника курсов" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь ZIP источника курсов для iEXExchanger. Документация: https://docs.iexexchanger.com/developers/razrabotka-plaginov/integrations/rates-example

Сначала проверь имеющиеся AGENTS.md, поддерживаемые контракты целевой установки и конфигурацию источников. Собери автономный вариант на одной синтетической паре XDEMO → YDEMO. Используй iex.plugin.v2, capability rates.source v1, право rates:write и действия health.check и rates.fetch. Объяви одну отключённую пару в rateParser.pairs и положительную десятичную строку "1.25000000" для неё в результате rates.fetch. Положи iex-plugin.json в корень ZIP.

На тестовой установке проверь ZIP через предпросмотр. Затем установи и включи пакет, включи импортированную пару и обнови её дважды. Ожидаемый итог каждого обновления: 1 обновление из 1, 0 ошибок, одна и та же строка с курсом 1.25.

Если я предоставил спецификацию внешнего API, предложи отдельный вариант адаптера. Для PHP собери полный ZIP с манифестом, классом парсера и синтетическим ответом поставщика, как в примере статьи. Проверь, как поставщик выражает направление пары, точность и время котировки. Добавь тесты на обратную пару, неверную цену, тайм-аут и отсутствие свежих данных. Не подставляй фиктивную цену при сбое и не меняй ядро обменника. Приложи файлы проекта и ZIP. Раздели наблюдаемые результаты и этапы, которые ещё нужно проверить в панели.
```
{% endprompt %}
