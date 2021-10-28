Below you will find information and enpoints on the **Rest Api** and the **Websocket Api**

* [Rest Api](https://github.com/Sabuto/SacDeck/wiki/Api#rest)
* [Websockets Api](https://github.com/Sabuto/SacDeck/wiki/Api#websockets)

# Rest

The Rest Api will allow you to make web requests to certain endpoints which will allow you to do actions within the app or get information from the app to be used with other apps.

## End Points

All endpoints start with the base address `http://localhost:8457/api/`

### Commands

* GET `/commands` - This will return all of the commands you have within the app

* Get `/command/{id}` - This will return all the information about the command with the provided id

* POST `/command/{id}` - This will add the chosen command to the queue to be run

* POST `/command/run/{id}` - This will run the chosen command directly, ignoring the queue

# Websocket Api

The websocket Api allows you to get real time events from sacdeck, currently supported events are `obs`, `command`, `twitch`, `service` you may also use `all` to simply register for all of the events. The websocket runs on `ws://localhost:6497/Events` to register for events simply provide it as a query string when connecting i.e `ws://localhost:6497/Events?events=broadcaster` or `ws://localhost:6497/Events?events=obs,twitch`

## Response Types

All responses have a basic format of:

```json
{
    "Type":1,
    "Message":"You are registered for the following events: obs",
    "Code":200,
    "Data":null
}
```
* `Type` - This is the type of event that comes back, 0 - Error, 1 - Success, 2 - Event
* `Message` - A message that comes with the response (not the event message). If the response is an error then it will contain the error message.
* `Code` - A code for a message. 200 - Success, 1007 - Invalid Parameter type
* `Data` - The data from the event which will be outlined below.

### Obs Events

### Scene Changed
```json
    "Data": {
      "Type":"SceneChanged",
      "EventParameters": {"scenename":"Big display"}
    }
```
* `Type` - The type of obs event
* `EventParameters` - scenename: the name of the scene changed to