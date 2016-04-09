# Content
  * [Overview](#overview)
  * [Get started](#get-started)
    + [Client log on and log off](#client-log-on-and-log-off)
    + [Get online user list](#get-online-user-list)
    + [Start chat with specific user](#start-chat-with-specific-user)
  * [REST API for client side](#rest-api-for-client-side)
    + [User](#user)
  * [Socket connections](#socket-connections)
    + [Socket data format](#socket-data-format)
    + [User id](#user-id)
    + [Content type](#content-type)
      - [json](#json)

# Overview
MadChat use socket to allow chatting among clients. The server side maintains the information of clients. _For now the server side doesn't store the information of clients and user registering feature is under development._

# Get started
## Client log on and log off
Client have to log on before starting a chat. Since the server side will not maintain the client data, it is really simple to log on. Just post necessary data to server side and you will get an unique id. When logging on you can manually log off, or you will be forced logging off if you lose connection with other clients.

## Get online user list
You can easily get all the online user list after logged on.

## Start chat with specific user
Each client is assigned with an unique id. Use socket API to start chatting.

# REST API for client side
## User
| Uri        | Method | Description          | Params   | Description | Response |
|:----------:|:------:|----------------------|----------|-------------|---|
| /users     | GET    | Get online user list | -        | -           | - |
| /users     | POST   | Log on               | nickname | nickname    | - |
| /users/:id | DELETE | Log off              | -        | -           | - |

# Socket connections
## Socket data format
All data sent to server is in following format:
```
1cac56bcb4bc89adbcbb61cdabc32331json{"foo":"bar"}
```
where the first 32 chars stand for `user id`, the next 4 chars stand for `content type` and the rest stand for `content` specified by `content type`.

## User id
The first part is user id. You should retrieve and store it locally by REST API documented [above](#user).

## Content type
Content type describes the type of the third part `content`. It tells the server how to process the `content`. Currently  accepted types are listed below. *Note that all the plain text in `content` should be encoded in UTF-8.*
### json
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
          "text": "Hello, my name is Foo Bar!"
        }
      }
    }
    ```