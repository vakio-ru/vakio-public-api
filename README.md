# Документация по REST API и MQTT Vakio

Документация предназначена для интеграции приборов Vakio с системами умного дома.

## Содержание

- [MQTT API](#mqtt-api)
  - [Подключение прибора](#connect)
  - [Управление Vakio Base Smart / Window Smart](#basesmart)
  - [Управление Vakio OpenAir](#openair)
  - [Управление Vakio Atmosphere](#atmosphere)
  - [Управление Vakio Atmosphere 2.0](#atmosphere2)
  - [Управление Vakio CityAir (250, 500)](#cityair)
  - [Управление Vakio Vector](#vector)
  - [Управление Vakio SmartEx](#smartex)
- [REST API](#rest-api)
  - [Регистрация](#register)
  - [Получение данных о приборах](#info)
  - [Управление Vakio Base Smart / Window Smart](#restbasesmart)
  - [Управление Vakio OpenAir](#restopenair)
- [Интеграции с системами умных домов](#integrations)

---

## MQTT API

### <a name="connect"></a> Подключение прибора

1. Подключите телефон или компьютер к той же локальной сети, что и прибор. Если прибор ещё не настроен и раздаёт свой Wi-Fi, подключитесь к его точке доступа.
2. Откройте в браузере `http://<IP-прибора>`. В домашней сети IP прибора можно посмотреть в списке устройств роутера. В сети точки доступа прибора откройте `http://192.168.0.1` или `http://172.23.247.1` в зависимости от прошивки. Подходящий адрес указан как шлюз в сведениях о подключении к этой сети.
3. В веб-интерфейсе откройте настройки MQTT и выберите **Свой сервер**. Укажите адрес и порт брокера, логин и пароль, если они нужны, задайте свой топик и сохраните настройки. [Инструкция по подключению приборов по MQTT](https://vakio.ru/vakio-mqtt.pdf)

В примерах `+` обозначает топик из настроек, например `vakio`. При отправке команды подставьте своё имя и отключите `retain`. Для автообнаружения подключите интеграцию MQTT в Home Assistant к тому же брокеру и включите MQTT Discovery. [Настройка Home Assistant](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery)

#### Локальные имена (mDNS)

Когда прибор и телефон или компьютер находятся в одной локальной сети, веб-интерфейс можно открыть по имени `.local`. В таблице указано, с каких версий подтверждена поддержка этих адресов.

| Прибор | Прошивка | Адрес в браузере |
| :--- | :--- | :--- |
| OpenAir | С `2.0.4` | `http://openair.local` |
| KivSmart | С `2.0.4` | `http://kivsmart.local` |
| Atmosphere Sensair | С `2.0.0` | `http://atmosphere.local` |
| Atmosphere 2.0 | С `1.1.0` | `http://atmospherev2.local` |
| CityAir 500 | С `1.1.7` | `http://cityair500.local` |
| Vector | С `0.2.0` | `http://vector.local` |
| SmartEx | `1.2.1` с обновлённым веб-интерфейсом | `http://smartex.local` |

Если имя уже занято, прибор может добавить номер, например `openair1.local`. Если адрес `.local` не открывается, используйте IP прибора.

---

### <a name="basesmart"></a> Управление Vakio Base Smart / Window Smart

В прежних прошивках Vakio Base Smart / Window Smart (`1.2.1` и `1.3.8`) используются цифровые команды из таблиц ниже. [Команды и данные обновлённой прошивки](#basesmart-new)

#### <a name="basesystem"></a> Топик `+/system`

**Команды прибора PUBLISH (исходящие)**

*Регистрация прибора (отправляется при каждом подключении):*

```text
0601{"series":"esp32","subtype":"subtype","xtal_freq":"xtal_freq"}
0600061.2.1FF:FF:FF:FF:FF:FF
```

**Команды прибора SUBSCRIBE (входящие)**

| Команда | Описание |
| :--- | :--- |
| `0609` | Запустить обновление прибора |
| `0687` | Повтор регистрации (прибор отправит команды регистрации и сообщение `0685`) |
| `0608` | Сброс к заводским настройкам |

---

#### <a name="basemode"></a> Топик `+/mode`

**Команды прибора PUBLISH/SUBSCRIBE**

| Команда | Описание |
| :--- | :--- |
| `06000` | Выключить прибор |
| `06001` | Включить прибор |
| `06010` | Рекуперация лето |
| `06011` | Рекуперация зима |
| `06021` | Приток |
| `06022` | Приток MAX |
| `06031` | Вытяжка |
| `06032` | Вытяжка MAX |
| `06041` | Ночной режим |
| `0650X` | Скорость (X — от 1 до 7) |

---

#### <a name="basestate"></a> Топик `+/state`

Управление состоянием прибора (Вкл/Выкл).

| Команда | Описание |
| :--- | :--- |
| `on` | Включить |
| `off` | Выключить |

---

#### <a name="baseworkmode"></a> Топик `+/workmode`

Управление режимом прибора.

| Команда | Описание |
| :--- | :--- |
| `inflow` | Приток |
| `inflow_max` | Приток MAX |
| `recuperator` | Рекуперация лето |
| `winter` | Рекуперация зима |
| `outflow` | Вытяжка |
| `outflow_max` | Вытяжка MAX |
| `night` | Ночной |

---

#### <a name="basespeed"></a> Топик `+/speed`

Управление скоростью прибора.

Отправьте номер скорости от `1` до `7`.

#### <a name="basesmart-new"></a> Обновлённая прошивка Vakio Base Smart / Window Smart с версии 1.2.8

Приборы Vakio Base Smart / Window Smart публикуют состояние в `+/basesmart/<параметр>` и принимают команды в топиках с суффиксом `/set`. Эти топики проверены в версиях `1.2.8`, `1.2.9`, `2.0.10` и `2.0.11`.

| Параметр | Назначение | Значения |
| :--- | :--- | :--- |
| `on_off` | Питание | `on`, `off` |
| `speed`, `mode` | Заданная скорость и режим | Скорость от 1 до 7, режим — например, `recuperator` |
| `ledc_brightness` | Яркость подсветки | 0–100 % |
| `real_speed`, `real_mode`, `temperature_in` | Фактическая скорость, применённый режим и температура | Только чтение |

Например, отправьте `3` в `vakio/basesmart/speed/set`. Home Assistant через MQTT Discovery показывает и заданную, и фактическую скорость.

---

### <a name="openair"></a> Управление Vakio OpenAir

**OpenAir, прошивки `1.1.0`–`1.1.9`.** Поддерживаются JSON-объекты и массивы. [OpenAir и KivSmart с прошивкой 2.0.9](#openair-new)

#### <a name="openairsystem"></a> Топик `device/+/openair/system` \| `server/+/openair/system`

**PUBLISH (от прибора):** `device/+/openair/system`

*Регистрация:*

```json
{
  "type": "auth",
  "auth": {
    "device_mac": "FF:FF:FF:FF:FF:FF",
    "version": "1.1.1"
  },
  "device_subtype": {
    "exchange_type": "json",
    "series": "esp32",
    "subtype": "tmp8015-chip",
    "xtal_freq": "40"
  }
}
```

*Ошибка переохлаждения (1 — переохлаждение, 0 — норма):*

```json
{
  "errors": {
    "shutdown": 1
  }
}
```

**SUBSCRIBE (к прибору):** `server/+/openair/system`

*Температурный порог переохлаждения:*

```json
{
  "shutdown": {
    "limit": 0
  }
}
```

*Сброс настроек. Для настроек подключения используйте `wireless`, для параметров режима — `device`, для полного сброса — `all`.*

```json
{
  "reset": [
    { "device": "reset" }
  ]
}
```

*Обновление прошивки (для версий < 1.1.0):*

```json
{
  "firmware": [
    { "domain": "service.vakio.ru" },
    { "start": 1 }
  ]
}
```

*Обновление прошивки (с версии 1.1.0):*

```json
{
  "firmware": {
    "domain": "service.vakio.ru",
    "start": 1
  }
}
```

---

#### <a name="openairmode"></a> Топик `device/+/openair/mode` \| `server/+/openair/mode`

**PUBLISH (от прибора):** `device/+/openair/mode`

*Состояние (capabilities):*

```json
{
  "capabilities": {
    "mode": "manual",
    "on_off": "on",
    "speed": 1,
    "gate": 4
  }
}
```

*Настройки (settings). Пара `temperature_speed` задаёт температуру и скорость умного режима, `emerg_shunt` — температуру отключения клапана.*

```json
{
  "settings": {
    "temperature_speed": [20, 5],
    "emerg_shunt": 10,
    "gate": 4
  }
}
```

**SUBSCRIBE (к прибору):** `server/+/openair/mode`

*Управление (capabilities), с версии 1.1.0:*

```json
{
  "capabilities": {
    "mode": "manual",
    "on_off": "on",
    "speed": 1,
    "gate": 4
  }
}
```

*Настройка (settings). В умном режиме положение заслонки — 1–4, скорость — 1–5.*

```json
{
  "settings": {
    "gate": 1,
    "smart_speed": 1,
    "emerg_shunt": 5
  }
}
```

---

#### Остальные топики OpenAir

| Топик | Описание | Значения |
| :--- | :--- | :--- |
| <a name="openairstate"></a>`+/state` | Состояние (Вкл/Выкл) | `on`, `off` |
| <a name="openairworkmode"></a>`+/workmode` | Режим работы | `manual`, `super_auto` |
| <a name="openairspeed"></a>`+/speed` | Скорость | `0`-`5` |
| <a name="openairgate"></a>`+/gate` | Положение заслонки | `1`-`4` |
| <a name="openairtemp"></a>`+/temp` | Температура (внутренний датчик) | Пример: `20` |
| <a name="openairhud"></a>`+/hud` | Влажность (внутренний датчик) | Пример: `33` |

#### <a name="openair-new"></a> OpenAir и KivSmart, прошивка 2.0.9

Для OpenAir корень топиков — `+/openair`, для KivSmart — `+/kivsmart`. Добавьте к корню имя параметра из таблицы, а для записи — ещё и `/set`. Например, отправьте `4` в `vakio/kivsmart/gate/set` и прочитайте положение заслонки в `vakio/kivsmart/gate`.

| Параметр | Назначение | Значения |
| :--- | :--- | :--- |
| `on_off`, `gate` | Питание и положение заслонки | `on` / `off`, положение от 1 до 4 |
| `led_brightness` | Яркость подсветки | 0–100 % |
| `speed` | Скорость вентилятора, только OpenAir | 0–5 |
| `temperature`, `humidity` | Температура и влажность | °C и %, только чтение |

Home Assistant обнаруживает перечисленные датчики и органы управления автоматически. При работе со своим брокером режим `manual` или `smart` выбирается в веб-интерфейсе прибора.

---

### <a name="atmosphere"></a> Управление Vakio Atmosphere

**Прошивка `1.0.2`.** [Atmosphere Sensair с прошивкой 2.0.0](#atmosphere-sensair)

#### <a name="atmospheresystem"></a> Топик `+/system`

**PUBLISH (исходящие):**

*   Регистрация: `0701{"series":"esp8266","subtype":"subtype","xtal_freq":"xtal_freq"}`
*   Версия/MAC: `070007versionmacaddress`

**SUBSCRIBE (входящие):**

| Команда | Описание |
| :--- | :--- |
| `0709` | Запустить обновление |
| `0732X` | Вкл/Выкл светодиодов (X: 0/1) |
| `0731X` | Ротация дисплея (X: 0/1) |
| `0727X` | Режим подсветки (X: 0-ручная, 1-авто) |
| `0728XXX` | Яркость подсветки (XXX: 000-100) |
| `0708` | Сброс настроек |
| `0787` | Проверка онлайна |

#### Датчики

*   <a name="atmospheretemp"></a>`+/temp` — Температура (Пример: `20`)
*   <a name="atmospherehud"></a>`+/hud` — Влажность (Пример: `33`)
*   <a name="atmosphereco2"></a>`+/co2` — CO2 (Пример: `1000`)

#### <a name="atmosphere-sensair"></a> Atmosphere Sensair, прошивка 2.0.0

На своём брокере прибор публикует CO₂ в `+/co2` (ppm), температуру в `+/temp` (°C), влажность в `+/hum` (%). Для проверки связи отправьте `0787` в `+/system` — ответ `0785` придёт в тот же топик.

Home Assistant автоматически добавляет три датчика. Их конфигурации сохраняются на брокере (`retain=true`) в `homeassistant/sensor/sensair_<MAC>/<ключ>/config`, где MAC записан без двоеточий, а ключ — `co2`, `temp` или `hum`.

---

### <a name="atmosphere2"></a> Управление Vakio Atmosphere 2.0

**Atmosphere 2.0, прошивка `1.0.11`.** [Атмоферка 2.0, версия 2.0.5 (Погода)](#atmosphere-weather)

| Топик | Описание | Пример значения |
| :--- | :--- | :--- |
| `+/co2` | Углекислый газ (ppm) | `402` |
| `+/hum` | Влажность (%) | `31` |
| `+/temp` | Температура (°C) | `24` |
| `+/lux` | Освещенность (lux) | `131` |
| `+/atmosphere-v2/yellow` | Установка границы желтого цвета (ppm) | `1200` |
| `+/atmosphere-v2/red` | Установка границы красного цвета (ppm) | `1800` |
| `+/atmosphere-v2/bright_disp` | Установка яркости экрана (0-100) | `84` |
| `+/atmosphere-v2/bright_strip` | Установка яркости подсветки (0-100) | `10` |
| `+/atmosphere-v2/auto_bright` | Установка режима подсветки (0-ручной, 1-авто) | `1` |

В прошивке **1.1.0** Home Assistant обнаруживает четыре датчика и пять настроек из таблицы. Яркость задаётся от 1 до 100 %. После команды, например в `+/atmosphere-v2/bright_disp`, прибор публикует результат в `+/atmosphere-v2/bright_disp/state`.

#### <a name="atmosphere-weather"></a> Атмоферка 2.0, версия 2.0.5 (Погода)

Прошивка показывает погоду на экране прибора. В MQTT прибор использует имя `atmosphere-v2`. Home Assistant обнаруживает температуру, влажность, концентрацию CO₂ и цветовую зону.

| Топик | Назначение | Пример значения |
| :--- | :--- | :--- |
| `+/atmosphere-v2/co2_level` | CO₂, ppm | `850` |
| `+/atmosphere-v2/co2_zone` | Цветовая зона CO₂ | `green`, `yellow`, `red` |
| `+/atmosphere-v2/temperature`, `+/atmosphere-v2/humidity` | Температура и влажность | `24` °C, `45` % |
| `+/atmosphere-v2/disp_bright/set`, `+/atmosphere-v2/strip_bright/set` | Задать яркость экрана или ленты | `50` |
| `+/atmosphere-v2/strip_yellow/set`, `+/atmosphere-v2/strip_red/set` | Задать порог жёлтой или красной зоны, ppm | `1200`, `1800` |

**Освещённость.** В версии `2.0.5` датчик `lux` появляется в Home Assistant, но показания по MQTT не поступают.

---

### <a name="cityair"></a> Управление Vakio CityAir (250, 500)

**CityAir 250, прошивка `1.3.2`. CityAir 500, прошивка `1.2.3`.**

В таблицах ниже первый `+` — последние два байта MAC-адреса слитно (например, `A1B2`), второй — ваш топик. Заводской топик у 250 — `cityair`, у 500 — `vakio`.

#### Состояние и настройки

| Топик | Описание | Значения |
| :--- | :--- | :--- |
| <a name="cityair_lwt"></a>`+/+/lwt` | Статус LWT (только 250) | `Offline` при отключении |
| <a name="cityair_system"></a>`+/+/system` | Запрос настроек (только 250) | Отправить `GET` для получения данных |
| <a name="cityair_log"></a>`+/+/log` | Лог подключения | Версия, MAC, IP при подключении |
| <a name="cityair_state"></a>`+/+/state` | Состояние (Вкл/Выкл) | `on`, `off` (set: `+/+/state/set`) |
| <a name="cityair_ten_state"></a>`+/+/ten_state` | Состояние ТЭНа | `on`, `off` (set: `+/+/ten_state/set`) |
| <a name="cityair_damper_state"></a>`+/+/damper_state` | Состояние заслонки | `on`, `off` (set: `+/+/damper_state/set`) |
| <a name="cityair_target_temp"></a>`+/+/target_temp` | Целевая темп. ТЭНа | `10`..`25` °C (set: `+/+/target_temp/set`) |
| <a name="cityair_target_speed"></a>`+/+/target_speed` | Целевая скорость | `1`..`7` (set: `+/+/target_speed/set`) |

#### Данные и датчики (Publish)

| Топик | Описание | Значения |
| :--- | :--- | :--- |
| <a name="cityair_speed"></a>`+/+/speed` | Скорость вентилятора | 250 — мощность 0–100 %, 500 — ступень 0–7 |
| <a name="cityair_in_temp"></a>`+/+/in_temp` | Температура на входе | `-55`..`+125` °C |
| <a name="cityair_out_temp"></a>`+/+/out_temp` | Температура на выходе | `-55`..`+125` °C |
| <a name="cityair_damper"></a>`+/+/damper` | Положение заслонки | `closed`, `opened`, `opens`, `closes` |
| <a name="cityair_filter"></a>`+/+/filter` | Наработка фильтра | В часах |
| <a name="cityair_odometer"></a>`+/+/odometer` | Общий пробег | В часах |
| <a name="cityair_error"></a>`+/+/error` | Ошибки | `no` — норма. Общие коды — `temp_hot`, `temp_cold`, `stop_hot`, `stop_cold`. Примеры для 250 — `ds18_bus`, `ds18_lack`, для 500 — `fan`, `fire` |

#### Управление (Subscribe)

| Топик | Команда |
| :--- | :--- |
| <a name="cityair_reset_error"></a>`+/+/reset_error` | Сброс ошибок (любое значение) |
| <a name="cityair_reset_filter"></a>`+/+/reset_filter` | Сброс фильтра (любое значение) |
| <a name="cityair_update"></a>`+/+/update` | Обновление прошивки (любое значение) |

CityAir 250 публикует в Home Assistant конфигурацию органов управления и датчиков, включая подключённые внешние модули. Для CityAir 500 с прошивкой `1.2.3` топики указывают в Home Assistant вручную.

---

### <a name="vector"></a> Управление Vakio Vector

**Базовый протокол с версии `0.1.8`.** [Изменения в прошивке 0.2.8](#vector-new)

Топики: `device/+/vector/mode` (от прибора), `server/+/vector/mode` (к прибору).

#### Команды capabilities

| Параметр | Описание | Значения/Пример |
| :--- | :--- | :--- |
| `on_off` | Вкл/Выкл | `on`, `off` |
| `speed` | Скорость | `1`-`7` |
| `heat` | Подогрев выхода | `5`-`30` °C |
| `mode` | Режим работы | `manual`, `smart` |
| `blow` | Режим продувки | `on`, `off` |
| `stepper` | Состояние заслонки (только чтение) | `0` (открывается), `1` (открыта), `2` (закрывается), `3` (закрыта) |

**Пример отправки:**

```json
{"capabilities": {"on_off": "on", "speed": 3}}
```

#### Команды settings

| Параметр | Описание | Значения |
| :--- | :--- | :--- |
| `disp_bright` | Яркость экрана | `5`-`100` % |
| `disp_mode` | Авто-яркость | `on`, `off` |
| `disp_rotate` | Поворот экрана | `0` (портрет), `1` (портрет инверт.), `2` (горизонт.), `3` (горизонт. инверт.) |
| `disp_wakeup` | Пробуждение экрана | `on`, `off` |
| `always_on` | Постоянно включенный экран | `on`, `off` |
| `heater_state` | Работа нагревателя | `on`, `off` |
| `blow_time` | Время продувки | `1`-`10` мин |
| `sens_co2` | Наличие датчика CO2 | `on`, `off` (только чтение) |

#### <a name="vector-new"></a> Vector, прошивка 0.2.8

В `server/+/vector/mode` доступны сброс ошибок — `{"capabilities":{"reset_error":"on"}}` и поиск датчиков температуры — `{"settings":{"search_ds":1}}`. Допустимая скорость в этой версии — 0–7, поворот экрана на своём брокере — 0–2.

Home Assistant обнаруживает питание, скорость, уставку нагрева, настройки экрана и входную температуру. Температура публикуется отдельно в `+/vector/temp`.

---

### <a name="smartex"></a> Управление Vakio SmartEx

**Прошивки `1.1.17` и `1.2.1`.** Прибор публикует состояние в `<корень>/<параметр>` и принимает команды в `<корень>/<параметр>/set`.

Корень — `<MAC4>/<топик>`. `<MAC4>` — последние два байта MAC-адреса, `<топик>` по умолчанию — `smartex`. Например, отправьте `3` в `A1B2/smartex/fan1_speed/set` и прочитайте заданную скорость в `A1B2/smartex/fan1_speed`.

| Параметр после корня | Назначение | Значения |
| :--- | :--- | :--- |
| `state` | Питание прибора | `on`, `off` |
| `fan1_state`, `fan2_state`, `fan3_state` | Включение отдельных вентиляторов | `on`, `off` |
| `fan1_speed`, `fan2_speed`, `fan3_speed` | Ступень вентилятора в Home Assistant | 1–7 для первых двух, 1–3 для третьего |
| `temp` | Температура | °C, только чтение |
| `hud` (1.1.17), `hum` (1.2.1) | Влажность | %, только чтение |
| `error`, `error_reset` | Состояние ошибки и команда сброса | Читайте `error`, для сброса отправьте `1` в `error_reset/set` |

Home Assistant обнаруживает питание, вентиляторы и датчики.

В прошивке `1.1.17` Discovery указывает для влажности `hum`, а показания приходят в `hud`. При ручной настройке датчика используйте `<MAC4>/<топик>/hud`. В `1.2.1` и в конфигурации, и в публикациях используется `hum`.

---

## REST API

Открытый API для интеграции (требуется доступ в интернет).

### <a name="register"></a> Регистрация

1.  Скачайте приложение **Vakio Smart Control** (App Store / Google Play).
2.  Зарегистрируйтесь и подтвердите Email.
3.  Отправьте письмо на <developer@vakio.ru> с темой "Регистрация индивидуального API", укажите Email, имя и телефон аккаунта.
4.  Получите данные для авторизации (`client_id`, `client_secret`).

---

### Авторизация

#### Получение токена по паролю

**POST** `https://api.vakio.ru/oauth/token`

*Headers:* `Content-Type: application/json`

```json
{
  "client_id": "<client_id>",
  "client_secret": "<client_secret>",
  "grant_type": "password",
  "username": "<your_email>",
  "password": "<your_password>"
}
```

#### Обновление токена (Refresh Token)

**POST** `https://api.vakio.ru/oauth/token`

```json
{
  "client_id": "<client_id>",
  "client_secret": "<client_secret>",
  "grant_type": "refresh_token",
  "refresh_token": "<your_refresh_token>"
}
```

*Успешный ответ:*
```json
{
  "access_token": "f33e31633a2d70c29ef13adef639c36dc1445a93",
  "expires_in": 86400,
  "token_type": "Bearer",
  "scope": null,
  "refresh_token": "24bbee6297ee59d3b25e145da758cdf2b6504f39f"
}
```

---

### <a name="info"></a> Получение данных о приборах

#### Список всех устройств

**GET** `https://api.vakio.ru/devices`

*Headers:*
```text
Content-Type: application/json
Authorization: Bearer <token>
```

*Пример ответа:*
```json
{
    "code": 200,
    "content": [
        {
            "id": 19,
            "device_name": "Мой прибор 1",
            "device_type": {
                "name": "Vakio Plus Series",
                "slug": "vakio-window-plus"
            },
            "capabilities": {
                "on_off": "off",
                "mode": "inflow",
                "speed": "5"
            },
            "properties": {
                "humidity": 24,
                "temperature": 24.5
            }
        }
    ]
}
```

#### Данные об одном устройстве

**GET** `https://api.vakio.ru/devices/{DEVICE_ID}`

---

### <a name="restbasesmart"></a> Управление Vakio Base Smart / Window Smart

**PUT** `https://api.vakio.ru/devices/{DEVICE_ID}`

*Body:*
```json
{
  "capabilities": [
    { "instance": "mode", "value": "inflow" },
    { "instance": "speed", "value": "3" },
    { "instance": "on_off", "value": "on" }
  ]
}
```

**Типы данных:**
*   **Режимы (`mode`):** `inflow`, `outflow`, `recuperator`, `inflow_max`, `outflow_max`, `night`.
*   **Скорость (`speed`):** `1` - `7`.
*   **Вкл/Выкл (`on_off`):** `on`, `off`.

---

### <a name="restopenair"></a> Управление OpenAir

**PUT** `https://api.vakio.ru/devices/{DEVICE_ID}`

*Body:*
```json
{
  "capabilities": [
    { "instance": "mode", "value": "manual" },
    { "instance": "speed", "value": "3" },
    { "instance": "gate", "value": "1" },
    { "instance": "on_off", "value": "on" }
  ]
}
```

**Типы данных:**
*   **Режимы (`mode`):** `manual`, `smart_auto`.
*   **Скорость (`speed`):** `0` - `5`.
*   **Заслонка (`gate`):** `1` - `4` (не работает при скорости > 0).
*   **Вкл/Выкл (`on_off`):** `on`, `off`.

---

## <a name="integrations"></a> Интеграции с системами умных домов

### Home Assistant
*   [VAKIO Smart Series](https://github.com/vakio-ru/vakio_base_smart)
*   [VAKIO Openair](https://github.com/vakio-ru/vakio_openair)
*   [VAKIO Atmosphere](https://github.com/vakio-ru/vakio_atmosphere)
*   [VAKIO Kiv Smart](https://github.com/vakio-ru/vakio_kiv)

### MajorDOMO
*   [Smart-устройства](https://github.com/vakio-ru/vakio_smart_control)

### Sprut.hub (от партнеров)
*   [VAKIO Smart Series + Wirenboard](https://comf.life/kak-dobavit-rekuperator-vakio-v-umnyj-dom-wirenboard-yandeks-alisu-apple-home-spruthub.html)
