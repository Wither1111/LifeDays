# Звіт з розгортання CI/CD-пайплайна за допомогою Jenkins

**Виконав:** Юшин Владислав Максимович, група 545-б

**Репозиторій проекту:** [Wither1111/LifeDays](https://github.com/Wither1111/LifeDays)

# Мета роботи

Опанувати встановлення та налаштування Jenkins, підключення віддаленого агента, створення базового CI/CD-пайплайна та автоматичне розгортання вебзастосунку на окремому сервері після внесення змін до репозиторію GitHub.

# 1. Підготовка віртуального середовища

Для виконання роботи в Oracle VM VirtualBox створено чотири віртуальні машини з ОС Ubuntu Server 26.04.1 LTS.

| Віртуальна машина | IP-адреса | Призначення |
| --- | --- | --- |
| Developer | 192.168.56.101 | Робота з вихідним кодом та внесення змін до репозиторію |
| Jenkins-Controller | 192.168.56.102 | Керування пайплайном та розподіл завдань |
| Jenkins-Agent | 192.168.56.103 | Завантаження коду, тестування, пакування та передавання застосунку |
| Deployment-Server | 192.168.56.104 | Розгортання та обслуговування вебзастосунку |

На кожній машині налаштовано два мережеві адаптери. Перший працює в режимі NAT для доступу до інтернету, другий - у режимі Host-only для взаємодії між віртуальними машинами та основним комп'ютером. Для Host-only мережі використано підмережу `192.168.56.0/24`, а її DHCP-сервер вимкнено.

Статичні IP-адреси задано у файлі `/etc/netplan/00-installer-config.yaml`. Наприклад, для Jenkins-Controller:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.102/24
```

На кожній машині застосовано параметри мережі командою `sudo netplan apply`. Під час встановлення ОС також увімкнено OpenSSH Server, що дало змогу керувати машинами віддалено через PowerShell.

З Jenkins-Controller перевірено доступність інших вузлів та інтернету:

```bash
ping -c 3 192.168.56.101
ping -c 3 192.168.56.103
ping -c 3 192.168.56.104
ping -c 3 google.com
```

![](screenshots/1.webp)

*Рисунок 1 - Перевірка мережевих з'єднань між віртуальними машинами.*

# 2. Встановлення Jenkins Controller

На машині Jenkins-Controller встановлено Java 21 та Jenkins LTS з офіційного репозиторію:

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre curl
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key | sudo tee /etc/apt/keyrings/jenkins-keyring.asc > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

Після встановлення службою Jenkins отримано статус `active (running)`. Використана версія Jenkins - 2.580.3.

![](screenshots/2.webp)

*Рисунок 2 - Результат запуску служби Jenkins Controller.*

У браузері відкрито вебінтерфейс за адресою `http://192.168.56.102:8080/`. Виконано початкове розблокування Jenkins, встановлення рекомендованих плагінів і створення облікового запису адміністратора. Пізніше додатково встановлено плагіни SSH Agent та Pipeline: Stage View.

![](screenshots/3.webp)

*Рисунок 3 - Завершення початкового налаштування Jenkins.*

# 3. Створення та підключення Jenkins Agent

На окремій віртуальній машині Jenkins-Agent встановлено Java, Git, Python і пакети для роботи з віртуальними середовищами:

```bash
sudo apt update
sudo apt install -y openjdk-21-jre-headless git python3 python3-venv python3-pip curl
java -version
python3 --version
git --version
sudo adduser --disabled-password --gecos "" jenkins
sudo mkdir -p /home/jenkins/agent
sudo chown jenkins:jenkins /home/jenkins/agent
```

Агент працює від імені окремого користувача `jenkins`. Робочий каталог агента - `/home/jenkins/agent`.

![](screenshots/4.webp)

*Рисунок 4 - Перевірка версій Java, Python і Git та підготовка робочого каталогу агента.*

Для авторизації Controller на Agent створено окрему пару SSH-ключів. На Controller виконано:

```bash
ssh-keygen -t rsa -b 3072 -f ~/.ssh/jenkins_agent_key -N ""
scp ~/.ssh/jenkins_agent_key.pub exterminatus@192.168.56.103:~/
```

На агенті відкритий ключ додано до `authorized_keys` користувача `jenkins`:

```bash
sudo install -d -m 700 -o jenkins -g jenkins /home/jenkins/.ssh
sudo install -m 600 -o jenkins -g jenkins ~/jenkins_agent_key.pub /home/jenkins/.ssh/authorized_keys
```

Далі в розділі Credentials вебінтерфейсу Jenkins створено облікові дані типу SSH Username with private key з ідентифікатором `agent-ssh`. Закритий ключ використано лише для налаштування авторизації.

![](screenshots/5.webp)

*Рисунок 5 - Створені облікові дані для підключення агента через SSH.*

У розділі Manage Jenkins -> Nodes створено постійний вузол з такими параметрами:

| Параметр | Значення |
| --- | --- |
| Назва | jenkins-agent |
| Кількість виконавців | 1 |
| Робочий каталог | /home/jenkins/agent |
| Мітка | linux-python |
| Спосіб запуску | Launch agents via SSH |
| Host | 192.168.56.103 |
| Credentials | agent-ssh |
| Перевірка ключа сервера | Manually provided key |
| Доступність | Keep this agent online as much as possible |

Мітку `linux-python` використано в Jenkinsfile для виконання пайплайна саме на віддаленому агенті. Після підключення Controller передав файл `remoting.jar`, запустив процес Java та встановив канал зв'язку. У журналі отримано повідомлення `Agent successfully connected and online`.

![](screenshots/6.webp)

*Рисунок 6 - Журнал успішного підключення Jenkins Agent.*

# 4. Налаштування сервера розгортання

На Deployment-Server встановлено Nginx та Python, створено користувача `deploy` і каталоги для розгортання застосунку:

```bash
sudo apt update
sudo apt install -y nginx python3 python3-venv python3-pip curl
sudo adduser --disabled-password --gecos "" deploy
sudo install -d -o deploy -g deploy /opt/lifedays
sudo install -d -o deploy -g deploy /opt/lifedays/incoming
sudo install -d -o deploy -g deploy /opt/lifedays/releases
sudo systemctl enable --now nginx
```

Забезпечено доступ до вебсервера за адресою `http://192.168.56.104/`. До розгортання застосунку було відкрито стандартну сторінку Nginx.

![](screenshots/7.webp)

*Рисунок 7 - Перевірка працездатності вебсервера Nginx.*

Для обслуговування LifeDays використано конфігурацію [config/nginx.conf](config/nginx.conf). Nginx приймає HTTP-запити на порту 80 та передає їх до Gunicorn на адресу `127.0.0.1:8000`.

З конфігурації [config/lifedays.service](config/lifedays.service) створено службу systemd. Вона запускає Gunicorn від імені користувача `deploy` з робочого каталогу `/opt/lifedays/current`. Службу ввімкнено командою `sudo systemctl enable lifedays.service`.

Для автоматичного перезапуску служби у файлі `/etc/sudoers.d/lifedays-deploy` задано обмежений дозвіл:

```text
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart lifedays.service
```

На Jenkins-Agent створено окрему пару SSH-ключів для підключення до Deployment-Server. Відкритий ключ додано до `/home/deploy/.ssh/authorized_keys`, а закритий збережено в Jenkins Credentials з ідентифікатором `deploy-ssh`. Перевірено SSH-підключення від користувача `jenkins` до користувача `deploy` без введення пароля.

# 5. Підключення GitHub та створення пайплайна

Вихідний код навчального вебзастосунку LifeDays завантажено до репозиторію GitHub. До складу проекту входять:

- `app.py`, `calculator.py` - вебзастосунок Flask та логіка обчислення кількості днів.
- `templates/`, `static/` - HTML-шаблон та стилі.
- `tests/` - модульні тести та тести вебзастосунку.
- `requirements.txt`, `requirements-dev.txt` - залежності.
- `Jenkinsfile` - опис CI/CD-пайплайна.
- `config/`, `scripts/deploy.sh` - конфігурація та сценарій розгортання.
- `VERSION` - номер версії застосунку.

Для Jenkins створено окремий SSH-ключ доступу до репозиторію GitHub. У GitHub його відкриту частину додано як Deploy key без дозволу запису. У Jenkins закритий ключ додано до Credentials з ідентифікатором `github-ssh`. Також налаштовано перевірку ключа GitHub за допомогою офіційного відкритого ключа сервера.

У Jenkins створено завдання **LifeDays-Pipeline** з такими параметрами:

| Параметр | Значення |
| --- | --- |
| Тип | Pipeline |
| Definition | Pipeline script from SCM |
| SCM | Git |
| Repository URL | git@github.com:Wither1111/LifeDays.git |
| Credentials | github-ssh |
| Branch Specifier | */main |
| Script Path | Jenkinsfile |

Пайплайн визначено у файлі [Jenkinsfile](Jenkinsfile). Контролер отримує його з GitHub і направляє завдання на агент з міткою `linux-python`.

# 6. Етапи CI/CD-пайплайна

| Етап | Призначення |
| --- | --- |
| Checkout | Отримання вихідного коду з репозиторію GitHub |
| Dependencies | Створення віртуального середовища Python та встановлення залежностей |
| Tests | Виконання автоматичних тестів за допомогою pytest і публікація результатів у Jenkins |
| Package | Формування та збереження архіву `lifedays.tar.gz` як артефакту збірки |
| Deploy | Передавання архіву через SCP та запуск сценарію розгортання через SSH |
| Smoke test | Перевірка доступності головної сторінки та стану застосунку за шляхом `/health` |

На етапі Tests виконано:

```bash
.venv/bin/python -m pytest -q --junitxml=results.xml
```

Отримано результат:

```text
11 passed in 0.14s
```

Сценарій [scripts/deploy.sh](scripts/deploy.sh) розпаковує архів до окремого каталогу релізу, встановлює залежності, змінює посилання `/opt/lifedays/current` на новий реліз та перезапускає службу. У разі невдалої перевірки працездатності сценарій передбачає повернення до попереднього релізу, якщо він існує.

Перша успішна збірка №3 завершилася зі статусом `SUCCESS`. Усі 11 тестів пройдено, артефакт сформовано, версію 1.0.0 розгорнуто на Deployment-Server, а HTTP-перевірки виконано успішно.

![](screenshots/8.webp)

*Рисунок 8 - Успішне проходження всіх етапів пайплайна LifeDays.*

# 7. Перевірка автоматичного розгортання

Для автоматичного реагування на зміни репозиторію у Jenkinsfile передбачено тригер:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

Jenkins перевіряє стан репозиторію кожні дві хвилини. Паралельні збірки заборонено за допомогою параметра `disableConcurrentBuilds()`.

На віртуальній машині Developer налаштовано Git та окремий SSH-ключ із правом запису до навчального репозиторію. Репозиторій клоновано, після чого змінено версію застосунку:

```bash
git clone git@github.com:Wither1111/LifeDays.git
cd LifeDays
echo "1.0.1" > VERSION
git add VERSION
git commit -m "Update LifeDays to version 1.0.1"
git push origin main
```

Після надсилання коміту Jenkins автоматично поставив нову збірку в чергу та виконав пайплайн без ручного запуску.

![](screenshots/9.webp)

*Рисунок 9 - Виконання послідовних збірок у Jenkins та графік результатів автоматичних тестів.*

Після завершення розгортання перевірено доступність застосунку за адресою `http://192.168.56.104/health`. Сервер повернув JSON-відповідь:

```json
{"status":"ok","version":"1.0.1"}
```

![](screenshots/10.webp)

*Рисунок 10 - Результат перевірки стану застосунку після автоматичного оновлення до версії 1.0.1.*

Таким чином, зміна у вихідному коді спричинила автоматичне тестування, пакування та розгортання нової версії на окремому сервері.

# 8. Усунення проблем під час виконання

Під час налагодження пайплайна виникала помилка отримання гілки через неправильно введене ім'я. Її усунено встановленням правильного значення `*/main` у Branch Specifier.

Також під час перших спроб підключення агента перевірено SSH-авторизацію та налаштування Credentials. Після успішної авторизації агент підключився до Controller.

Під час автоматичних збірок агент тимчасово відключався через поріг моніторингу доступного простору. Після коригування налаштувань моніторингу агента відновлено стабільну роботу пайплайна.

Під час першого розгортання спостерігалася короткочасна HTTP-помилка 502 до завершення запуску Gunicorn. Повторна перевірка стану застосунку, передбачена сценарієм розгортання, пройшла успішно.

# Висновок

У ході роботи встановлено та налаштовано Jenkins Controller, підключено окремий Jenkins Agent через SSH, налаштовано сервер розгортання з Nginx і Gunicorn та інтегровано Jenkins з репозиторієм GitHub. Реалізовано базовий CI/CD-пайплайн, що виконує завантаження коду, встановлення залежностей, автоматичне тестування, пакування, розгортання та перевірку працездатності вебзастосунку.

Успішно виконано всі 11 автоматичних тестів. Автоматичне оновлення LifeDays з версії 1.0.0 до 1.0.1 після зміни репозиторію підтвердило працездатність налаштованої CI/CD-інфраструктури.
