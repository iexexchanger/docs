---
description: >-
  Как впервые войти на Linux-сервер по SSH с Mac, Linux или Windows. Где взять
  логин и порт, как проверить ключ сервера и что делать при ошибке.
---

# Подключение к серверу по SSH

SSH открывает терминал вашего Linux-сервера на компьютере. После входа вы увидите приглашение командной строки и сможете выполнить команды установки или обслуживания iEXExchanger.

## Первый вход на сервер <a href="#pervyi-vkhod-na-server" id="pervyi-vkhod-na-server"></a>

{% stepper %}
{% step %}
### Возьмите данные доступа у хостинга <a href="#chto-podgotovit" id="chto-podgotovit"></a>

Откройте карточку сервера в панели хостинга. Если сервер настраивал администратор, запросите данные у него.

| Что понадобится          | Пример в этой статье                       |
| ------------------------ | ------------------------------------------ |
| IP-адрес или имя сервера | `192.0.2.10`                               |
| Порт SSH                 | `22`, если хостинг указал стандартный порт |
| Имя пользователя Linux   | `deploy`                                   |
| Способ входа             | Пароль пользователя или приватный SSH-ключ |

Подставьте свои данные во все примеры. Если вам выдали доступ только по ключу, узнайте, какой публичный ключ уже добавлен на сервер. Если вас попросили прислать свой публичный ключ, [сначала создайте и добавьте его](#esli-nuzhno-sozdat-sobstvennyi-klyuch).

#### Получите отпечаток ключа сервера <a href="#poluchite-otpechatok-servera" id="poluchite-otpechatok-servera"></a>

Узнайте тип ключа сервера и его отпечаток `SHA256:…` в панели хостинга или у администратора по знакомому вам каналу связи. Эти данные помогут проверить сервер, когда SSH-клиент откроет окно подтверждения.
{% endstep %}

{% step %}
### Запустите SSH-клиент на своём компьютере <a href="#podklyuchites-s-kompyutera" id="podklyuchites-s-kompyutera"></a>

Выберите вкладку для своего компьютера и следуйте её шагам. В примерах `-p` задаёт порт, `-i` указывает файл приватного ключа. В обоих случаях укажите один и тот же порт, который выдал хостинг.

{% tabs %}
{% tab title="macOS и Linux" %}
На Mac нажмите **⌘ Пробел**, найдите **Terminal** и откройте его. В Linux откройте приложение «Терминал».

{% code title="Вход по паролю" overflow="wrap" %}
```bash
ssh -p 22 deploy@192.0.2.10
```
{% endcode %}

{% code title="Вход по приватному ключу" overflow="wrap" %}
```bash
ssh -p 22 -i "$HOME/.ssh/iex_server_ed25519" -o IdentitiesOnly=yes deploy@192.0.2.10
```
{% endcode %}

Для входа по ключу укажите путь к своему приватному файлу. Если хостинг выдал файл `.pem`, укажите путь к нему. [Справка Terminal на macOS](https://support.apple.com/guide/terminal/connect-to-servers-trml1018/mac)
{% endtab %}

{% tab title="Windows — PowerShell" %}
Откройте **PowerShell** из меню «Пуск». Если Windows не распознаёт команду `ssh`, установите **Клиент OpenSSH** через «Дополнительные компоненты» и откройте PowerShell заново. [Инструкция Microsoft](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)

{% code title="Вход по паролю" overflow="wrap" %}
```powershell
ssh -p 22 deploy@192.0.2.10
```
{% endcode %}

{% code title="Вход по приватному ключу" overflow="wrap" %}
```powershell
ssh -p 22 -i "$env:USERPROFILE\.ssh\iex_server_ed25519" -o IdentitiesOnly=yes deploy@192.0.2.10
```
{% endcode %}

`$env:USERPROFILE` — папка вашего пользователя Windows. Если приватный файл лежит в другой папке, укажите полный путь в кавычках.
{% endtab %}

{% tab title="Windows — PuTTY" %}
1. Откройте [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). В разделе **Session** заполните **Host Name (or IP address)** и **Port**. В **Connection type** выберите **SSH**.
2. Если входите по ключу, откройте **Connection → SSH → Auth → Credentials**. В **Private key file for authentication** нажмите **Browse** и выберите свой файл `.ppk`. Ключ в формате OpenSSH можно импортировать в PuTTYgen через **Conversions → Import key**, затем сохранить через **Save private key**. [Как настроить ключ в PuTTY](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter4.html#config-ssh-privkey) · [Как импортировать ключ](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html#puttygen-conversions)
3. Вернитесь в **Session** и нажмите **Open**. Если появится `login as:`, введите имя пользователя Linux. Для повторных подключений параметры можно сохранить в **Session → Saved Sessions → Save**.
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
### Проверьте сервер и войдите <a href="#sverte-otpechatok-pri-pervom-podklyuchenii" id="sverte-otpechatok-pri-pervom-podklyuchenii"></a>

#### Сравните отпечаток в окне SSH <a href="#sravnite-s-tem-chto-pokazyvaet-klient" id="sravnite-s-tem-chto-pokazyvaet-klient"></a>

При первом подключении клиент покажет тип ключа и отпечаток `SHA256:…`. Сравните их с данными хостинга или администратора. При повторном подключении к уже известному серверу клиент обычно сразу переходит к входу.

{% hint style="danger" %}
Если отпечаток отличается или у вас пока нет доверенного значения, остановитесь. Нажмите **Ctrl+C** в Terminal или PowerShell, либо **Cancel** в PuTTY. Уточните параметры у хостинга или администратора.
{% endhint %}

#### Подтвердите совпадение и введите данные входа <a href="#podtverdite-vkhod-esli-dannye-sovpadayut" id="podtverdite-vkhod-esli-dannye-sovpadayut"></a>

* Если клиент ждёт подтверждения ключа, в Terminal или PowerShell введите `yes` и нажмите **Enter**. В PuTTY нажмите **Accept**.
* Если клиент просит `password`, введите пароль пользователя Linux. Символы при вводе могут не отображаться.
* Если клиент просит `passphrase`, введите парольную фразу, которой защищён приватный ключ. С ключом без парольной фразы вход может пройти сразу.

Клиент запомнит проверенный ключ сервера для следующих сеансов. [Проверка ключа в OpenSSH](https://man.openbsd.org/ssh#VERIFYING_HOST_KEYS) · [Проверка ключа в PuTTY](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter2.html#gs-hostkey)
{% endstep %}

{% step %}
### Убедитесь, что вы на нужном сервере <a href="#proverte-otkrytyi-seans" id="proverte-otkrytyi-seans"></a>

После входа появится приглашение командной строки, например `deploy@iex-host:~$`. Выполните в открытом SSH-сеансе две команды.

{% code title="В открытом сеансе на сервере" %}
```bash
whoami
hostname
```
{% endcode %}

`whoami` покажет имя пользователя. Если вы вошли по примеру, команда выведет `deploy`. `hostname` покажет имя сервера, настроенное в Linux. Оно может отличаться от адреса подключения. Если установка требует прав администратора, проверьте выданные права через `sudo -l`. Чтобы завершить сеанс, выполните `exit`.
{% endstep %}
{% endstepper %}

## Если нужно создать собственный ключ <a href="#esli-nuzhno-sozdat-sobstvennyi-klyuch" id="esli-nuzhno-sozdat-sobstvennyi-klyuch"></a>

Создайте ключ на своём компьютере. Для входа нужны два действия. Сначала создайте пару файлов, затем добавьте публичную часть на сервер для конкретного пользователя Linux.

{% tabs %}
{% tab title="macOS и Linux" %}
```bash
mkdir -p "$HOME/.ssh"
ssh-keygen -t ed25519 -f "$HOME/.ssh/iex_server_ed25519"
cat "$HOME/.ssh/iex_server_ed25519.pub"
```
{% endtab %}

{% tab title="Windows — PowerShell" %}
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\iex_server_ed25519"
Get-Content "$env:USERPROFILE\.ssh\iex_server_ed25519.pub"
```
{% endtab %}

{% tab title="Windows — PuTTY" %}
Откройте **PuTTYgen**. Выберите **EdDSA** и **255 bits (Ed25519)**. Нажмите **Generate** и двигайте мышью в окне до окончания генерации. Задайте **Key passphrase** и нажмите **Save private key**, чтобы сохранить `.ppk`. Скопируйте строку, начинающуюся с `ssh-ed25519`, из поля **Public key for pasting into OpenSSH authorized\_keys file**. [Инструкция PuTTYgen](https://the.earth.li/~sgtatham/putty/latest/htmldoc/Chapter8.html#puttygen-generate)
{% endtab %}
{% endtabs %}

Если `ssh-keygen` предлагает перезаписать существующий ключ, ответьте `n` и выберите другое имя файла. Для защиты нового приватного ключа задайте парольную фразу.

Передайте хостингу или администратору **только строку публичного ключа** из `.pub` или PuTTYgen. Можно добавить её самостоятельно в панели хостинга, если в ней доступна настройка ключей для нужного сервера и пользователя. Приватный файл без `.pub` или файл `.ppk` оставьте у себя. После добавления публичного ключа проверьте новый вход, прежде чем закрывать старый рабочий сеанс. [Справка ssh-keygen](https://man.openbsd.org/ssh-keygen.1)

## Если SSH не подключается <a href="#esli-ssh-ne-podklyuchaetsya" id="esli-ssh-ne-podklyuchaetsya"></a>

Найдите своё сообщение в первой колонке и начните с указанной проверки.

| Сообщение                                | Что проверить                                                                                                              |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `Could not resolve hostname`             | Сверьте имя сервера. Попробуйте IP из панели хостинга, если вход по IP разрешён.                                           |
| `Connection timed out`                   | Сверьте адрес и порт. Проверьте, включён ли сервер, нужен ли VPN и разрешён ли ваш IP в сетевых правилах хостинга.         |
| `Connection refused`                     | Через консоль хостинга проверьте, работает ли SSH на указанном порту, или обратитесь к администратору.                     |
| `Permission denied (publickey)`          | Проверьте пользователя Linux и путь к приватному файлу. Парный публичный ключ должен быть добавлен для этого пользователя. |
| `Permission denied` после пароля         | Сверьте пользователя и пароль Linux. Уточните, разрешён ли вход по паролю.                                                 |
| `Too many authentication failures`       | Повторите вход с конкретным ключом и `-o IdentitiesOnly=yes`.                                                              |
| `Load key …: invalid format`             | Проверьте, выбрали ли вы приватный файл и подходит ли его формат клиенту. PuTTY использует `.ppk`.                         |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Остановитесь и [проверьте, почему изменился ключ сервера](#esli-server-pereustanovlen-i-klyuch-izmenilsya).                |

<details>

<summary>Как получить отпечаток через консоль хостинга</summary>

Если в карточке сервера нет отпечатка, откройте веб-консоль сервера в панели хостинга. Для ключа ED25519 на Linux с OpenSSH выполните в этой консоли команду.

```bash
ssh-keygen -l -E sha256 -f /etc/ssh/ssh_host_ed25519_key.pub
```

Сравните полученное значение `SHA256:…` с тем, которое показал ваш клиент. Если там указан другой тип ключа, попросите администратора сообщить отпечаток для этого типа.

</details>

<details>

<summary>Как проверить порт, ключ и журнал соединения</summary>

В PowerShell проверьте, доступен ли порт по сети. Значение `TcpTestSucceeded : True` означает, что TCP-соединение установилось. [Справка Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)

```powershell
Test-NetConnection -ComputerName 192.0.2.10 -Port 22
```

В Terminal или PowerShell добавьте `-v`, чтобы увидеть, где останавливается SSH. Если входите по ключу, добавьте `-v` к вашей команде с `-i`.

```bash
ssh -v -o ConnectTimeout=8 -p 22 deploy@192.0.2.10
```

В PuTTY откройте **Event Log** из меню окна сеанса. Если OpenSSH на macOS или Linux сообщает о слишком открытых правах приватного файла, ограничьте доступ к своему ключу и повторите вход.

```bash
chmod 600 "$HOME/.ssh/iex_server_ed25519"
```

Передавая журнал администратору, скройте чувствительные адреса и имена. Пароль, закрытый ключ и его парольную фразу передавать не нужно.

</details>

### Если сервер переустановлен и ключ изменился <a href="#esli-server-pereustanovlen-i-klyuch-izmenilsya" id="esli-server-pereustanovlen-i-klyuch-izmenilsya"></a>

{% stepper %}
{% step %}
#### Подтвердите причину и новый отпечаток <a href="#podtverdite-prichinu-i-novyi-otpechatok" id="podtverdite-prichinu-i-novyi-otpechatok"></a>

Уточните у хостинга или администратора, менялся ли ключ. Получите новый отпечаток в панели или доверенной консоли. Продолжайте после того, как эти данные подтверждены.
{% endstep %}

{% step %}
#### Обновите сохранённую запись <a href="#obnovite-sokhranyonnuyu-zapis" id="obnovite-sokhranyonnuyu-zapis"></a>

Если используете OpenSSH, удалите запись для фактического адреса или имени подключения. Для порта `22` укажите адрес без порта. Для другого порта используйте формат в квадратных скобках, например `[192.0.2.10]:2222`.

```bash
ssh-keygen -R '192.0.2.10'
```

В PuTTY используйте окно проверки ключа при повторном входе. [Справка ssh-keygen](https://man.openbsd.org/ssh-keygen.1)
{% endstep %}

{% step %}
#### Подключитесь снова <a href="#podklyuchites-snova" id="podklyuchites-snova"></a>

При следующем подключении проверьте показанный отпечаток. Подтвердите вход, только если он совпадает с новым доверенным значением. Если доступ потерян, используйте [восстановление доступа](https://docs.iexexchanger.com/knowledge-base/nastroiki-i-obsluzhivanie/maintenance-overview/overview/initial-security/access-and-recovery).
{% endstep %}
{% endstepper %}

## Дальнейшие действия <a href="#dalneishie-deistviya" id="dalneishie-deistviya"></a>

<details>

<summary>Как сохранить параметры входа в OpenSSH</summary>

Добавьте запись в `~/.ssh/config` на macOS или Linux. В Windows используйте файл `config` в папке `.ssh` пользователя Windows. Подставьте свой адрес, логин, порт и путь к приватному ключу, если он используется.

```ssh-config
Host iex-server
    HostName 192.0.2.10
    User deploy
    Port 22
    IdentityFile ~/.ssh/iex_server_ed25519
    IdentitiesOnly yes
```

При входе по паролю достаточно `Host`, `HostName`, `User` и `Port`. После сохранения подключайтесь командой `ssh iex-server`. [Справка ssh\_config](https://man.openbsd.org/ssh_config.5)

</details>

<details>

<summary>Как скопировать файл на сервер</summary>

Откройте терминал **на своём компьютере** в папке со скачанным файлом. Команда ниже копирует `iex-install.sh` в домашний каталог пользователя `deploy` на сервере. Для входа по приватному ключу добавьте `-i` с путём к нему. У `scp` порт задаётся заглавной `-P`.

```bash
scp -P 22 ./iex-install.sh deploy@192.0.2.10:~/
```

Проверьте, что файл появился на сервере, командой `ls -l ~/iex-install.sh` в открытом SSH-сеансе. [Справка scp](https://man.openbsd.org/scp.1)

</details>

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Установить iEXExchanger</strong></td><td>Подготовьте сервер и запустите штатный установщик.</td><td><a href="https://docs.iexexchanger.com/ustanovka-i-obnovlenie/ustanovka-produkta">https://docs.iexexchanger.com/ustanovka-i-obnovlenie/ustanovka-produkta</a></td></tr><tr><td><strong>Обновить через терминал</strong></td><td>Перейдите к инструкции для обновления через SSH.</td><td><a href="https://docs.iexexchanger.com/ustanovka-i-obnovlenie/obnovlenie-produkta/obnovlenie-cherez-terminal">https://docs.iexexchanger.com/ustanovka-i-obnovlenie/obnovlenie-produkta/obnovlenie-cherez-terminal</a></td></tr><tr><td><strong>Проверить службы через iexctl</strong></td><td>Проверьте готовность служб и найдите нужный журнал.</td><td><a href="./upravlenie-cherez-iexctl.md">./upravlenie-cherez-iexctl.md</a></td></tr></tbody></table>

{% prompt description="Разобрать ошибку при входе по SSH" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Помоги понять ошибку SSH на моём Linux-сервере iEXExchanger.
Мой клиент: [Terminal, PowerShell или PuTTY].
Сообщение клиента: [текст ошибки без секретов].
Используй инструкцию https://docs.iexexchanger.com/server-i-dannye/podklyuchenie-k-serveru-po-ssh.
Определи, на каком этапе оборвалось подключение, и начни с проверки без изменений на сервере.
Для смены ключа сначала объясни, где получить доверенный отпечаток.
Пароль, приватный ключ и парольную фразу не запрашивай.
```
{% endprompt %}
