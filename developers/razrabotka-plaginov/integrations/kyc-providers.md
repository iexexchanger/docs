---
description: >-
  Подключите учебный KYC-сервис и проследите одну попытку от выдачи до
  отрицательного решения без передачи документов.
---

# KYC-провайдеры

Подключите учебный KYC-плагин и пройдите одну проверку от выдачи до отрицательного решения. При выдаче адаптер вернёт `pending`. Чтение статуса той же попытки покажет `RED`, а личность тестового клиента останется неподтверждённой.

## Перед началом <a href="#pered-nachalom" id="pered-nachalom"></a>

{% include "../../../.gitbook/includes/provider-test-boundary.md" %}

Подготовьте тестовый обменник и вымышленного пользователя без подтверждённой верификации. Нужен администратор с доступом к установке плагинов, списку KYC-сервисов и настройке выбранного сценария верификации. Для проверки результата нужен доступ к журналу KYC. Все этапы доступны через панель и клиентский сайт.

{% hint style="warning" %}
Используйте вымышленного пользователя и синтетические данные. Учебному пакету достаточно внутреннего идентификатора пользователя. Документы и внешнее KYC-приложение ему не требуются.
{% endhint %}

## Попробуйте в панели <a href="#poprobuite-v-paneli" id="poprobuite-v-paneli"></a>

{% stepper %}
{% step %}
#### Установите учебный пакет <a href="#ustanovite-uchebnyi-paket" id="ustanovite-uchebnyi-paket"></a>

{% file src="../../../.gitbook/assets/kyc-demo.zip" %}
Учебный KYC-провайдер для проверки отказа
{% endfile %}

Откройте **«Плагины» — «Установленные плагины»**. Нажмите **«Установить»**, выберите архив и откройте предпросмотр. Сверьте название **«Учебный KYC»**, `compliance.kyc`, среду `native_php` и разрешение `kyc:verify`. Подтвердите установку и включите пакет.
{% endstep %}

{% step %}
#### Назначьте сервис сценарию <a href="#naznachte-servis-scenariyu" id="naznachte-servis-scenariyu"></a>

Откройте **«Утилиты» — «KYC сервисы»**, создайте активный сервис с провайдером `demo-kyc-guide`. В **«Верификация» — «Верификация личности» — «Настройки»** на отдельном стенде включите глобальное правило для проверки личности (`identity`) с активным сервисом. Убедитесь, что для тестового пользователя выбирается именно учебный сервис. Без активного глобального правила клиентский сайт возвращает `disabled`. Для пакета не нужны ключ, документы или отдельное приложение провайдера.
{% endstep %}

{% step %}
#### Проведите проверку тестового клиента <a href="#provedite-proverku-testovogo-klienta" id="provedite-proverku-testovogo-klienta"></a>

Войдите под тестовым пользователем и откройте в личном кабинете верификацию личности. Запрос клиентского API `GET /client-api/v1/account/identity-verification` запускает выдачу и возвращает `kyc.status = pending`. Для отдельного чтения статуса используйте `GET /client-api/v1/account/identity-verification/status` в той же авторизованной сессии. Ожидайте `status = completed`, `result.answer = RED` и `is_verified = 0`. Клиент остаётся без подтверждения личности. Сверьте события выдачи и чтения в **«Журнал событий» — «KYC логи»**.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
В журнале есть выдача и чтение статуса одной попытки. Завершённый ответ содержит `RED`, подтверждение личности у тестового пользователя отсутствует.
{% endhint %}

***

## Выдача, идентификатор и решение <a href="#vydacha-identifikator-i-reshenie" id="vydacha-identifikator-i-reshenie"></a>

| Действие     | Что делает пример                                                                                                     | Что должен делать рабочий провайдер                                                                              |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `kyc.issue`  | Вычисляет учебный `external_id` из идентификаторов пользователя, сервиса и назначения проверки. Возвращает `pending`. | Создать попытку один раз, сохранить идентификатор провайдера, при повторе восстановить ту же попытку.            |
| `kyc.status` | Для того же набора полей возвращает тот же идентификатор и фиксированный отказ.                                       | Найти сохранённую попытку и получить её текущее состояние. Учитывать отдельные повторные попытки одного клиента. |

| Объект            | Поля примера и требования                                                                                                                                  |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `payload.user`    | Драйвер получает `id`. Дополнительные поля клиента объявляйте явно в `user_fields` манифеста только по необходимости и с разрешением `customers:pii.read`. |
| `payload.service` | `id` идентифицирует сервис, `alias` указывает провайдера. Используйте сервис как часть привязки попытки.                                                   |
| `payload.context` | `purpose`, `lang`, `country`, `tier` дают контекст для выбора сценария. Поля могут отсутствовать.                                                          |

Настройки и секреты подключения относятся к плагину. Активный KYC-сервис связывает провайдера с настроенным сценарием. Сохраните у адаптера связь пользователя, сервиса и назначения с текущей попыткой и её внешним ID. В вызове `kyc.status` хост передаёт пользовательский контекст без `external_id`. Для повторной выдачи зафиксируйте, когда разрешено открыть новую попытку и заменить эту связь.

Поле `successful` результата сообщает, выполнился ли вызов адаптера. Внутри результата передайте `success` и `completed` как логические значения JSON. Строки `"true"` и `"false"` не проходят проверку типа.

| Сценарий              | Ответ после вызова                                                                       | Результат процесса                             |
| --------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Выдача                | `status: pending`, `completed: false` и `external_id`                                    | Попытку можно отслеживать по сохранённому ID.  |
| Отрицательное решение | `status: completed`, `completed: false`, `data.answer: RED`                              | Штатный процесс фиксирует отказ.               |
| Положительное решение | `success: true`, `completed: true` и `data.answer: GREEN` после подтверждения провайдера | Штатный процесс может подтвердить верификацию. |
| Сбой провайдера       | Ошибка вызова или ошибка формата                                                         | Подтверждение не выдаётся.                     |

***

## Исходники учебного пакета <a href="#iskhodniki-uchebnogo-paketa" id="iskhodniki-uchebnogo-paketa"></a>

Заглушка воспроизводит одну вымышленную попытку на сочетание пользователя, сервиса и назначения. Она не запрашивает документы и всегда даёт отрицательное решение. Для рабочего приложения замените вычисляемый идентификатор на сохранённую связь с попыткой внешнего сервиса.

### Манифест <a href="#manifest" id="manifest"></a>

Сохраните файл `iex-plugin.json` в корне архива.

{% code title="iex-plugin.json" lineNumbers="true" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "examples",
    "name": "kyc-guide",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Учебный KYC",
    "description": "Локальная учебная заглушка для тестовой установки."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Demo\\Kyc\\Plugin",
      "actions": {
        "health.check": {
          "abilities": []
        },
        "kyc.issue": {
          "abilities": [
            "kyc:verify"
          ]
        },
        "kyc.status": {
          "abilities": [
            "kyc:verify"
          ]
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "compliance.kyc",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": [
        "kyc:verify"
      ],
      "config": {
        "alias": "demo-kyc-guide",
        "user_fields": [
          "id"
        ]
      }
    }
  ]
}
```
{% endcode %}

### Обработчик <a href="#obrabotchik" id="obrabotchik"></a>

Сохраните класс в `src/Plugin.php`. Для повторной сборки выделите файл манифеста и папку `src` и упакуйте их в ZIP. Проверьте, что манифест виден сразу при открытии архива.

{% code title="src/Plugin.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace Demo\Kyc;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Моделирует выдачу и отрицательное решение без документов и сети. */
final class Plugin implements NativePluginCapabilityInterface
{
    /**
     * Воспроизводит одну учебную попытку на пользователя, сервис и назначение.
     *
     * @param PluginInvocation $invocation
     * @return PluginInvocationResult
     */
    public function invoke(PluginInvocation $invocation): PluginInvocationResult
    {
        if ($invocation->action === 'health.check') {
            return new PluginInvocationResult(true, ['healthy' => true]);
        }

        $input = $invocation->payload;
        $user = $input['user']['id'] ?? null;
        $service = $input['service']['id'] ?? null;
        $purpose = $input['context']['purpose'] ?? 'identity';
        if (!is_int($user) || !is_int($service) || !is_string($purpose)) {
            return new PluginInvocationResult(false, errorCode: 'demo_context_invalid');
        }

        $attempt = 'demo-'.hash('sha256', json_encode([$user, $service, $purpose], JSON_THROW_ON_ERROR));
        $state = ['success' => true, 'completed' => false, 'external_id' => $attempt];
        return match ($invocation->action) {
            'kyc.issue' => new PluginInvocationResult(true, $state + ['status' => 'pending']),
            'kyc.status' => new PluginInvocationResult(true, $state + [
                'status' => 'completed',
                'data' => ['answer' => 'RED'],
            ]),
            default => new PluginInvocationResult(false, errorCode: 'demo_action_unknown'),
        };
    }
}
```
{% endcode %}

***

## Что проверить у своего провайдера <a href="#chto-proverit-u-svoego-provaidera" id="chto-proverit-u-svoego-provaidera"></a>

* [ ] Повтор выдачи для той же попытки возвращает исходный `external_id`. Чтение статуса не создаёт новую попытку.
* [ ] Длительное ожидание, `RED` и `GREEN` воспроизводятся на синтетических данных с предсказуемыми состояниями клиента.
* [ ] Строка вместо логического значения, тайм-аут и ошибка ключа не приводят к подтверждению личности.
* [ ] После отключения учебного плагина или при незаполненных обязательных полях рабочего адаптера проверено состояние `unavailable` для назначенного сервиса.
* [ ] Поля клиента ограничены необходимыми данными. ZIP и журналы проверены на отсутствие ключей и персональных документов.

Для диагностики сверяйте выданный ID, сохранённый сервис и результат чтения. Сначала проверьте подключение на стенде, затем пройдите сценарии в sandbox выбранного поставщика. [Проверка ZIP и установка](../release/lifecycle.md)

{% content-ref url="../release/testing.md" %}
[Тестирование и диагностика](../release/testing.md)
{% endcontent-ref %}

{% prompt description="Подготовить KYC-провайдер" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Разработай KYC-плагин для iEXExchanger. Референс по контракту и проверке: https://docs.iexexchanger.com/developers/razrabotka-plaginov/integrations/kyc-providers

Входные данные: спецификация API провайдера, доступные контракты целевой установки и синтетические запросы и ответы. Если правила повторной выдачи, чтения по external_id или трактовки статусов неизвестны, уточни их у меня. Не запрашивай документы, персональные данные или реальные ключи.

Приложи манифест с compliance.kyc, действия kyc.issue и kyc.status, PHP-обработчик и ZIP. Сопоставь поля пользовательского контекста, исходный ID проверки, статусы поставщика и вложенный data.answer. Используй минимальные поля клиента и права. Укажи, где хранится связь с внешней попыткой и что предотвращает дубли при повторе выдачи.

Покажи установку и привязку сервиса в панели. Проверь на синтетических данных ожидание, отказ, подтверждение, тайм-аут, неверный формат логического поля и повтор выдачи. Перечисли выполненные проверки и сценарии, для которых нужен sandbox или доступ к стенду.
```
{% endprompt %}
