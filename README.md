# Практична робота: Встановлення та налаштування Jenkins і реалізація базового CI/CD пайплайну для вебзастосунку LifeDays

**Виконав:** Файчук Микита Сергійович, 542  
**Середовище:** VirtualBox (3 віртуальні машини Ubuntu 24.04 LTS), Jenkins 2.580.3, Nginx, Gunicorn, Systemd  
**Стек застосунку:** Python 3.12, Flask, Pytest, Gunicorn  
**Репозиторій проєкту:** [https://github.com/NikitaFajcuk/jenkins-lifedays-lab](https://github.com/NikitaFajcuk/jenkins-lifedays-lab)

---

## 1. Архітектура практичного стенда

Для реалізації повного циклу безперервної інтеграції та доставки (CI/CD) розгорнуто триізольовану інфраструктуру у VirtualBox на базі Ubuntu 24.04 LTS із двома мережевими адаптерами (`NAT` для доступу до GitHub/PyPI/apt та `Host-only` для внутрішньої взаємодії та доступу з хостової ОС):

| Вузол | Hostname | Host-only IP | Роль |
| :--- | :--- | :--- | :--- |
| **VM-Controller** | `jenkins-controller` | `192.168.56.102` | Jenkins Диспетчер (`:8080`), оркестрація, `pollSCM`, зберігання Credentials і звітів |
| **VM-Agent** | `jenkins-agent` | `192.168.56.103` | Jenkins Агент (`agent-python`, мітка `linux-python`), збирання `.venv`, `pytest`, пакування `lifedays.tar.gz` |
| **VM-Deploy** | `jenkins-deploy` | `192.168.56.104` | Сервер розгортання: Nginx (`:80`), Gunicorn (`127.0.0.1:8000`), Systemd (`lifedays.service`), `/opt/lifedays` |

```mermaid
flowchart LR
    GitHub["GitHub (main)"] -->|pollSCM H/2| Controller["Jenkins Controller\n192.168.56.102:8080"]
    Controller -->|SSH agent-ssh| Agent["Jenkins Agent (linux-python)\n192.168.56.103"]
    Agent -->|scp + ssh deploy-ssh| Deploy["Deployment Server\n192.168.56.104"]
    User["Браузер користувача"] -->|HTTP :80| Nginx["Nginx Reverse Proxy"] --> Gunicorn["Gunicorn (lifedays.service)"]
```

---

## 2. Встановлення та налаштування Jenkins Controller та Agent

### 2.1. Jenkins Controller (`192.168.56.102`)
На ВМ `jenkins-controller` встановлено OpenJDK 21 та пакет `jenkins` (`2.580.3`) з офіційного репозиторію Jenkins, запущено службу `jenkins.service` та налаштовано `0` локальних виконавців на контролері (`setNumExecutors(0)`), щоб усі збірки виконувалися виключно на виділеному агенті.

Встановлено та активовано плагіни:
* **Pipeline** (`workflow-aggregator`) і **Pipeline: Stage View** (`pipeline-stage-view`)
* **Git** (`git`)
* **SSH Build Agents** (`ssh-slaves`) і **SSH Agent** (`ssh-agent`)
* **JUnit** (`junit`)

![Головна панель Jenkins Controller](./screenshots/01-jenkins-controller-dashboard.png)

### 2.2. Jenkins Agent (`192.168.56.103`, `agent-python`)
На ВМ `jenkins-agent` встановлено `openjdk-21-jre-headless`, `python3`, `python3-venv`, `git`, `curl`, `tar`. Налаштовано користувача `jenkins` (оболонка `/bin/bash`, ключ авторизації RSA 2048 PEM у `/var/lib/jenkins/.ssh/authorized_keys`, робоча директорія агента `/home/jenkins/agent`) та додано хост-ключ сервера розгортання `192.168.56.104` у `/var/lib/jenkins/.ssh/known_hosts`.

У Jenkins створено ноду `agent-python` із міткою `linux-python` та методом запуску **Launch agents via SSH**:

![Статус вузлів Jenkins](./screenshots/02-jenkins-nodes.png)

---

## 3. Налаштування Deployment Server (`192.168.56.104`)

На ВМ `jenkins-deploy` виконано підготовку продакшн-середовища:

1. Встановлено `nginx`, `python3`, `python3-venv`, `curl`, `tar`.
2. Налаштовано сервісного користувача `deploy`, каталоги `/opt/lifedays/incoming` та `/opt/lifedays/releases`, а також пару ключів RSA 2048 PEM (`/home/deploy/.ssh/deploy_key`).
3. Надано обмежене право `sudo` у `/etc/sudoers.d/lifedays-deploy` лише на перезапуск служби:
   ```text
   deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart lifedays.service
   ```
4. Створено unit-файл `/etc/systemd/system/lifedays.service` ([config/lifedays.service](./config/lifedays.service)), який запускає Gunicorn (`--workers 2 --bind 127.0.0.1:8000 app:app`) із директорії `/opt/lifedays/current`.
5. Налаштовано Nginx reverse proxy ([config/nginx.conf](./config/nginx.conf)) на порту `80` із проксіюванням на `127.0.0.1:8000` та обмеженням тіла запиту `client_max_body_size 4k`.

![Перевірка Nginx та структури /opt/lifedays на VM-Deploy](./screenshots/03-deploy-server-setup.jpg)

---

## 4. Налаштування Credentials та Pipeline Job

### 4.1. Облікові дані (Global Credentials)
У Jenkins створено два SSH-ключі формату RSA PEM:
* `agent-ssh` — для підключення Jenkins Controller до ноди `agent-python` (`jenkins@192.168.56.103`).
* `deploy-ssh` — для передачі артефактів і запуску скрипту деплою на `deploy@192.168.56.104`.

![Список Global Credentials у Jenkins](./screenshots/04-jenkins-credentials.png)

### 4.2. Конфігурація Pipeline (`lifedays-pipeline`)
Створено Pipeline Job `lifedays-pipeline` із типом **Pipeline script from SCM**, підключену до репозиторію `https://github.com/NikitaFajcuk/jenkins-lifedays-lab.git` (гілка `*/main`, шлях до сценарію [Jenkinsfile](./Jenkinsfile)):

![Налаштування Pipeline script from SCM](./screenshots/05-pipeline-config.png)

Пайплайн у [Jenkinsfile](./Jenkinsfile) складається з 6 стадій та опитування Git кожні 2 хвилини (`pollSCM('H/2 * * * *')`):
1. **Checkout** — очищення робочого каталогу (`deleteDir()`) і клонування коду з GitHub.
2. **Dependencies** — створення `.venv` і встановлення `requirements-dev.txt`.
3. **Tests** — запуск 11 тестів `pytest` із генерацією звіту `--junitxml=results.xml` і публікацією в `post { always { junit 'results.xml' } }`.
4. **Package** — архівація файлів релізу у `dist/lifedays.tar.gz` та збереження артефакту з відбитком (`archiveArtifacts`).
5. **Deploy** — доставка архіву через `scp` та запуск [scripts/deploy.sh](./scripts/deploy.sh) по SSH (`sshagent(['deploy-ssh'])`). Скрипт розпаковує реліз у `/opt/lifedays/releases/$BUILD_NUMBER`, встановлює залежності, атомарно перемикає символічне посилання `/opt/lifedays/current`, перезапускає `lifedays.service` і перевіряє `/health` (а в разі збою виконує автоматичний rollback на попередній реліз).
6. **Smoke test** — зовнішня перевірка `http://192.168.56.104/health` та наявності `LifeDays` на головній сторінці.

---

## 5. Результати виконання пайплайну та перевірка роботи

### 5.1. Виконання стадій та артефакт збірки
Успішне виконання всіх 6 стадій пайплайну в Jenkins **Stage View** та збережений артефакт `lifedays.tar.gz` (`1.80 KiB`):

![Stage View та артефакти lifedays-pipeline](./screenshots/06-pipeline-stage-view.png)

### 5.2. Звіт проходження модульних та інтеграційних тестів (JUnit)
Усі 11 тестів із [tests/test_calculator.py](./tests/test_calculator.py) та [tests/test_app.py](./tests/test_app.py) пройдені успішно (`Passed: 11`, `Failed: 0`):

![Результати тестів JUnit у Jenkins](./screenshots/07-junit-test-results.png)

### 5.3. Лог стадії розгортання (`Deploy`) та `Smoke test`
Консольний вивід Jenkins (`Console Output`) підтверджує доставку архіву, встановлення залежностей у реліз, успішну відповідь `{"status":"ok","version":"1.0.0"}`, проходження `Smoke test` та статус `Finished: SUCCESS`:

![Console Output стадій Deploy та Smoke test](./screenshots/08-deploy-console-output.jpg)

### 5.4. Перевірка вебзастосунку (версія `1.0.0`) та стану релізів на `VM-Deploy`
Відкриття адреси `http://192.168.56.104/` у браузері на хості — розрахунок кількості прожитих днів для версії `1.0.0`:

![Робота застосунку LifeDays версії 1.0.0 у браузері](./screenshots/09-app-v1-0-0-browser.png)

Перевірка структури каталогів `/opt/lifedays` на `VM-Deploy`: видно релізи `1` та `2`, активне символічне посилання `current -> /opt/lifedays/releases/2` та активний стан служби `lifedays.service` (`active (running)` із двома воркерами Gunicorn):

![Симлінк current та статус lifedays.service на VM-Deploy](./screenshots/10-deploy-releases-systemd.jpg)

### 5.5. Перевірка автоматичного оновлення (`1.0.0` -> `1.1.0` через `pollSCM`)
Після оновлення файлу [VERSION](./VERSION) на `1.1.0` і пушу в гілку `main` Jenkins автоматично підхопив зміни, перезібрав проєкт, прогнав тести та розгорнув нову версію на `192.168.56.104`:

![Оновлений застосунок LifeDays версії 1.1.0 у браузері](./screenshots/11-app-v1-1-0-browser.png)

---

## 6. Короткі висновки

1. **Розподілена модель Controller / Agent:** ізоляція збірок на ноді `agent-python` (`linux-python`) розвантажує диспетчер Jenkins Controller і дозволяє тримати на контролері `0` екзек'юторів.
2. **Безпека доставки:** доступ до продакшну здійснюється через ізольований ключ `deploy-ssh` під окремим користувачем `deploy`, який має `sudo`-право лише на перезапуск `lifedays.service`.
3. **Надійність релізів:** використання `/opt/lifedays/releases/<BUILD_NUMBER>` та атомарного перемикання сімлінка `current` у [scripts/deploy.sh](./scripts/deploy.sh) забезпечує розгортання без простоїв і автоматичний відкат при невдалому healthcheck.
