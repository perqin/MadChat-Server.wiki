# Content
  * [Overview](#overview)
  * [Get started](#get-started)
    + [Client log on and log off](#client-log-on-and-log-off)
    + [Get online user list](#get-online-user-list)
    + [Start chat with specific user](#start-chat-with-specific-user)
  * [HTTP API for client side](#http-api-for-client-side)
    + [Get user list](#get-user-list)
  * [Socket connections](#socket-connections)
    + [Socket data format](#socket-data-format)
      - [User id](#user-id)
      - [Content type](#content-type)
        - [json](#json)
    + [API](#api)
      - [Log on](#log-on)
      - [Send message](#send-message)
      - [Receive message](#receive-message)

# Overview
MadChat use socket to allow chatting among clients. The server side maintains the information of clients. _For now the server side doesn't store the information of clients and user registering feature is under development._

# Get started
## Client log on and log off
Client have to log on before starting a chat. Since the server side will not maintain the client data, it is really simple to log on. Just call the [Log on](#log-on) socket API as soon as you establish your connection with server, and the server will send you a `user id`. When logging on you can manually log off by closing socket, or you will be forced logging off if you lose connection with other clients.

## Get online user list
You can easily get all the online user list after logged on.

## Start chat with specific user
Each client is assigned with an unique id. Use socket API to start chatting.

# HTTP API for client side
## Get user list
  * Url: /api/users
  * Method: GET
  * Parameters:
    + `user_id`: Pass this parameter so the server can exclude your client in the list
  * Response JSON example:

    ```
    {
      "status": 0,
      "data": [
        {
          "type": "user",
          "id": "0123456789abcdef0123456789abcdef",
          "nickname": "Perqin"
        },
        {
          "type": "user",
          "id": "0123456789abcdef0123456789abcdee",
          "nickname": "Foo Bar"
        }
      ]
    }
    ```

# Socket connections
## Socket data format
  * All data sent to server is in following format:

    ```
    1cac56bcb4bc89adbcbb61cdabc32331json{"foo":"bar"}
    ```
    where the first 32 chars stand for `user id`, the next 4 chars stand for `content type` and the rest stand for `content` specified by `content type`.
  * All data received from server is in following format:

    ```
    json{"foo":"bar"}
    ```
    where the first 4 chars stand for `content type` and the rest stand for `content` specified by `content type`.

### User id
The first part is user id. You should retrieve and store it locally by REST API documented [above](#user).

### Content type
Content type describes the type of the third part `content`. It tells the server how to process the `content`. Currently  accepted types are listed below. *Note that all the plain text in `content` should be encoded in UTF-8.*
#### json
Content of `json` type is plain text formatted in json.

## API
### Log on
Call this API to get your `user id`. You should provide the nickname and soon you will receive your `user id`.
  * Sent content type: `json`
  * Sent content example:

    ```
    {
      "api": "get_user_id",
      "data": {
        "nickname": "Perqin"
      }
    }
    ```
  * Received content type: `json`
  * Received content example:

    ```
    {
      "res": "user_id",
      "data": {
        "user_id": "1cac56bcb4bc89adbcbb61cdabc32331"
      }
    }
    ```

### Send message
This powerful API allows you to send many types of message(if supported).
  * Sent content type: `json`
  * Sent content example:

    ```
    {
      "api": "send_msg",
      "data": {
        "from": {
          "id": "1cac56bcb4bc89adbcbb61cdabc32331"
        },
        "to": {
          "id": "1cac56bcb4bc89adbcbb61cdabc32333"
        },
        "msg": {
          "type": "text",
          "text": "Hello, my name is Foo Bar!"
        }
      }
    }
    ```

### Receive message
Received  chating messages from other clients.
  * Received content type: `json`
  * Received content example:

    ```
    {
      "res": "msg",
      "data": {
        "from": {
          "id": "1cac56bcb4bc89adbcbb61cdabc32333"
        },
        "to": {
          "id": "1cac56bcb4bc89adbcbb61cdabc32331"
        },
        "msg": {
          "type": "text",
          "ts": 1460206388,
          "text": "Hello, my name is Foo Bar!"
        }
      }
    }
    ```