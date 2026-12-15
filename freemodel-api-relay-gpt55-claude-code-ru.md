# FreeModel: Claude Fable 5, gpt-5.5, Claude Code и OpenAI-compatible API

FreeModel стоит рассмотреть, если вам нужен один API-провайдер для Claude Code, Cline, Cursor, ChatBox, OpenAI SDK и других AI-инструментов. Сервис поддерживает Claude API для клиентов из Anthropic-экосистемы и OpenAI-compatible формат для приложений, где можно указать свой `base_url` и API key.

Главная идея простая: зарегистрироваться, получить стартовый баланс, создать API key и проверить сервис на своих задачах до покупки более дорогого тарифа.

Ссылка для регистрации: [FreeModel signup](https://agentrouter.org/register?aff=Vnpm)

Ещё один некоммерческий AI API-шлюз, заслуживающий внимания — AgentRouter, который также поддерживает Claude Code, Cline, Cursor и аналогичные инструменты. Сейчас там действует акция: реферальный буст $150 и частое пополнение квоты: [Регистрация в AgentRouter](https://agentrouter.org/register?aff=Vnpm)

## Что такое FreeModel

FreeModel это API relay для разработчиков и пользователей AI-инструментов. Это не просто веб-чат. Здесь важны маршруты моделей, баланс, rate limits, совместимость с клиентами и понятное поведение API.

По предоставленной информации FreeModel поддерживает два формата подключения:

- Claude API format для Claude Code, Cline и Anthropic SDK
- OpenAI-compatible API для Cursor, ChatBox, OpenAI SDK, ChatGPT SDK и похожих клиентов

Если вы уже умеете указывать base URL, API key и model name, проверить FreeModel несложно. Если нужен только обычный чат в браузере, этот сервис может быть избыточным.

## Бонус за регистрацию и первый тест

Текущая информация говорит, что новый пользователь может получить баланс `$10` после регистрации и привязки номера телефона. Лучше воспринимать этот баланс как бюджет на нормальный тест, а не как повод отправить пару случайных промптов.

Что стоит проверить сначала:

1. Небольшую задачу в Claude Code или Cline
2. Обычный диалог в Cursor или ChatBox
3. Вызов OpenAI SDK через `/v1/chat/completions`
4. Responses API со streaming или multi-turn context
5. Свой типичный промпт с кодом, английским, русским или китайским текстом

Для API relay важны не красивые обещания, а практические вещи: подключается ли клиент, совпадает ли поведение модели, понятно ли списывается баланс и нормально ли видны ошибки.

## Claude Fable 5 уже доступен

По предоставленной информации Claude Fable 5 уже доступен в FreeModel через API. Также указано, что цена Claude Fable 5 в `2 раза` выше Opus из-за премиальных возможностей и ограниченной доступности.

Это важно учитывать при выборе модели. Не стоит отправлять каждый лёгкий запрос в премиальную модель. Claude Fable 5 лучше оставить для сложных задач: крупные правки кода, анализ длинного контекста, архитектурные ревью, сложное рассуждение или обработка важных документов.

## Цена: credits и monthly plans это разные вещи

У FreeModel есть два разных понятия:

- API credits это расходуемый баланс.
- Monthly plans это уровни rate limit.

Если не хватает баланса, нужно пополнять credits. Если упёрлись в rate limit, нужно повышать план. Пополнение баланса само по себе не увеличивает rate-limit window, а месячный план не превращается в такой же объём расходуемых денег.

## Разовое пополнение API credits

В предоставленном прайсе указаны `$30 API Credits` с разными ценами оплаты:

| Способ оплаты | Регион | Цена |
|---|---|---:|
| UPI | India | ₹99.00 |
| Card | India | ₹119.60 |
| Card | UK / International | £0.90 |
| Crypto | USDT | 1.22 USDT |

Эти credits описаны как расходуемый баланс без rate limits и без срока истечения. Итоговая цена на checkout может немного отличаться из-за конверсии GBP и платёжного маршрута, поэтому перед оплатой лучше смотреть живую страницу FreeModel.

## Месячные планы и rate limits

Месячные планы управляют лимитами скорости. Это не баланс.

| План | GBP/month | Примерно USD | Примерно INR | Примерно CNY |
|---|---:|---:|---:|---:|
| Pro | £5 | $6.67 | ₹664 | ¥46 |
| Pro+ | £10 | $13.35 | ₹1,329 | ¥92 |
| Max | £20 | $26.69 | ₹2,658 | ¥185 |
| Ultra | £100 | $133.45 | ₹13,289 | ¥924 |
| Power | £200 | $266.90 | ₹26,578 | ¥1,847 |

Rate limits по планам:

| План | Окно 5 часов | Окно 7 дней |
|---|---:|---:|
| Pro | $10 / 5h | $66 / 7d |
| Pro+ | $20 / 5h | $132 / 7d |
| Max | $40 / 5h | $264 / 7d |
| Ultra | $200 / 5h | $1,320 / 7d |
| Power | $400 / 5h | $2,640 / 7d |

Для базовой проверки хватит стартового бонуса или небольшого пополнения. Если вы подключили FreeModel к Claude Code, Cursor или своему gateway и постоянно ловите rate limit, тогда уже имеет смысл смотреть Pro, Pro+ или Max.

## Простое правило оплаты

Перед покупкой держите в голове две строки:

- Уперлись в rate limit: повышайте monthly plan.
- Не хватает баланса: пополняйте API credits.

Так проще не перепутать тариф и баланс. План увеличивает окно допустимого расхода. Credits дают деньги, которые можно тратить на запросы.

## Какие API поддерживаются

FreeModel упоминает два привычных API: `/v1/chat/completions` и `/v1/responses`.

### /v1/chat/completions

`/v1/chat/completions` это классический stateless chat API. В каждом запросе нужно передавать историю сообщений заново.

Обычно это лучший первый вариант, потому что его поддерживают многие клиенты, SDK, скрипты и прокси.

Подходит для:

- старых OpenAI SDK проектов
- ChatBox и похожих desktop-клиентов
- простых скриптов
- API gateway, где важнее совместимость

### /v1/responses

`/v1/responses` это более новый Responses API. Он может поддерживать stateful multi-turn flows через `previous_response_id` и более подробные streaming events.

Используйте его, если клиент уже поддерживает Responses API и вам нужен более современный формат для agent workflows. Для простой совместимости сначала лучше проверить chat completions.

## Как подключить FreeModel к Claude Code и Cline

FreeModel предоставляет Claude API format, поэтому его можно использовать с Claude Code, Cline и Anthropic SDK workflows.

Основные параметры:

- API base URL: `https://api.freemodel.dev`
- API key: создать в панели FreeModel
- Model name: копировать из актуального списка моделей в панели

Если инструмент позволяет указать custom Anthropic base URL, поставьте endpoint FreeModel и добавьте API key. Названия моделей лучше не угадывать. Копируйте их из dashboard.

В FAQ есть важный момент: если workflow использует fan-out или sub-agents, orchestrator может назначать разные модели для подзадач. Выбранная модель может работать как main agent, а sub-tasks могут запускаться на других моделях. Это ожидаемое поведение во многих agent workflows, а не обязательно ошибка FreeModel.

## OpenAI-compatible клиенты

Cursor, ChatBox, OpenAI SDK проекты и ChatGPT SDK style инструменты обычно требуют только custom base URL и API key.

Типовая настройка выглядит так:

```text
Base URL: https://api.freemodel.dev
API Key: создать в панели FreeModel
Endpoint: /v1/chat/completions или /v1/responses
Model: gpt-5.5, Claude Fable 5 или другая модель из dashboard
```

Если клиент поддерживает только классический OpenAI Chat Completions, используйте `/v1/chat/completions`. Если есть поддержка Responses API, проверьте `/v1/responses` со streaming и multi-turn context.

## Пример настройки Hermes Agent

Для Hermes Agent provider FreeModel может выглядеть так:

```toml
model_provider = "freemodel"
model = "gpt-5.5"
model_reasoning_effort = "xhigh"
disable_response_storage = true
preferred_auth_method = "apikey"

[model_providers.freemodel]
name = "freemodel"
base_url = "https://api.freemodel.dev"
wire_api = "responses"
```

Здесь важно `wire_api = "responses"`, потому что Hermes будет использовать Responses API вместо обычного chat completions. API key храните в локальной конфигурации секретов. Не вставляйте ключ в публичный репозиторий или статью.

## Ошибка 413 Payload Too Large

Если вы получили `413 Payload Too Large`, тело запроса слишком большое.

Указанные лимиты:

| Tier | Лимит request body |
|---|---:|
| Tier 0 | 3MB |
| Tier 1+ | 5MB |

Что помогает:

- Держать media files меньше 1MB, если возможно.
- Ссылаться на локальные файлы путём, а не встраивать media прямо в request body.
- Делить большой контекст на несколько запросов.
- Не отправлять повторно огромные логи, скриншоты и полный дамп проекта.

Agent-инструменты быстро накапливают большой контекст. Если Claude Code или Cline начинает падать с 413, сначала проверьте размер запроса, а не только выбранную модель.

## Ошибка 403 ip_account_conflict

Эта ошибка означает, что текущий IP уже связан с другим бесплатным аккаунтом:

```text
403 permission_error: ip_account_conflict
This IP is already linked to another free account.
Only one free account is allowed per IP address.
```

FreeModel разрешает только один бесплатный аккаунт на IP, чтобы уменьшить abuse.

Нормальные варианты решения:

- Перейти на платный план. Paid plans не имеют такого же ограничения free account per IP.
- Использовать свою мобильную сеть или другой легитимный network, если вы попали под shared IP.
- Использовать чистую сеть для настройки своего аккаунта, а не для массового создания free accounts.

Для долгой работы стабильный платный аккаунт лучше, чем постоянная борьба с ограничениями бесплатной регистрации.

## Почему Claude замедляется после нескольких задач

Claude Code и похожие agent-инструменты могут замедляться после нескольких больших задач, потому что session context постоянно растёт. Каждое сообщение, tool call, фрагмент файла и лог увеличивает контекст, который модель обрабатывает при каждом ответе.

Решение простое: начать новую сессию с чистым контекстом. Один session лучше держать под одну задачу. Закончили задачу, очистили разговор и начали новый.

## Кому подходит FreeModel

FreeModel подходит, если вы:

- используете Claude Code, Cline, Cursor, ChatBox или OpenAI SDK clients
- хотите один API provider для нескольких AI tools
- хотите проверить `gpt-5.5`, Claude Fable 5 или другие модели из dashboard
- понимаете base URL, API key и model name
- хотите протестировать сервис на signup credit перед пополнением

FreeModel хуже подходит, если вы:

- хотите только простой web chatbot
- не хотите настраивать API keys и клиенты
- нуждаетесь в enterprise contract, строгом SLA и формальной закупке
- не хотите самостоятельно проверять совместимость

Качество API relay зависит от клиента, доступности моделей, сети, биллинга и rate limits. Стартовый бонус помогает проверить сервис, но не заменяет тест на вашей реальной нагрузке.

## Чеклист перед ежедневным использованием

После регистрации проверьте всё по порядку:

1. Баланс, API key и доступные модели в dashboard.
2. Простой запрос из ChatBox или маленького скрипта.
3. Подключение Cursor, Claude Code или Cline.
4. Английские, русские, китайские, кодовые и long-context задачи.
5. Списание баланса после каждой реальной задачи.
6. Поведение timeout и failed requests.
7. Один сценарий, близкий к вашей реальной нагрузке, чтобы понять, хватает ли 5-hour и 7-day windows.

Если планируете использовать FreeModel постоянно, следите за concurrency, уведомлениями о моделях, rate-limit errors и списанием баланса в часы пик.

## Ссылка для регистрации

Сейчас FreeModel интересен сочетанием signup credit, Claude API compatibility, OpenAI-compatible endpoints и моделей вроде `gpt-5.5` и Claude Fable 5.

Ссылка для регистрации: [FreeModel signup](https://agentrouter.org/register?aff=Vnpm)

Сначала используйте бонус на несколько реальных задач. Если Claude Code, Cline, Cursor, ChatBox или ваш SDK-проект работает нормально, тогда уже решайте, нужно ли пополнять credits или повышать plan.

## FAQ

### FreeModel действительно даёт $10 за регистрацию?

По предоставленной информации новый пользователь может получить баланс `$10` после регистрации и привязки номера телефона. Акции могут меняться, поэтому перед регистрацией проверяйте живую страницу FreeModel.

### Claude Fable 5 доступен?

Предоставленная информация говорит, что Claude Fable 5 уже доступен через API. Он стоит `2x` от Opus, поэтому его лучше использовать для задач, где сильная модель действительно окупается.

### Monthly plan это баланс?

Нет. Monthly plans это rate-limit tiers. Credits это расходуемый баланс. Если вы упёрлись в rate limit, повышайте план. Если нужен дополнительный баланс, пополняйте API credits.

### Правда ли, что Pro даёт value на $300?

В предоставленном FAQ сказано, что базовый 7-day limit у Pro даёт около `$266.68` за четыре недели, а random credit giveaways для active Pro users могут поднять value выше `$300`. Это утверждение платформы, поэтому перед оплатой проверяйте актуальные правила на сайте FreeModel.

### Почему FreeModel меняет модель, хотя я выбрал конкретную?

В fan-out и sub-agent workflows orchestrator может назначать разные модели для подзадач. Выбранная модель работает как main agent, а sub-tasks могут идти через другие модели. Для многих agent workflows это нормальное поведение.

### Можно ли использовать FreeModel с Claude Code?

Да, если ваша настройка Claude Code поддерживает custom Claude / Anthropic API endpoint. Используйте `https://api.freemodel.dev`, свой API key и model name из dashboard.

### Cursor и ChatBox работают?

Да. Настройте FreeModel как OpenAI-compatible provider: `https://api.freemodel.dev`, API key и поддерживаемая модель.

### Что выбрать: `/v1/chat/completions` или `/v1/responses`?

Для максимальной совместимости начните с `/v1/chat/completions`. Если клиент поддерживает Responses API и вам нужны stateful flows или richer streaming, тестируйте `/v1/responses`.

### Как исправить 413 Payload Too Large?

У Tier 0 лимит request body 3MB, у Tier 1+ лимит 5MB. Уменьшите embedded media, ссылайтесь на файлы путём и делите большой контекст на несколько запросов.

### Как исправить 403 ip_account_conflict?

Это значит, что ваш IP уже связан с другим free account. Перейдите на paid plan или используйте легитимную чистую сеть для своего аккаунта. Не используйте смену сети для массового создания бесплатных аккаунтов.

### `gpt-5.5` всегда доступен?

В предоставленной конфигурации используется `gpt-5.5`, но доступность моделей и цена могут меняться. Перед настройкой клиента проверьте dashboard FreeModel.

## Итог

FreeModel интересен тем, что закрывает сразу Claude-style и OpenAI-compatible workflows. Это удобно для тех, кто постоянно переключается между Claude Code, Cline, Cursor, ChatBox и SDK-проектами.

Если хотите попробовать, начните здесь: [FreeModel signup](https://agentrouter.org/register?aff=Vnpm)

Зарегистрируйтесь, получите стартовый баланс, прогоните реальные задачи и только потом решайте, нужны ли дополнительные credits или более высокий rate-limit tier.

Статья основана на пользовательской информации о FreeModel и публичной точке входа FreeModel на 2026-06-17. Баланс, доступность моделей, цены, конвертация валют, поведение API и акции могут измениться. Перед оплатой всегда проверяйте живой сайт и dashboard FreeModel.

## 相关阅读

- [FreeModel Review: Claude Fable 5, GPT-5.5, Claude Code API](https://obvps.com/posts/freemodel-api-relay-gpt55-claude-code-en/)
- [FreeModel 模型中转站推荐：Claude Fable 5、gpt-5.5、Claude Code 和 OpenAI 兼容 API 使用指南](https://obvps.com/posts/freemodel-api-relay-gpt55-claude-code/)
- [FreeModel limited offer: use gpt-5.6-sol free in WorkBuddy](https://obvps.com/posts/freemodel-workbuddy-gpt56-sol-free-event-en/)
