##### Table of Contents  
[General](#general)  
[Messages](#messages)  
[Messages / Authorization](#messages.authorization)  
[Messages / Error](#messages.error)  
[Messages / Securities](#messages.securities)  



<a name="general"/>

# General

API uses a WebSocket connection to communicate by messages in JSON-format. Each server message is an array with one or more messages. A client can send only one message in one frame. A message has the next format:

    {
      string with the message topic: message data, format depends on message topic
    }

## Workflow

The first message from a newly connected client to the service must be a message with the authorization request. Any other messages may be sent only after successful authorization. If the service will receive any message before - the client connection will be terminated.



<a name="messages"/>

# Messages

<a name="messages.authorization"/>

## Authorization 

The message has topic `auth`. Client message provides accounts credentials to requests the authorization process for the connection. The service message reports about authorization status. If the authorization process will be failed for any reason - service will close client connection.

### Request

    {
      "auth": {
        "login": string with user login,
        "password": string with user password
      }
    }

### Response

    {
      "auth": true, if the connection is authenticated, or false if not
    }

<a name="messages.error"/>

## Error

Service sends a message with error to notify clients about an abstract error. The message has topic `error`.

    {
      "error": string with error description
    }

<a name="messages.securities"/>

## Securities 

To access a security list to receive market data, or to trade, the client has to send a request for security list. Service responds with the actual security list in topic `securities` and sends an update in the same topic each time when the list is changed. Before each new exchange in the security list, the service sends an exchange list with new exchanges in a topic `exchanges` with exchanges description.

### Request

    {
      "securities": {}
    }

### Response

Exchanges:

    {
      "exchanges": {
        unique exchange ID, string: {
          "name": string with an official non-localized name of the exchange
        }
      }
    }

Securities:

    {
      "securities": {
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
        "exchanges": {
          "binance": {
            "name": "Binance"
          }
        }
      },
      {
        "securities": {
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

