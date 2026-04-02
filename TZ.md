# 📋 Техническое задание для ИИ: Консольное приложение на Go для Finam Trade API

## 1. Общие сведения

```yaml
Проект: FinamTradeCLI
Язык: Go 1.26+
Тип: CLI-приложение
API: Finam Trade API REST v1
Базовый URL: https://api.finam.ru
Rate Limit: 200 запросов/минута
```

**Цель**: Создать модульное консольное приложение для полного взаимодействия с брокерским API Финам. При создании использовать официальную документацию: https://tradeapi.finam.ru/docs/rest/

---

## 2. Аутентификация и конфигурация

```yaml
Аутентификация:
  - Тип: JWT-токен в заголовке `Authorization: Bearer <token>`
  - Получение токена: через личный кабинет Финам
  - Хранение: переменная окружения `FINAM_API_TOKEN` или зашифрованный config-файл

Конфигурация (~/.finamtrade/config.yaml):
  api:
    base_url: "https://api.finam.ru"
    timeout: 30s
    retry_max: 3
    retry_delay: 1s
  account:
    default_id: "12345"
  output:
    format: "table"  # table|json|csv
    decimal_precision: 2
  logging:
    level: "info"    # debug|info|warn|error
```

---

## 3. Зависимости (по возможности стараться обходиться стандартной бибилотекой Go):

```go
require (
    github.com/spf13/cobra         // CLI framework
    github.com/spf13/viper         // Config management
    github.com/stretchr/testify    // Testing
)
```
---

## 4. AuthService: Аутентификация

### 4.1. Создание сессии (получение токена)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/v1/sessions` | Создание сессии (резерв) |

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/sessions \
  --request POST \
  --header 'Content-Type: application/json' \
  --header 'Authorization: YOUR_SECRET_TOKEN' \
  --data '{
  "secret": ""
}'
```

**Пример ответа**:
```json
{
  "token": "string"
}
```

### 4.2. Получение деталей токена

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/v1/sessions/details` | Расшифровка данных из токена |

**Пример использования в CLI**:
```bash
$ finamtrade auth token-info
```

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/sessions/details \
  --request POST \
  --header 'Content-Type: application/json' \
  --header 'Authorization: YOUR_SECRET_TOKEN' \
  --data '{
  "token": ""
}'
```

**Пример ответа**:
```json
{
  "createdAt": "2026-03-29T10:17:53.908Z",
  "expiresAt": "2026-03-29T10:17:53.908Z",
  "mdPermissions": [
    {
      "quoteLevel": "QUOTE_LEVEL_UNSPECIFIED",
      "delayMinutes": 1,
      "mic": "string",
      "country": "string",
      "continent": "string",
      "worldwide": true
    }
  ],
  "accountIds": [
    "string"
  ],
  "readonly": true
}
```

---

## 5. AccountsService: Управление счетами

### 5.1. Получение информации по счёту

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/accounts/{accountId}` | Баланс, позиции, доступные средства |

**CLI-команда**:
```bash
$ finamtrade account info --account=ACC001
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "accountId": "string",
  "type": "string",
  "status": "string",
  "equity": {
    "value": "string"
  },
  "unrealizedProfit": {
    "value": "string"
  },
  "positions": [
    {
      "symbol": "string",
      "quantity": {
        "value": "string"
      },
      "averagePrice": {
        "value": "string"
      },
      "currentPrice": {
        "value": "string"
      },
      "maintenanceMargin": {
        "value": "string"
      },
      "dailyPnl": {
        "value": "string"
      },
      "unrealizedPnl": {
        "value": "string"
      }
    }
  ],
  "cash": [
    {
      "currencyCode": "string",
      "units": "string",
      "nanos": 1
    }
  ],
  "portfolioMc": {
    "availableCash": {
      "value": "string"
    },
    "initialMargin": {
      "value": "string"
    },
    "maintenanceMargin": {
      "value": "string"
    }
  },
  "portfolioMct": {},
  "portfolioForts": {
    "availableCash": {
      "value": "string"
    },
    "moneyReserved": {
      "value": "string"
    }
  },
  "openAccountDate": "2026-03-29T10:17:53.908Z",
  "firstTradeDate": "2026-03-29T10:17:53.908Z",
  "firstNonTradeDate": "2026-03-29T10:17:53.908Z"
}
```

### 5.2. Получение истории сделок

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/accounts/{accountId}/trades` | `limit`, `interval.startTime`, `interval.endTime` | История исполненных сделок |

**CLI-команды**:
```bash
# Последние 50 сделок
$ finamtrade account trades --account=ACC001 --limit=50

# Сделки за период
$ finamtrade account trades --account=ACC001 \
    --from=2026-03-01T00:00:00Z \
    --to=2026-03-29T23:59:59Z \
    --limit=100

# Экспорт в CSV
$ finamtrade account trades --account=ACC001 --format=csv --output=trades.csv
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/trades?limit=1&interval.startTime=&interval.endTime=' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "trades": [
    {
      "tradeId": "string",
      "symbol": "string",
      "price": {
        "value": "string"
      },
      "size": {
        "value": "string"
      },
      "side": "SIDE_UNSPECIFIED",
      "timestamp": "2026-03-29T10:17:53.908Z",
      "orderId": "string",
      "accountId": "string",
      "comment": "string"
    }
  ]
}
```

### 5.3. Получение истории транзакций

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/accounts/{accountId}/transactions` | `limit`, `interval.startTime`, `interval.endTime` | История денежных операций |

**CLI-команды**:
```bash
# Последние транзакции
$ finamtrade account transactions --account=ACC001 --limit=20

# Только депозиты/выводы
$ finamtrade account transactions --account=ACC001 \
    --category=DEPOSIT,WITHDRAWAL \
    --from=2026-01-01T00:00:00Z
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/transactions?limit=1&interval.startTime=&interval.endTime=' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "transactions": [
    {
      "id": "string",
      "category": "string",
      "timestamp": "2026-03-29T10:17:53.908Z",
      "symbol": "string",
      "change": {
        "currencyCode": "string",
        "units": "string",
        "nanos": 1
      },
      "trade": {
        "size": {
          "value": "string"
        },
        "price": {
          "value": "string"
        },
        "accruedInterest": {
          "value": "string"
        }
      },
      "transactionCategory": "OTHERS",
      "transactionName": "string",
      "changeQty": {
        "value": "string"
      }
    }
  ]
}
```

---

## 6. AssetsService: Справочники инструментов

### 6.1. Список всех доступных инструментов

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/assets` | Список доступных инструментов |

**CLI-команды**:
```bash
# Все доступные инструменты
$ finamtrade assets available 
```

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/assets \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "assets": [
    {
      "symbol": "string",
      "id": "string",
      "ticker": "string",
      "mic": "string",
      "isin": "string",
      "type": "string",
      "name": "string",
      "isArchived": true
    }
  ]
}
```

### 6.2. Список всех инструментов

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/assets/all` | `cursor`, `only_active`, `only_disabled` | Пагинированный список инструментов |

**CLI-команды**:
```bash
# Все активные инструменты
$ finamtrade assets list --active --limit=100

# Пагинация
$ finamtrade assets list --cursor=12345 --limit=50
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/assets/all?cursor=&onlyActive=true&onlyDisabled=true' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "assets": [
    {
      "symbol": "string",
      "id": "string",
      "ticker": "string",
      "mic": "string",
      "isin": "string",
      "type": "string",
      "name": "string",
      "isArchived": true
    }
  ],
  "nextCursor": "string"
}
```

### 6.3. Детали инструмента

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/assets/{symbol}` | `accountId` | Полная информация об инструменте |

**CLI-команда**:
```bash
$ finamtrade assets info --symbol=SBER@TQBR
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/assets/{symbol}?accountId=' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "board": "string",
  "id": "string",
  "ticker": "string",
  "mic": "string",
  "isin": "string",
  "type": "string",
  "name": "string",
  "decimals": 1,
  "minStep": "string",
  "lotSize": {
    "value": "string"
  },
  "expirationDate": {
    "year": 1,
    "month": 1,
    "day": 1
  },
  "quoteCurrency": "string"
}
```

### 6.4. Торговые параметры инструмента

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/assets/{symbol}/params` | `accountId` | Параметры торговли: маржа, комиссии, лимиты |

**CLI-команда**:
```bash
$ finamtrade assets params --symbol=SiM5@FUT
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/assets/{symbol}/params?accountId=' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "accountId": "string",
  "tradeable": true,
  "longable": {
    "value": "NOT_AVAILABLE",
    "haltedDays": 1
  },
  "shortable": {
    "value": "NOT_AVAILABLE",
    "haltedDays": 1
  },
  "longRiskRate": {
    "value": "string"
  },
  "longCollateral": {
    "currencyCode": "string",
    "units": "string",
    "nanos": 1
  },
  "shortRiskRate": {
    "value": "string"
  },
  "shortCollateral": {
    "currencyCode": "string",
    "units": "string",
    "nanos": 1
  },
  "longInitialMargin": {
    "currencyCode": "string",
    "units": "string",
    "nanos": 1
  },
  "shortInitialMargin": {
    "currencyCode": "string",
    "units": "string",
    "nanos": 1
  },
  "isTradable": true,
  "priceType": "UNKNOWN"
}
```

### 6.5. Торговое расписание

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/assets/{symbol}/schedule` | Расписание торгов по дням недели |

**CLI-команда**:
```bash
$ finamtrade assets schedule --symbol=SBER@TQBR
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/assets/{symbol}/schedule' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "sessions": [
    {
      "type": "string",
      "interval": {
        "startTime": "2026-03-29T14:55:09.814Z",
        "endTime": "2026-03-29T14:55:09.814Z"
      }
    }
  ]
}
```

### 6.6. Опционы на базовый актив

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/assets/{underlyingSymbol}/options` | `root`, `expirationDate.year`, `expirationDate.month`, `expirationDate.day` | Список опционов для базового актива |

**CLI-команда**:
```bash
$ finamtrade assets options --underlying=SBER@TQBR
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/assets/{underlyingSymbol}/options?root=&expirationDate.year=1&expirationDate.month=1&expirationDate.day=1' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "options": [
    {
      "symbol": "string",
      "type": "TYPE_UNSPECIFIED",
      "contractSize": {
        "value": "string"
      },
      "tradeFirstDay": {
        "year": 1,
        "month": 1,
        "day": 1
      },
      "tradeLastDay": {
        "year": 1,
        "month": 1,
        "day": 1
      },
      "strike": {
        "value": "string"
      },
      "multiplier": {
        "value": "string"
      },
      "expirationFirstDay": {
        "year": 1,
        "month": 1,
        "day": 1
      },
      "expirationLastDay": {
        "year": 1,
        "month": 1,
        "day": 1
      }
    }
  ]
}
```

### 6.7. Список бирж

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/exchanges` | Справочник бирж (MIC-коды) |

**CLI-команда**:
```bash
$ finamtrade assets exchanges
```

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/exchanges \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "exchanges": [
    {
      "mic": "string",
      "name": "string"
    }
  ]
}
```

### 6.8. Статус рынка (торговые часы)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/assets/clock` | Текущий статус торговых сессий |

**CLI-команда**:
```bash
$ finamtrade assets clock
```

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/assets/clock \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "timestamp": "2026-03-29T14:55:09.814Z"
}
```

---

## 7. MarketDataService: Рыночные данные

### 7.1. Исторические свечи (OHLCV)

| Метод | Эндпоинт | Параметры | Описание |
|-------|----------|-----------|----------|
| `GET` | `/v1/instruments/{symbol}/bars` | `timeframe`, `interval.startTime`, `interval.endTime` | Котировки в виде свечей |

**Параметры таймфреймов**: `1m`, `5m`, `15m`, `1h`, `1d`, `1w`, `1M`

**CLI-команды**:
```bash
# Дневные свечи за месяц
$ finamtrade market bars --symbol=SBER@TQBR --tf=1d \
    --from=2026-02-29T00:00:00Z \
    --to=2026-03-29T23:59:59Z

# Минутные свечи
$ finamtrade market bars --symbol=SiM5@FUT --tf=1m

# Экспорт в CSV для анализа
$ finamtrade market bars --symbol=SBER@TQBR --tf=1h \
    --from=2026-03-01T00:00:00Z \
    --format=csv --output=sber_hourly.csv
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/instruments/{symbol}/bars?timeframe=TIME_FRAME_UNSPECIFIED&interval.startTime=&interval.endTime=' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "bars": [
    {
      "timestamp": "2026-03-30T13:57:41.071Z",
      "open": {
        "value": "string"
      },
      "high": {
        "value": "string"
      },
      "low": {
        "value": "string"
      },
      "close": {
        "value": "string"
      },
      "volume": {
        "value": "string"
      }
    }
  ]
}
```

### 7.2. Биржевой стакан (Order Book)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/instruments/{symbol}/orderbook` | Текущий стакан заявок |

**CLI-команда**:
```bash
$ finamtrade market orderbook --symbol=SBER@TQBR
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/instruments/{symbol}/orderbook' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "orderbook": {
    "rows": [
      {
        "price": {
          "value": "string"
        },
        "sellSize": {
          "value": "string"
        },
        "buySize": {
          "value": "string"
        },
        "action": "ACTION_UNSPECIFIED",
        "mpid": "string",
        "timestamp": "2026-03-30T13:57:41.071Z"
      }
    ]
  }
}
```

### 7.3. Последняя котировка

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/instruments/{symbol}/quotes/latest` | Текущая цена, объём, изменение |

**CLI-команда**:
```bash
$ finamtrade market quote --symbol=SBER@TQBR
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/instruments/{symbol}/quotes/latest' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "quote": {
    "symbol": "string",
    "timestamp": "2026-03-30T13:57:41.071Z",
    "ask": {
      "value": "string"
    },
    "askSize": {
      "value": "string"
    },
    "bid": {
      "value": "string"
    },
    "bidSize": {
      "value": "string"
    },
    "last": {
      "value": "string"
    },
    "lastSize": {
      "value": "string"
    },
    "volume": {
      "value": "string"
    },
    "turnover": {
      "value": "string"
    },
    "open": {
      "value": "string"
    },
    "high": {
      "value": "string"
    },
    "low": {
      "value": "string"
    },
    "close": {
      "value": "string"
    },
    "change": {
      "value": "string"
    },
    "option": {
      "openInterest": {
        "value": "string"
      },
      "impliedVolatility": {
        "value": "string"
      },
      "theoreticalPrice": {
        "value": "string"
      },
      "delta": {
        "value": "string"
      },
      "gamma": {
        "value": "string"
      },
      "theta": {
        "value": "string"
      },
      "vega": {
        "value": "string"
      },
      "rho": {
        "value": "string"
      }
    }
  }
}
```

### 7.4. Последние сделки (Time & Sales)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/instruments/{symbol}/trades/latest` | Лента последних сделок |

**CLI-команда**:
```bash
$ finamtrade market trades --symbol=SBER@TQBR
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/instruments/{symbol}/trades/latest' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "symbol": "string",
  "trades": [
    {
      "tradeId": "string",
      "mpid": "string",
      "timestamp": "2026-03-30T13:57:41.071Z",
      "price": {
        "value": "string"
      },
      "size": {
        "value": "string"
      },
      "side": "SIDE_UNSPECIFIED"
    }
  ]
}
```

---

## 8. OrdersService: Торговые заявки

### 8.1. Список активных заявок

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/accounts/{accountId}/orders` | Все активные заявки счёта |

**CLI-команда**:
```bash
$ finamtrade order list --account=ACC001
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/orders' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "orders": [
    {
      "orderId": "string",
      "execId": "string",
      "status": "ORDER_STATUS_UNSPECIFIED",
      "order": {
        "accountId": "string",
        "symbol": "string",
        "quantity": {
          "value": "string"
        },
        "side": "SIDE_UNSPECIFIED",
        "type": "ORDER_TYPE_UNSPECIFIED",
        "timeInForce": "TIME_IN_FORCE_UNSPECIFIED",
        "limitPrice": {
          "value": "string"
        },
        "stopPrice": {
          "value": "string"
        },
        "stopCondition": "STOP_CONDITION_UNSPECIFIED",
        "legs": [
          {
            "symbol": "string",
            "quantity": {
              "value": "string"
            },
            "side": "SIDE_UNSPECIFIED"
          }
        ],
        "clientOrderId": "string",
        "validBefore": "VALID_BEFORE_UNSPECIFIED",
        "comment": "string"
      },
      "transactAt": "2026-03-31T10:28:29.388Z",
      "acceptAt": "2026-03-31T10:28:29.388Z",
      "withdrawAt": "2026-03-31T10:28:29.388Z",
      "initialQuantity": {
        "value": "string"
      },
      "executedQuantity": {
        "value": "string"
      },
      "remainingQuantity": {
        "value": "string"
      },
      "sltpOrder": {
        "accountId": "string",
        "symbol": "string",
        "side": "SIDE_UNSPECIFIED",
        "quantitySl": {
          "value": "string"
        },
        "slPrice": {
          "value": "string"
        },
        "limitPrice": {
          "value": "string"
        },
        "quantityTp": {
          "value": "string"
        },
        "tpPrice": {
          "value": "string"
        },
        "tpGuardSpread": {
          "value": "string"
        },
        "tpSpreadMeasure": "TP_SPREAD_MEASURE_UNDEFINED",
        "clientOrderId": "string",
        "validBefore": "VALID_BEFORE_UNSPECIFIED",
        "validExpiryTime": "2026-03-31T10:28:29.388Z",
        "comment": "string"
      }
    }
  ]
}
```

### 8.2. Создание заявки

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/v1/accounts/{accountId}/orders` | Выставить новую заявку |

**CLI-команды**:
```bash
# Лимитная заявка на покупку
$ finamtrade order create \
    --account=ACC001 \
    --symbol=SBER@TQBR \
    --side=buy \
    --type=limit \
    --qty=50 \
    --price=254.00 \
    --tif=day \
    --comment="Покупка на поддержке"

# Рыночная заявка на продажу
$ finamtrade order create \
    --account=ACC001 \
    --symbol=SBER@TQBR \
    --side=sell \
    --type=market \
    --qty=100 \
    --tif=ioc

# Стоп-лосс заявка
$ finamtrade order create \
    --account=ACC001 \
    --symbol=SBER@TQBR \
    --side=sell \
    --type=stop \
    --qty=50 \
    --stop-price=245.00 \
    --stop-condition=last \
    --comment="Стоп-лосс"
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/orders' \
  --request POST \
  --header 'Content-Type: application/json' \
  --header 'Authorization: YOUR_SECRET_TOKEN' \
  --data '{
  "symbol": "",
  "quantity": {
    "value": ""
  },
  "side": "SIDE_UNSPECIFIED",
  "type": "ORDER_TYPE_UNSPECIFIED",
  "timeInForce": "TIME_IN_FORCE_UNSPECIFIED",
  "limitPrice": {
    "value": ""
  },
  "stopPrice": {
    "value": ""
  },
  "stopCondition": "STOP_CONDITION_UNSPECIFIED",
  "legs": [
    {
      "symbol": "",
      "quantity": {
        "value": ""
      },
      "side": "SIDE_UNSPECIFIED"
    }
  ],
  "clientOrderId": "",
  "validBefore": "VALID_BEFORE_UNSPECIFIED",
  "comment": ""
}'
```

**Пример ответа**:
```json
{
  "orderId": "string",
  "execId": "string",
  "status": "ORDER_STATUS_UNSPECIFIED",
  "order": {
    "accountId": "string",
    "symbol": "string",
    "quantity": {
      "value": "string"
    },
    "side": "SIDE_UNSPECIFIED",
    "type": "ORDER_TYPE_UNSPECIFIED",
    "timeInForce": "TIME_IN_FORCE_UNSPECIFIED",
    "limitPrice": {
      "value": "string"
    },
    "stopPrice": {
      "value": "string"
    },
    "stopCondition": "STOP_CONDITION_UNSPECIFIED",
    "legs": [
      {
        "symbol": "string",
        "quantity": {
          "value": "string"
        },
        "side": "SIDE_UNSPECIFIED"
      }
    ],
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "comment": "string"
  },
  "transactAt": "2026-03-31T10:28:29.388Z",
  "acceptAt": "2026-03-31T10:28:29.388Z",
  "withdrawAt": "2026-03-31T10:28:29.388Z",
  "initialQuantity": {
    "value": "string"
  },
  "executedQuantity": {
    "value": "string"
  },
  "remainingQuantity": {
    "value": "string"
  },
  "sltpOrder": {
    "accountId": "string",
    "symbol": "string",
    "side": "SIDE_UNSPECIFIED",
    "quantitySl": {
      "value": "string"
    },
    "slPrice": {
      "value": "string"
    },
    "limitPrice": {
      "value": "string"
    },
    "quantityTp": {
      "value": "string"
    },
    "tpPrice": {
      "value": "string"
    },
    "tpGuardSpread": {
      "value": "string"
    },
    "tpSpreadMeasure": "TP_SPREAD_MEASURE_UNDEFINED",
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "validExpiryTime": "2026-03-31T10:28:29.388Z",
    "comment": "string"
  }
}
```

### 8.3. Получение заявки по ID

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/accounts/{accountId}/orders/{orderId}` | Детали конкретной заявки |

**CLI-команда**:
```bash
$ finamtrade order get --account=ACC001 --order-id=ORD-12345
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/orders/{orderId}' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "orderId": "string",
  "execId": "string",
  "status": "ORDER_STATUS_UNSPECIFIED",
  "order": {
    "accountId": "string",
    "symbol": "string",
    "quantity": {
      "value": "string"
    },
    "side": "SIDE_UNSPECIFIED",
    "type": "ORDER_TYPE_UNSPECIFIED",
    "timeInForce": "TIME_IN_FORCE_UNSPECIFIED",
    "limitPrice": {
      "value": "string"
    },
    "stopPrice": {
      "value": "string"
    },
    "stopCondition": "STOP_CONDITION_UNSPECIFIED",
    "legs": [
      {
        "symbol": "string",
        "quantity": {
          "value": "string"
        },
        "side": "SIDE_UNSPECIFIED"
      }
    ],
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "comment": "string"
  },
  "transactAt": "2026-03-31T10:28:29.388Z",
  "acceptAt": "2026-03-31T10:28:29.388Z",
  "withdrawAt": "2026-03-31T10:28:29.388Z",
  "initialQuantity": {
    "value": "string"
  },
  "executedQuantity": {
    "value": "string"
  },
  "remainingQuantity": {
    "value": "string"
  },
  "sltpOrder": {
    "accountId": "string",
    "symbol": "string",
    "side": "SIDE_UNSPECIFIED",
    "quantitySl": {
      "value": "string"
    },
    "slPrice": {
      "value": "string"
    },
    "limitPrice": {
      "value": "string"
    },
    "quantityTp": {
      "value": "string"
    },
    "tpPrice": {
      "value": "string"
    },
    "tpGuardSpread": {
      "value": "string"
    },
    "tpSpreadMeasure": "TP_SPREAD_MEASURE_UNDEFINED",
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "validExpiryTime": "2026-03-31T10:28:29.388Z",
    "comment": "string"
  }
}
```

### 8.4. Отмена заявки

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `DELETE` | `/v1/accounts/{accountId}/orders/{orderId}` | Отменить активную заявку |

**CLI-команда**:
```bash
$ finamtrade order cancel --account=ACC001 --order-id=ORD-12345
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/orders/{orderId}' \
  --request DELETE \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа при успехе**:
```json
{
  "orderId": "string",
  "execId": "string",
  "status": "ORDER_STATUS_UNSPECIFIED",
  "order": {
    "accountId": "string",
    "symbol": "string",
    "quantity": {
      "value": "string"
    },
    "side": "SIDE_UNSPECIFIED",
    "type": "ORDER_TYPE_UNSPECIFIED",
    "timeInForce": "TIME_IN_FORCE_UNSPECIFIED",
    "limitPrice": {
      "value": "string"
    },
    "stopPrice": {
      "value": "string"
    },
    "stopCondition": "STOP_CONDITION_UNSPECIFIED",
    "legs": [
      {
        "symbol": "string",
        "quantity": {
          "value": "string"
        },
        "side": "SIDE_UNSPECIFIED"
      }
    ],
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "comment": "string"
  },
  "transactAt": "2026-03-31T10:28:29.388Z",
  "acceptAt": "2026-03-31T10:28:29.388Z",
  "withdrawAt": "2026-03-31T10:28:29.388Z",
  "initialQuantity": {
    "value": "string"
  },
  "executedQuantity": {
    "value": "string"
  },
  "remainingQuantity": {
    "value": "string"
  },
  "sltpOrder": {
    "accountId": "string",
    "symbol": "string",
    "side": "SIDE_UNSPECIFIED",
    "quantitySl": {
      "value": "string"
    },
    "slPrice": {
      "value": "string"
    },
    "limitPrice": {
      "value": "string"
    },
    "quantityTp": {
      "value": "string"
    },
    "tpPrice": {
      "value": "string"
    },
    "tpGuardSpread": {
      "value": "string"
    },
    "tpSpreadMeasure": "TP_SPREAD_MEASURE_UNDEFINED",
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "validExpiryTime": "2026-03-31T10:28:29.388Z",
    "comment": "string"
  }
}
```

### 8.5. Создание SL/TP заявки (Stop-Loss / Take-Profit)

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/v1/accounts/{accountId}/sltp-orders` | Условная заявка со стоп-лоссом и/или тейк-профитом |

**CLI-команды**:
```bash
# SL/TP для длинной позиции
$ finamtrade order sltp \
    --account=ACC001 \
    --symbol=SBER@TQBR \
    --side=sell \
    --qty-sl=50 \
    --sl-price=245.00 \
    --qty-tp=50 \
    --tp-price=270.00 \
    --tp-guard-spread=0.50 \
    --tp-spread-measure=absolute \
    --comment="Защита позиции"

# Только стоп-лосс
$ finamtrade order sltp \
    --account=ACC001 \
    --symbol=SBER@TQBR \
    --side=sell \
    --qty-sl=100 \
    --sl-price=240.00 \
    --comment="Только стоп-лосс"
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/accounts/{accountId}/sltp-orders' \
  --request POST \
  --header 'Content-Type: application/json' \
  --header 'Authorization: YOUR_SECRET_TOKEN' \
  --data '{
  "symbol": "",
  "side": "SIDE_UNSPECIFIED",
  "quantitySl": {
    "value": ""
  },
  "slPrice": {
    "value": ""
  },
  "limitPrice": {
    "value": ""
  },
  "quantityTp": {
    "value": ""
  },
  "tpPrice": {
    "value": ""
  },
  "tpGuardSpread": {
    "value": ""
  },
  "tpSpreadMeasure": "TP_SPREAD_MEASURE_UNDEFINED",
  "clientOrderId": "",
  "validBefore": "VALID_BEFORE_UNSPECIFIED",
  "validExpiryTime": "",
  "comment": ""
}'
```

**Пример ответа при успехе**:
```json
{
  "orderId": "string",
  "execId": "string",
  "status": "ORDER_STATUS_UNSPECIFIED",
  "order": {
    "accountId": "string",
    "symbol": "string",
    "quantity": {
      "value": "string"
    },
    "side": "SIDE_UNSPECIFIED",
    "type": "ORDER_TYPE_UNSPECIFIED",
    "timeInForce": "TIME_IN_FORCE_UNSPECIFIED",
    "limitPrice": {
      "value": "string"
    },
    "stopPrice": {
      "value": "string"
    },
    "stopCondition": "STOP_CONDITION_UNSPECIFIED",
    "legs": [
      {
        "symbol": "string",
        "quantity": {
          "value": "string"
        },
        "side": "SIDE_UNSPECIFIED"
      }
    ],
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "comment": "string"
  },
  "transactAt": "2026-03-31T10:28:29.388Z",
  "acceptAt": "2026-03-31T10:28:29.388Z",
  "withdrawAt": "2026-03-31T10:28:29.388Z",
  "initialQuantity": {
    "value": "string"
  },
  "executedQuantity": {
    "value": "string"
  },
  "remainingQuantity": {
    "value": "string"
  },
  "sltpOrder": {
    "accountId": "string",
    "symbol": "string",
    "side": "SIDE_UNSPECIFIED",
    "quantitySl": {
      "value": "string"
    },
    "slPrice": {
      "value": "string"
    },
    "limitPrice": {
      "value": "string"
    },
    "quantityTp": {
      "value": "string"
    },
    "tpPrice": {
      "value": "string"
    },
    "tpGuardSpread": {
      "value": "string"
    },
    "tpSpreadMeasure": "TP_SPREAD_MEASURE_UNDEFINED",
    "clientOrderId": "string",
    "validBefore": "VALID_BEFORE_UNSPECIFIED",
    "validExpiryTime": "2026-03-31T10:28:29.388Z",
    "comment": "string"
  }
}
```

---

## 9. ReportsService: Отчёты

### 9.1. Генерация отчёта

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/v1/report` | Запрос на генерацию отчёта |

**CLI-команда**:
```bash
# Отчёт по сделкам за квартал
$ finamtrade report generate \
    --account=ACC001 \
    --form=LONG \
    --from=2026-01-01T00:00:00Z \
    --to=2026-03-31T23:59:59Z
```

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/report \
  --request POST \
  --header 'Content-Type: application/json' \
  --header 'Authorization: YOUR_SECRET_TOKEN' \
  --data '{
  "dateRange": {
    "dateBegin": "",
    "dateEnd": ""
  },
  "reportForm": "REPORT_FORM_UNKNOWN",
  "accountId": ""
}'
```

**Пример ответа**:
```json
{
  "reportId": "string"
}
```

### 9.2. Статус генерации отчёта

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/report/{reportId}/info` | Проверка статуса и получение ссылки на скачивание |

**CLI-команда**:
```bash
$ finamtrade report info --report-id=RPT-20260329-001
```

**Пример запроса** (curl только для примера):
```bash
curl 'https://api.finam.ru/v1/report/{reportId}/info' \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа при успехе**:
```json
{
  "info": {
    "reportId": "string",
    "status": "NOT_FOUND",
    "dateRange": {
      "dateBegin": "2026-03-31T10:28:29.388Z",
      "dateEnd": "2026-03-31T10:28:29.388Z"
    },
    "reportForm": "REPORT_FORM_UNKNOWN",
    "accountId": "string",
    "url": "string"
  }
}
```

---

## 10. UsageMetricsService: Метрики использования

### 10.1. Текущие метрики запросов

| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/v1/usage` | Статистика использования API: количество запросов, лимиты |

**CLI-команда**:
```bash
$ finamtrade metrics usage
```

**Пример запроса** (curl только для примера):
```bash
curl https://api.finam.ru/v1/usage \
  --header 'Authorization: YOUR_SECRET_TOKEN'
```

**Пример ответа**:
```json
{
  "quotas": [
    {
      "name": "string",
      "limit": "string",
      "remaining": "string",
      "resetTime": "2026-03-31T10:28:29.388Z"
    }
  ]
}
```

---

## 11. Нефункциональные требования

```yaml
Производительность:
  - Конкурентность: до 10 параллельных запросов через worker pool
  - Кэширование: справочники инструментов (5-15 мин), котировки (1-5 сек)
  - Rate limiting: автоматическая пауза при приближении к лимиту 200/мин
  - Retry logic: экспоненциальная задержка при 429/5xx ошибках

Надёжность:
  - Все запросы логируются с уровнем DEBUG (токены маскируются)
  - Обработка ошибок: понятные сообщения пользователю, коды выхода
  - Валидация: проверка параметров до отправки запроса
  - Graceful shutdown: завершение активных запросов при Ctrl+C

Безопасность:
  - Токен: только в памяти или зашифрованном config-файле
  - Логи: автоматическая маскировка чувствительных данных
  - Конфиг: поддержка .env
  - Валидация входных данных: защита от injection

Тестируемость:
  - Модульные тесты: ≥70% покрытия бизнес-логики
  - Интеграционные тесты: моки HTTP-клиента с тестовыми ответами
  - Примеры: папка /examples с рабочими сценариями
  - Mock-сервер: опциональный тестовый endpoint для разработки

Документация:
  - README: быстрое начало, примеры команд, конфигурация
  - Godoc: комментарии к публичным функциям и структурам
  - CLI help: --help для каждой подкоманды с примерами
  - CHANGELOG: версионирование и история изменений
```

---

## 12. Примеры CLI-команд (полный справочник)

```bash
# === AUTH ===
$ finamtrade auth token-info                    # Детали текущего токена

# === ACCOUNT ===
$ finamtrade account info --account=ACC001
$ finamtrade account trades --account=ACC001 --limit=50
$ finamtrade account trades --account=ACC001 \
    --from=2026-03-01T00:00:00Z --to=2026-03-29T23:59:59Z --limit=100
$ finamtrade account transactions --account=ACC001 --limit=20
$ finamtrade account transactions --account=ACC001 \
    --category=DEPOSIT,WITHDRAWAL \
    --from=2026-01-01T00:00:00Z --to=2026-03-29T23:59:59Z

# === ASSETS ===
$ finamtrade assets available
$ finamtrade assets list --active --limit=100   # Список инструментов
$ finamtrade assets info --symbol=SBER@TQBR     # Детали инструмента
$ finamtrade assets params --symbol=SiM5@FUT    # Торговые параметры
$ finamtrade assets schedule --symbol=SBER@TQBR # Расписание торгов
$ finamtrade assets options --underlying=SBER@TQBR
$ finamtrade assets exchanges                   # Список бирж
$ finamtrade assets clock                       # Статус рынка

# === MARKET DATA ===
$ finamtrade market bars --symbol=SBER@TQBR --tf=1d
$ finamtrade market bars --symbol=SBER@TQBR --tf=1h \
    --from=2026-03-29T00:00:00Z --to=2026-03-29T23:59:59Z \
    --format=csv --output=sber.csv
$ finamtrade market orderbook --symbol=SBER@TQBR
$ finamtrade market quote --symbol=SBER@TQBR
$ finamtrade market trades --symbol=SBER@TQBR

# === ORDERS ===
$ finamtrade order list --account=ACC001
$ finamtrade order get --account=ACC001 --order-id=ORD-12345

# Создание заявок:
$ finamtrade order create \
    --account=ACC001 --symbol=SBER@TQBR --side=buy \
    --type=limit --qty=50 --price=254.00 --tif=day \
    --client-order-id=MY-001 --comment="Покупка"

$ finamtrade order create \
    --account=ACC001 --symbol=SBER@TQBR --side=sell \
    --type=market --qty=100 --tif=ioc

$ finamtrade order create \
    --account=ACC001 --symbol=SBER@TQBR --side=sell \
    --type=stop --qty=50 --stop-price=245.00 \
    --stop-condition=last

# Управление:
$ finamtrade order cancel --account=ACC001 --order-id=ORD-12345
$ finamtrade order cancel-all --account=ACC001

# SL/TP:
$ finamtrade order sltp \
    --account=ACC001 --symbol=SBER@TQBR --side=sell \
    --qty-sl=50 --sl-price=245.00 \
    --qty-tp=50 --tp-price=270.00 \
    --tp-guard-spread=0.50 --tp-spread-measure=absolute

# === REPORTS ===
$ finamtrade report generate \
    --account=ACC001 --form=LONG \
    --from=2026-01-01T00:00:00Z --to=2026-03-31T23:59:59Z
$ finamtrade report info --report-id=RPT-20260329-001
$ finamtrade report download --report-id=RPT-20260329-001 --output=./reports/

# === METRICS ===
$ finamtrade metrics usage                      # Статистика запросов

# === УТИЛИТЫ ===
$ finamtrade config show                        # Показать текущую конфигурацию
$ finamtrade config set api.timeout=60s         # Изменить параметр
$ finamtrade --version                          # Версия приложения
$ finamtrade --help                             # Общая справка
$ finamtrade order create --help                # Справка по подкоманде
```

---

## 13. Критерии приёмки

- [ ] **Функциональность**: Все команды из раздела 12 выполняются без ошибок при валидных входных данных
- [ ] **Аутентификация**: При невалидном/просроченном токене возвращается понятная ошибка, а не panic
- [ ] **Rate Limiting**: При приближении к лимиту 200 запросов/мин происходит автоматическая пауза с логированием
- [ ] **Обработка ошибок**: Ошибки 400/401/404/429/5xx обрабатываются с понятными сообщениями и кодами выхода
- [ ] **Форматы вывода**: Все команды поддерживают форматы: `text` (таблица), `json`, `csv`
- [ ] **Логирование**: Все запросы/ответы логируются на уровне DEBUG, чувствительные данные маскируются
- [ ] **Тесты**: Покрыто юнит-тестами ≥70% бизнес-логики, есть интеграционные тесты с моками
- [ ] **Документация**: README с примерами, `--help` для всех команд, godoc на публичные функции
- [ ] **Сборка**: `go build` без предупреждений, кросс-компиляция под Linux/Windows/macOS
- [ ] **Безопасность**: Токен не попадает в логи, поддержка .env-файлов, валидация входных данных

---
