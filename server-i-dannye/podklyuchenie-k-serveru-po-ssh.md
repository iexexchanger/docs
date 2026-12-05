---
description: >-
  Как войти на Linux-сервер с macOS, Linux или Windows через OpenSSH и PuTTY,
  сверить отпечаток, подключить ключ и устранить ошибки.
---

# Подключение к серверу по SSH

Подключитесь к Linux-серверу, чтобы установить или обновить iEXExchanger, проверить работу служб или создать резервную копию. Если сервер уже выдан провайдером, возьмите параметры доступа из его панели или у администратора.

## Что подготовить <a href="#chto-podgotovit" id="chto-podgotovit"></a>

| Параметр                | Где взять                                                                   | Значение в примерах                                     |
| ----------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------- |
| Адрес или имя сервера   | Карточка сервера в панели провайдера                                        | `192.0.2.10`                                            |
| Порт SSH                | Настройки сервера или данные от администратора                              | `22` по умолчанию, `2222` в примерах с отдельным портом |
| Пользователь Linux      | Инструкция к образу или данные от администратора                            | `deploy`                                                |
| Способ входа            | Провайдер или администратор указывает, разрешён ли пароль или вход по ключу | Пароль учётной записи или файл `iex_server_ed25519`     |
| Отпечаток ключа сервера | Доверенная панель или консоль провайдера                                    | Алгоритм ключа и значение `SHA256:…`                    |
| Сетевой доступ          | Правила провайдера и вашей организации                                      | При необходимости VPN или доступ с разрешённого IP      |

`192.0.2.10` — адрес для документации. Подставьте фактические адрес, порт, имя пользователя и путь к ключу. Проверьте, что сервер запущен, а на нужном порту доступен SSH. Учётная запись в панели iEXExchanger и пользователь Linux выдаются отдельно.

Для запуска штатного установщика нужны `root` или полные права `sudo`. Если на сервере используется нестандартный SSH-порт, согласуйте его с настройками установщика до установки. [Установка iEXExchanger](https://docs.iexexchanger.com/ustanovka-i-obnovlenie/ustanovka-produkta)

## Сверьте отпечаток при первом подключении <a href="#sverte-otpechatok-pri-pervom-podklyuchenii" id="sverte-otpechatok-pri-pervom-podklyuchenii"></a>

При первом подключении SSH-клиент показывает алгоритм и отпечаток ключа сервера. Чтобы проверить, что это ваш сервер, сверьте данные до подтверждения входа.

{% stepper %}
{% step %}
#### Получите отпечаток сервера <a href="#poluchite-otpechatok-servera" id="poluchite-otpechatok-servera"></a>

Возьмите алгоритм и отпечаток в доверенной панели провайдера или запросите их у администратора по независимому каналу. Если в панели есть консоль сервера, откройте её отдельно. Для ключа ED25519 на сервере с типовой конфигурацией OpenSSH выполните команду в этой консоли.

{% code title="Консоль провайдера" %}
```bash
ssh-keygen -l -E sha256 -f /etc/ssh/ssh_host_ed25519_key.pub
```
{% endcode %}

Команда показывает отпечаток публичного ключа хоста. Если SSH-клиент показывает ключ другого алгоритма, уточните у администратора имя соответствующего файла.
{% endstep %}

{% step %}
#### Сравните с тем, что показывает клиент <a href="#sravnite-s-tem-chto-pokazyvaet-klient" id="sravnite-s-tem-chto-pokazyvaet-klient"></a>

Сверьте тип ключа и значение `SHA256:…`. Если клиент ещё не открыт, запустите его по [инструкции для вашей ОС](#podklyuchites-s-kompyutera) и вернитесь к этой проверке перед подтверждением.
{% endstep %}

{% step %}
#### Подтвердите вход, если данные совпадают <a href="#podtverdite-vkhod-esli-dannye-sovpadayut" id="podtverdite-vkhod-esli-dannye-sovpadayut"></a>

OpenSSH сохранит ключ узла в локальном `known_hosts`, а PuTTY — в собственном хранилище. [Проверка ключей сервера в OpenSSH](https://man.openbsd.org/ssh#VERIFYING_HOST_KEYS)
{% endstep %}
{% endstepper %}

{% hint style="danger" %}
Если отпечаток расходится с доверенным значением или проверить его невозможно, отмените вход и уточните параметры у провайдера или администратора.
{% endhint %}

## Подключитесь с компьютера <a href="#podklyuchites-s-kompyutera" id="podklyuchites-s-kompyutera"></a>

{% tabs %}
{% tab title="macOS и Linux" %}
На macOS откройте **Terminal** через Spotlight, на Linux — терминал вашей среды. В Terminal на Mac также можно выбрать **Shell → New Remote Connection → Secure Shell (ssh)** и заполнить адрес и пользователя. Для явного выбора порта и файла ключа используйте команды ниже. Проверьте наличие OpenSSH.

```bash
ssh -V
```

Для входа с обычным портом выполните:

```bash
ssh -p 22 deploy@192.0.2.10
```

Для входа с отдельным приватным ключом и портом используйте:

```bash
ssh -p 2222 -i "$HOME/.ssh/iex_server_ed25519" -o IdentitiesOnly=yes deploy@192.0.2.10
```

`-p` задаёт порт, `-i` указывает файл приватного ключа, а `IdentitiesOnly=yes` ограничивает выбор ключей явно заданными или указанными в конфигурации клиента. Для ключа, который провайдер выдал файлом с расширением `.pem`, укажите путь к этому файлу. Если OpenSSH сообщает о слишком открытых правах, ограничьте доступ к своему файлу и попробуйте снова:

```bash
chmod 600 "$HOME/.ssh/iex_server_ed25519"
```

Подтвердите отпечаток после сверки. Если сервер запрашивает пароль, введите пароль пользователя Linux. Если запрос относится к файлу ключа, введите парольную фразу этого ключа. При вводе символы обычно не отображаются. [Terminal на macOS](https://support.apple.com/guide/terminal/connect-to-servers-trml1018/mac)
{% endtab %}

{% tab title="Windows — PowerShell" %}
Откройте **Windows Terminal** или **PowerShell** и выполните `ssh -V`. Если команда отсутствует, в меню «Пуск» найдите **Дополнительные компоненты** и установите **Клиент OpenSSH**. Затем откройте новое окно PowerShell. [Установка OpenSSH в Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)

Для входа с обычным портом выполните:

```powershell
ssh -p 22 deploy@192.0.2.10
```

Для входа с отдельным ключом и портом:

```powershell
ssh -p 2222 -i "$env:USERPROFILE\.ssh\iex_server_ed25519" -o IdentitiesOnly=yes deploy@192.0.2.10
```

`$env:USERPROFILE` — папка вашего пользователя Windows. Укажите фактический путь к приватному ключу. Проверьте отпечаток, затем введите пароль учётной записи или парольную фразу ключа, если клиент её запросит.
{% endtab %}

{% tab title="Windows — PuTTY" %}
1. Скачайте и запустите PuTTY с официального сайта. В разделе **Session** укажите адрес в **Host Name (or IP address)**, SSH-порт в **Port** и выберите **SSH** в **Connection type**. При желании задайте пользователя в **Connection → Data → Auto-login username**. Иначе введите его при приглашении `login as:`.
2. Для входа по ключу откройте **Connection → SSH → Auth → Credentials**. В **Private key file for authentication** нажмите **Browse** и выберите приватный файл `.ppk`. Если выдан приватный ключ в формате OpenSSH, импортируйте его в PuTTYgen через **Conversions → Import key** и сохраните новый файл через **Save private key**. Храните этот файл как приватный ключ.
3. Вернитесь в **Session** и нажмите **Open**. При первом подключении сравните отпечаток с данными провайдера. Нажмите **Accept** после совпадения. Если отпечаток отличается или проверить его невозможно, нажмите **Cancel**.
4. При входе по паролю введите пароль учётной записи. При входе по защищённому ключу PuTTY может запросить его парольную фразу.

Чтобы повторять вход, сохраните адрес, порт и настройки ключа в **Session → Saved Sessions → Save**. [Скачать PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) · [Настройка ключа](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter4.html#config-ssh-privkey) · [Импорт ключа в PuTTYgen](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html#puttygen-conversions)
{% endtab %}
{% endtabs %}

## Если нужно создать собственный ключ <a href="#esli-nuzhno-sozdat-sobstvennyi-klyuch" id="esli-nuzhno-sozdat-sobstvennyi-klyuch"></a>

Создавайте ключ на компьютере, с которого будете подключаться. Выполняйте этот шаг, если администратор попросил ваш публичный ключ или провайдер предлагает добавить его при создании сервера.

{% tabs %}
{% tab title="macOS и Linux" %}
{% code title="Сгенерируйте пару ключей в терминале" %}
```bash
mkdir -p "$HOME/.ssh"
ssh-keygen -t ed25519 -C "iex-server" -f "$HOME/.ssh/iex_server_ed25519"
```
{% endcode %}
{% endtab %}

{% tab title="Windows — PowerShell" %}
{% code title="Сгенерируйте пару ключей в PowerShell" %}
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t ed25519 -C "iex-server" -f "$env:USERPROFILE\.ssh\iex_server_ed25519"
```
{% endcode %}
{% endtab %}

{% tab title="Windows — PuTTY" %}
Откройте PuTTYgen, выберите **EdDSA** и **255 bits (Ed25519)**, затем нажмите **Generate**. Двигайте мышью над окном, пока не завершится генерация. Задайте **Key passphrase** и сохраните приватный ключ кнопкой **Save private key** в файл `.ppk`.

Для OpenSSH скопируйте целую строку из поля **Public key for pasting into OpenSSH authorized\_keys file**. Передайте её администратору или добавьте в панели провайдера для нужного пользователя. [Генерация ключа в PuTTYgen](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html#puttygen-generate)
{% endtab %}
{% endtabs %}

В команде `ssh-keygen` параметр `-t ed25519` выбирает тип ключа, `-C` добавляет подпись для его идентификации, `-f` задаёт путь к файлу. Если команда предлагает перезаписать существующий ключ, ответьте `n` и укажите другой путь. Задайте парольную фразу, когда `ssh-keygen` её запросит.

| Файл                     | Что делать                                                                                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `iex_server_ed25519`     | Оставить на своём компьютере и использовать в `ssh -i`. Для PuTTY импортировать приватный ключ в PuTTYgen и сохранить `.ppk`. |
| `iex_server_ed25519.pub` | Передать администратору или добавить через панель провайдера для нужного сервера и пользователя Linux.                        |

После добавления публичного ключа откройте новый сеанс и проверьте вход. Если меняете текущий ключ, сохраните старое рабочее подключение, пока новый вход не подтверждён. [Генерация ключа в OpenSSH](https://man.openbsd.org/ssh-keygen.1) · [Восстановление доступа](https://docs.iexexchanger.com/knowledge-base/nastroiki-i-obsluzhivanie/maintenance-overview/overview/initial-security/access-and-recovery)

## Проверьте открытый сеанс <a href="#proverte-otkrytyi-seans" id="proverte-otkrytyi-seans"></a>

После появления приглашения командной строки выполните на сервере:

```bash
hostname
whoami
```

Первая команда покажет имя узла, вторая — пользователя текущего сеанса. Сверьте их с данными сервера. Для задачи, требующей `sudo`, заранее проверьте выданные права командой `sudo -l`. Для выхода выполните `exit`.

Для повторных подключений OpenSSH можно сохранить параметры в `~/.ssh/config`. В Windows это файл `.ssh\config` в папке пользователя Windows.

```ssh-config
Host iex-server
    HostName 192.0.2.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/iex_server_ed25519
    IdentitiesOnly yes
```

Здесь `Host` — имя для локальной команды, `HostName` — настоящий адрес, `User` — пользователь сервера, `Port` — порт, `IdentityFile` — приватный ключ. После сохранения подключайтесь командой `ssh iex-server`. [Параметры SSH-клиента](https://man.openbsd.org/ssh_config.5)

Если инструкция по установке требует скопировать предварительно скачанный файл, выполните команду на своём компьютере из каталога с файлом. Пример использует настройку `iex-server` выше:

```bash
scp ./iex-install.sh iex-server:~/
```

Проверьте в SSH-сеансе, что файл появился в домашнем каталоге нужного пользователя. Для разового запуска `scp` без сохранённой настройки порт задаётся заглавной `-P`. [Копирование файлов через SCP](https://man.openbsd.org/scp.1)

## Если SSH не подключается <a href="#esli-ssh-ne-podklyuchaetsya" id="esli-ssh-ne-podklyuchaetsya"></a>

| Что показывает клиент                    | Что проверить                                                                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `Could not resolve hostname`             | Проверьте написание доменного имени и его DNS. Для проверки попробуйте адрес из панели провайдера.                              |
| `Connection timed out`                   | Проверьте адрес, порт, состояние сервера, ограничения по IP и VPN. Сверьте сетевой экран в панели провайдера.                   |
| `Connection refused`                     | Через консоль провайдера проверьте, запущена ли служба SSH и слушает ли согласованный порт.                                     |
| `Permission denied (publickey)`          | Сверьте пользователя и приватный файл. У администратора должен быть добавлен парный файл `.pub` именно для этой учётной записи. |
| `Too many authentication failures`       | Повторите вход с `-i` и `-o IdentitiesOnly=yes`, как в примере для вашей ОС.                                                    |
| `Load key …: invalid format`             | Сверьте формат ключа с программой. Откройте OpenSSH-ключ в OpenSSH или импортируйте его в PuTTYgen для сохранения `.ppk`.       |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Отмените подключение. Проверьте новый отпечаток через доверенную консоль и подтвердите причину изменения.                       |

{% tabs %}
{% tab title="OpenSSH — этапы подключения" %}
Выполните команду на своём компьютере. Подставьте адрес, порт и пользователя сервера.

```bash
ssh -v -o ConnectTimeout=8 -p 2222 deploy@192.0.2.10
```
{% endtab %}

{% tab title="PowerShell — проверка порта" %}
Проверьте TCP-доступность порта отдельно от SSH.

```powershell
Test-NetConnection -ComputerName 192.0.2.10 -Port 2222
```

`TcpTestSucceeded : True` подтверждает доступность TCP-порта. Подлинность сервера и вход проверяются отдельным SSH-подключением. [Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
{% endtab %}

{% tab title="PuTTY — журнал сеанса" %}
Откройте **Event Log** из меню окна сеанса. В журнале видно, на каком этапе соединение завершилось ошибкой.
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
Если передаёте журнал администратору, скройте чувствительные адреса и сведения об учётных записях. Пароль, приватный ключ и его парольную фразу в запрос не включайте.
{% endhint %}

### Если сервер переустановлен и ключ изменился <a href="#esli-server-pereustanovlen-i-klyuch-izmenilsya" id="esli-server-pereustanovlen-i-klyuch-izmenilsya"></a>

{% stepper %}
{% step %}
#### Подтвердите причину и новый отпечаток <a href="#podtverdite-prichinu-i-novyi-otpechatok" id="podtverdite-prichinu-i-novyi-otpechatok"></a>

Уточните у провайдера, что ключ действительно заменён, и сверьте новый отпечаток через доверенную консоль. Переходите к следующему этапу после подтверждения.
{% endstep %}

{% step %}
#### Обновите сохранённую запись <a href="#obnovite-sokhranyonnuyu-zapis" id="obnovite-sokhranyonnuyu-zapis"></a>

В OpenSSH выберите команду для вашего фактического порта.

{% code title="Обычный порт 22" %}
```bash
ssh-keygen -R '192.0.2.10'
```
{% endcode %}

Для отдельного порта укажите адрес в квадратных скобках.

{% code title="Отдельный порт 2222" %}
```bash
ssh-keygen -R '[192.0.2.10]:2222'
```
{% endcode %}

При входе по имени сервера подставьте то же имя вместо IP. В PuTTY запись обновляется в диалоге подтверждения при повторном входе.
{% endstep %}

{% step %}
#### Подключитесь снова <a href="#podklyuchites-snova" id="podklyuchites-snova"></a>

Сравните отпечаток, предложенный клиентом, с уже подтверждённым. Если данные совпали, подтвердите подключение. В PuTTY это сохранит новый ключ. [Управление записями OpenSSH](https://man.openbsd.org/ssh-keygen.1)
{% endstep %}
{% endstepper %}

Если ключ потерян или вход по-прежнему не работает, воспользуйтесь [восстановлением доступа через провайдера](https://docs.iexexchanger.com/knowledge-base/nastroiki-i-obsluzhivanie/maintenance-overview/overview/initial-security/access-and-recovery).

## Дальнейшие действия <a href="#dalneishie-deistviya" id="dalneishie-deistviya"></a>

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Установить iEXExchanger</strong></td><td>Подготовьте сервер и запустите штатный установщик.</td><td><a href="https://docs.iexexchanger.com/ustanovka-i-obnovlenie/ustanovka-produkta">https://docs.iexexchanger.com/ustanovka-i-obnovlenie/ustanovka-produkta</a></td></tr><tr><td><strong>Обновить через терминал</strong></td><td>Выполните обновление с архивами опубликованного релиза.</td><td><a href="https://docs.iexexchanger.com/ustanovka-i-obnovlenie/obnovlenie-produkta/obnovlenie-cherez-terminal">https://docs.iexexchanger.com/ustanovka-i-obnovlenie/obnovlenie-produkta/obnovlenie-cherez-terminal</a></td></tr><tr><td><strong>Проверить службы через iexctl</strong></td><td>Проверьте готовность служб и найдите журнал компонента.</td><td><a href="./upravlenie-cherez-iexctl.md">./upravlenie-cherez-iexctl.md</a></td></tr><tr><td><strong>Создать резервную копию</strong></td><td>Выберите порядок для вашей установки и проверьте результат.</td><td><a href="https://docs.iexexchanger.com/server-i-dannye/sozdanie-rezervnoi-kopii">https://docs.iexexchanger.com/server-i-dannye/sozdanie-rezervnoi-kopii</a></td></tr></tbody></table>

{% prompt description="Разобрать ошибку SSH и проверить подключение" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Помоги проверить SSH-подключение к моему Linux-серверу iEXExchanger.
Клиент: [Terminal, PowerShell или PuTTY]. Ошибка: [текст без секретов].
Используй руководство https://docs.iexexchanger.com/server-i-dannye/podklyuchenie-k-serveru-po-ssh.
Предложи проверки адреса, порта, имени пользователя и способа входа.
Если ключ сервера изменился, сначала объясни, где получить
независимо подтверждённый отпечаток. Начни с проверок без изменений
сервера. Не запрашивай пароль, приватный ключ или его парольную фразу.
```
{% endprompt %}
