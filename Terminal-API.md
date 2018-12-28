# General
API uses a WebSocket connection to communicate by messages in JSON-format. Each message is an array with one or more messages, where each message has the next format:

    {
      "topic": string with the message topic
      "data": message data, format depends on message topic
    }

## Workflow

The first message from a newly connected client to the service must be a message with the authorization request. Any other messages may be sent only after successful authorization. If the service will receive any message before - the client connection will be terminated.

# Messages

## Authorization 

The message has topic `auth`. Client message provides accounts credentials to requests the authorization process for the connection. The service message reports about authorization status. If the authorization process will be failed for any reason - service will close client connection.

### Request

    {
      "topic": "auth",
      "data": {
        "login": string with user login,
        "password": string with user password
      }
    }

### Response

    {
      "topic": "auth",
      "data": true, if the connection is authenticated, or false if not
    }

## Error

Service sends a message with error to notify clients about an abstract error.

    {
      "topic": "error",
      "data": string with error description
    }

## Security list 

To access the security list to receive market data, or to trade, the client has to send a request for security list. Service responds with actual security list and sends an update each time when the list is changed.

### Request

    {
      "topic": "securityList",
      "data": null
    }

### Response

Exchanges:

    {
      "topic": "exchangeList",
      "data": {
        unique exchange ID, string: {
          "name": string with an official non-localized name of the exchange
        }
      }
    }

Securities:

    {
      "topic": "securityList",
      "data": {
        unique exchange ID, string: {
          string with unique security ID for a given exchange: {
            "isActive": true, if the security is active or false otherwise,
            "type": "currencyPair",
            "name": string with a verbose security name,
            "baseCurrency": string with base currency (existent only if type is "currencyPair"),
            "quoteCurrency": string with quote currency (existent only if type is "currencyPair")
          },
          string with unique security ID for a given exchange: null if security is removed from the exchange
        }
      }
    }

#### Example

    [
      {
        "topic": "exchangeList",
        "data": {
          "binance": {
            "name": "Binance"
          }
        }
      },
      {
        "topic": "securityList",
        "data": {
          "binance": {
            "btc_eur": {
              "isActive": true,
              "type": "currencyPair",
              "name": "BTC/EUR",
              "baseCurrency": "BTC",
              "quoteCurrency": "EUR"
            },
            "btc_usd": null
          }
        }
      }
    ]

