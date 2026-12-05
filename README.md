# IPPRPO LR04 — Task Manager CI/CD

Учебный проект для лабораторной работы № 4: базовый пример из методички
(Spring Boot REST-приложение Task Manager), дополненный двумя индивидуальными
заданиями варианта **14**.

| Часть | Задание варианта 14 | Реализация |
|---|---|---|
| Часть 1 (Jenkins) | Анализ времени выполнения этапов Pipeline | `Jenkinsfile`: замер времени каждого stage, вывод сводки в лог и файлы `stage-timings.txt` / `stage-timings.csv` |
| Часть 2 (GitHub Actions) | Автоматический контроль качества при создании Pull Request | `.github/workflows/ci.yml`: на событии `pull_request` выполняется `mvn jacoco:check`, результат виден в PR-checks и Job Summary |

## Стек

- Java 21
- Spring Boot 3.5.16
- Maven 3.10 (локально можно 3.9+)
- JUnit 5, Mockito
- Maven Surefire 3.6.1 и Failsafe 3.6.1
- JaCoCo 0.8.15
- Jenkins Declarative Pipeline
- GitHub Actions (`windows-latest`)

## Структура проекта

```text
IPPRPO_LR04/
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions Workflow
├── Jenkinsfile                    # Jenkins Declarative Pipeline
├── Dockerfile                     # необязательный Docker-образ
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/by/edu/example/taskmanager/
    │   │   ├── TaskManagerApplication.java
    │   │   ├── dto/
    │   │   ├── exception/
    │   │   ├── model/
    │   │   ├── service/TaskService.java
    │   │   └── web/
    │   └── resources/application.properties
    └── test/
        └── java/by/edu/example/taskmanager/
            ├── service/TaskServiceTest.java      # 14 модульных тестов
            └── web/TaskControllerIT.java          # 11 интеграционных тестов
```

## REST API

| Метод | Путь | Назначение |
|---|---|---|
| GET | `/api/tasks` | Все задачи |
| GET | `/api/tasks?priority=HIGH` | Фильтр по приоритету |
| GET | `/api/tasks/{id}` | Задача по ID |
| POST | `/api/tasks` | Создать задачу |
| PATCH | `/api/tasks/{id}/status` | Изменить статус |
| PATCH | `/api/tasks/{id}/priority` | Изменить приоритет |
| DELETE | `/api/tasks/{id}` | Удалить задачу |

Пример создания задачи:

```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Подготовить CI","description":"LR04","priority":"HIGH"}'
```

## Локальная проверка

Требуется JDK 21 (именно JDK, а не только JRE).

```bash
mvn -B -ntp clean verify
mvn -B -ntp jacoco:check
```

Ожидаемый результат:

- модульные тесты: **14**;
- интеграционные тесты: **11**;
- всего: **25**, ошибок и падений нет;
- покрытие строк около **92%**;
- quality gate с порогом **60%** проходит: `All coverage checks have been met`.

Запуск приложения:

```bash
java -jar target/task-manager-cicd-1.0.0.jar
```

Проверка:

```bash
curl http://localhost:8080/api/tasks
```

## Jenkins Pipeline

### Что нужно подготовить в Jenkins

1. Установленные плагины: **Pipeline**, **Git**, **JUnit**, **HTML Publisher**,
   **JaCoCo**, **Timestamper** (для `timestamps()`).
2. Инструменты в **Manage Jenkins → Tools**:
   - JDK с именем `jdk25` (в текущем `Jenkinsfile`) или `jdk21`, если используете
     окружение методички;
   - Maven с именем `maven3`.
3. Агент выполнения. В текущем `Jenkinsfile` стоит `agent any`; для строгого
   соответствия методичке замените на `agent { label 'windows-java21-agent' }`.
4. Репозиторий с проектом, доступный Jenkins по Git.

> Проект компилируется с `--release 21`, поэтому подходит и JDK 21, и JDK 25.
> Если имя JDK-инструмента другое, замените `jdk 'jdk25'` на фактическое.

### Создание задания

1. **New Item → Pipeline**.
2. Имя, например `Task-Manager-LR04-CI`.
3. В разделе **Pipeline**:
   - Definition: **Pipeline script from SCM**;
   - SCM: **Git**;
   - Repository URL: адрес GitHub-репозитория `IPPRPO_LR04`
     (или локального bare-репозитория);
   - Branch Specifier: `*/main` (или ваша рабочая ветка);
   - Script Path: `Jenkinsfile`.
4. Сохранить и запустить **Build Now**.

Для приватного GitHub-репозитория предварительно добавьте Credentials
и выберите их в настройках SCM.

### Этапы Pipeline

| Stage | Что делает |
|---|---|
| Checkout | Получает исходный код (`checkout scm`) |
| Toolchain | Печатает версии Java, Maven, Git |
| Build and Verify | `mvn -B -ntp clean verify` — сборка, 14 модульных и 11 интеграционных тестов |
| Quality Gate (JaCoCo) | `mvn -B -ntp jacoco:check` — порог 60% строк |
| Generate Reports | HTML-отчёты Surefire и JaCoCo |

В блоке `post` публикуются результаты JUnit, HTML-отчёты Surefire и JaCoCo
(ссылки в боковой панели), покрытие для плагина JaCoCo, а также архивируются
отчёты, JAR и файлы с временем этапов.

### Отчёты в боковой панели Jenkins

После успешной сборки в левой панели появляются:

| Ссылка | Что показывает | Откуда |
|---|---|---|
| **Test Result** | число и статус тестов, история | шаг `junit` |
| **Surefire Report** | HTML-отчёт модульных тестов | `publishHTML` + HTML Publisher |
| **JaCoCo Coverage Report** | HTML-отчёт покрытия | `publishHTML` + HTML Publisher |
| **Coverage Report** | покрытие и график тренда | шаг `jacoco` + плагин JaCoCo |
| **Build Artifacts** | XML/HTML-отчёты и JAR | `archiveArtifacts` |

Шаги `publishHTML` и `jacoco` обёрнуты в `try/catch`: если соответствующий
плагин не установлен, сборка не падает, а в Console Output появляется
поясняющее сообщение. Для гарантированного появления ссылок установите
**HTML Publisher** и **JaCoCo** через Manage Jenkins → Plugins.

Если HTML-отчёт открывается, но выглядит пустым или без стилей, причина —
Jenkins Content Security Policy. Не отключайте защиту целиком; в Script Console
можно разрешить только inline-стили:

```groovy
System.setProperty("hudson.model.DirectoryBrowserSupport.CSP",
    "sandbox; default-src 'none'; img-src 'self'; style-src 'self' 'unsafe-inline'; script-src 'self'")
```

### Индивидуальное задание № 14 (часть 1): время этапов

В `Jenkinsfile` для каждого stage:

1. перед выполнением записывается `start = System.currentTimeMillis()`;
2. в `post { always { ... } }` вычисляется `duration`;
3. после завершения Pipeline в лог выводится сводка:

```text
=== Stage timing summary ===
Stage timing summary
Total: 57834 ms
Slowest stage: Build and Verify (45000 ms, 77.8%)
Checkout: 1234 ms (2.1%)
Toolchain: 2100 ms (3.6%)
Build and Verify: 45000 ms (77.8%)
Quality Gate (JaCoCo): 1500 ms (2.6%)
Generate Reports: 8000 ms (13.8%)
```

4. сводка сохраняется в артефакты:

- `stage-timings.txt` — человекочитаемый отчёт с итоговым временем и самым
  длительным этапом;
- `stage-timings.csv` — таблица `stage,duration_ms,percent` для анализа.

Файлы доступны на странице сборки в разделе **Artifacts** даже при неуспешной
сборке. По CSV удобно сравнивать несколько запусков, строить диаграммы и делать
вывод о том, какой этап самый затратный и какую долю он занимает.

### Локальная отладка quality gate (задание части 2)

Этап `Quality Gate (JaCoCo)` уже встроен в Jenkins Pipeline, чтобы второе
индивидуальное задание можно было отладить локально до переноса в GitHub Actions.

Проверка успешного сценария:

```bash
mvn -B -ntp jacoco:check
```

Проверка отрицательного сценария:

1. В `pom.xml` временно замените порог:

```xml
<minimum>0.60</minimum>
```

на

```xml
<minimum>0.99</minimum>
```

2. Запустите:

```bash
mvn -B -ntp jacoco:check
```

Ожидаемое сообщение:

```text
Rule violated for bundle task-manager-cicd:
lines covered ratio is 0.92, but expected minimum is 0.99
BUILD FAILURE
```

3. Верните `<minimum>0.60</minimum>` и перезапустите Pipeline — снова успех.

## GitHub Actions

### Первый push в репозиторий

В проекте уже настроен remote `origin` на локальный bare-репозиторий
`file:///D:/repos/IPPRPO_LR04.git` — он используется для локальной отладки
Jenkins Pipeline. Для GitHub добавьте отдельный remote `github`:

```bash
# первый коммит (если ещё не сделан)
git add .
git commit -m "LR04: Task Manager CI/CD (Jenkins + GitHub Actions)"
git branch -M main

# локальный bare-репозиторий для Jenkins
git push origin main

# GitHub
git remote add github https://github.com/ItsTimsi/IPPRPO_LR04.git
git push -u github main
```

Если имя GitHub-пользователя или репозитория отличается, замените URL
на фактический.

После push в GitHub:

1. Откройте вкладку **Actions** репозитория.
2. При необходимости разрешите Actions: **Settings → Actions → General**.
3. Убедитесь, что запустился Workflow **Java Application CI**.

### События запуска

| Событие | Когда срабатывает |
|---|---|
| `push` | push в `main` или `feature/**` |
| `pull_request` | создание/обновление PR в `main` |
| `workflow_dispatch` | ручной запуск, есть флажок `run_docker` |

### Что делает Workflow

1. Получает код (`actions/checkout@v7`).
2. Устанавливает JDK 21 Temurin и кеширует Maven (`actions/setup-java@v6`).
3. Печатает версии инструментов.
4. Выполняет `mvn -B -ntp clean verify`.
5. **Только для Pull Request** выполняет `mvn -B -ntp jacoco:check`.
6. Формирует HTML-отчёты Surefire и JaCoCo.
7. Публикует сводку покрытия в Job Summary.
8. Загружает артефакты:
   - `test-reports-windows` — XML/HTML-отчёты и JaCoCo;
   - `task-manager-jar` — исполняемый JAR.
9. При ручном запуске с `run_docker=true` собирает Docker-образ и выполняет
   smoke-test контейнера.

### Индивидуальное задание № 14 (часть 2): quality gate для Pull Request

В `.github/workflows/ci.yml` добавлен шаг:

```yaml
- name: Enforce JaCoCo quality gate (pull requests only)
  if: github.event_name == 'pull_request'
  shell: pwsh
  run: mvn -B -ntp jacoco:check
```

Логика:

- при создании или обновлении PR в `main` Workflow запускается автоматически;
- после успешной сборки и тестов выполняется проверка покрытия;
- если покрытие ниже 60% строк, шаг завершается ошибкой;
- PR получает красный статус проверки и не может быть слит без исправления;
- шаг `Publish coverage summary` добавляет в Job Summary таблицу с покрытием
  строк и ветвей.

Чтобы PR нельзя было слить без прохождения проверки, включите защиту ветки:
**Settings → Branches → Add branch protection rule** для `main`, затем
**Require status checks to pass before merging** и выберите check
**Build, unit and integration tests**. После этого красный quality gate
блокирует кнопку Merge.

#### Демонстрация успешного сценария

1. Убедитесь, что порог в `pom.xml` равен `0.60`.
2. Создайте ветку и PR:

```bash
git checkout -b feature/quality-gate-demo
git push -u github feature/quality-gate-demo
```

3. Откройте PR в `main`.
4. Workflow **Java Application CI** должен завершиться успешно,
   а в Summary появится покрытие около 92%.

#### Демонстрация отрицательного сценария

1. В `pom.xml` временно установите `<minimum>0.99</minimum>`.
2. Закоммитьте и отправьте изменения в ветку PR.
3. Workflow выполнит `jacoco:check` и завершится ошибкой:

```text
Rule violated for bundle task-manager-cicd:
lines covered ratio is 0.92, but expected minimum is 0.99
```

4. PR-проверка станет красной.
5. Верните `<minimum>0.60</minimum>`, сделайте commit и push — проверка снова
   станет зелёной.

## Контролируемые негативные сценарии

### 1. Падение теста

Временно измените ожидание в `TaskServiceTest`, например:

```java
assertEquals(TaskPriority.HIGH, created.priority());
```

вместо `NORMAL`. После push:

- Jenkins: stage **Build and Verify** завершается ошибкой,
  последующие stage пропускаются;
- GitHub Actions: Job **Build, unit and integration tests** завершается ошибкой;
- XML-отчёты и диагностические материалы всё равно публикуются благодаря
  `post { always { ... } }` и `if: always()`.

После демонстрации верните корректное ожидание.

### 2. Нарушение quality gate

Описано выше: порог `0.99` при фактическом покрытии `0.92`.

### 3. Отсутствующий JAR

Временно измените путь в `archiveArtifacts` (Jenkins) или в
`Upload executable JAR` (GitHub Actions) на несуществующий файл.
Jenkins покажет предупреждение/ошибку архивирования, а GitHub Actions
с `if-no-files-found: error` завершит шаг ошибкой.

## Возможные проблемы

| Проблема | Решение |
|---|---|
| `No such tool named jdk25` | Создайте JDK в Manage Jenkins → Tools или замените `jdk 'jdk25'` на фактическое имя |
| Pipeline ждёт агента | Добавьте метку `windows-java21-agent` узлу или замените `agent` на `agent any` |
| Нет ссылок JaCoCo/Surefire в панели | Установите плагины **HTML Publisher** и **JaCoCo**; при их отсутствии отчёты доступны в **Build Artifacts** |
| `checkout scm` не работает | Задание должно быть **Pipeline script from SCM**; для inline-скрипта используйте явный `git` step |
| Нет доступа к приватному репозиторию | Добавьте Credentials в Jenkins и выберите их в SCM |
| `mvn` не найден в Jenkins | Настройте Maven tool `maven3` или добавьте Maven в PATH службы Jenkins |
| Ошибки JaCoCo `Unsupported class file major version` | Используйте JaCoCo 0.8.15+ (в проекте уже 0.8.15) или запускайте тесты на JDK 21 |
| Локально только JRE, нет `javac` | Установите JDK 21 и задайте `JAVA_HOME` |
| **Surefire Report** открывается пустым | В `maven-surefire-report-plugin` 3.6.1 отчёт по умолчанию пишется в `target/reports/surefire.html`. В `pom.xml` заданы `outputDirectory=${project.reporting.outputDirectory}` и `outputName=surefire-report`, поэтому файл находится в `target/site/surefire-report.html`. Проверьте, что этап **Generate Reports** выполнился |
| `htmlpublisher.js: Cannot read properties of null (reading 'setAttribute')` | Скрипт HTML Publisher рассчитан на просмотр отчёта внутри iframe. При открытии HTML-файла напрямую `window.frameElement` равен `null`, ошибка в консоли безвредна; содержимое отчёта при этом отображается |
| HTML-отчёт без стилей или пустой | Проверьте CSP (см. раздел «Отчёты в боковой панели Jenkins») и что вместе с HTML опубликованы каталоги `css/`, `js/`, `images/` |

## Соответствие требованиям методички

- ✅ Базовый пример Task Manager из методички.
- ✅ REST API, модульные и интеграционные тесты (25 тестов).
- ✅ Jenkins Declarative Pipeline, Poll SCM, JUnit, JaCoCo HTML, архивирование JAR.
- ✅ GitHub Actions Workflow с `push`, `pull_request`, `workflow_dispatch`.
- ✅ JDK 21, кеширование Maven, артефакты GitHub Actions.
- ✅ Индивидуальное задание части 1 (вариант 14): фиксация времени этапов.
- ✅ Индивидуальное задание части 2 (вариант 14): quality gate для Pull Request.
- ✅ Негативные сценарии: падение теста и нарушение покрытия.

## Демонстрация варианта 14 в Pull Request

Ветка `feature/quality-gate-demo` используется для показа автоматического
контроля качества: при создании или обновлении Pull Request в `main` шаг
`Enforce JaCoCo quality gate (pull requests only)` выполняет
`mvn jacoco:check`. Успешный PR-run показывает покрытие в Job Summary,
а временное повышение порога до `0.99` переводит проверку в красный статус.
