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

## Obs Events

* `Type` - The type of obs event
* `EventParameters` - The parameters sent from the event (can be null)

### Scene Changed
```json
    "Data": {
      "Type":"SceneChanged",
      "EventParameters": {"scenename":"Big display"}
    }
```

### Media Started
```json
    "Data": {
      "Type":"MediaStarted",
      "EventParameters": {
        "sourcename":"Media Source 2",
        "sourcekind":"ffmpeg_source"
      }
    }
```

### Media Stopped
```json
    "Data": {
      "Type":"MediaStopped",
      "EventParameters": {
        "sourcename":"Media Source 2",
        "sourcekind":"ffmpeg_source"
      }
    }
```

### Media Paused
```json
    "Data": {
      "Type":"MediaPaused",
      "EventParameters": {
        "sourcename":"Media Source 2",
        "sourcekind":"ffmpeg_source"
      }
    }
```

### Recording State Changed
```json
    "Data": {
      "Type":"RecordingStateChanged",
      "EventParameters": {
        "type":"`See below`"
      }
    }
```

* `type` - Will either be `started` or `stooped`

### Streaming State Changed
```json
    "Data": {
      "Type":"StreamingStateChanged",
      "EventParameters": {
        "type":"`See below`"
      }
    }
```

* `type` - Will either be `started` or `stooped`

### Profile Changed
```json
    "Data": {
      "Type":"StreamingStateChanged",
      "EventParameters": {}
    }
```

* Unfortunately we dont get any Event Parameters for this event.

### Replay Buffer State Changed
```json
    "Data": {
      "Type":"ReplayBufferStateChanged",
      "EventParameters": {
        "type":"`See below`"
      }
    }
```

* `type` - Will either be `started` or `stooped`

### Obs Exit
```json
    "Data": {
      "Type":"ObsStudioExited",
      "EventParameters": {}
    }
```

## Command Event

There is only one Command event which contains information about the command and actions within that command, each command is a different type therefore will reveal different variables in the event. Please see below as to what each event will send through.

```json
    "Data": {
      "Id":"15142387-2237-42a7-ba57-3d4dea57ef6b",
      "Type":7,
      "IsEmbedded":false,
      "GroupName":null,
      "Triggers":[],
      "Actions":[{
        `See below`
      }],
      "TriggerString":"None",
      "EventParameters":null
    }
```

* `Id` - The Id of the command
* `Type` - The type of command
* `IsEmbedded` - If true this means it is within an if statement or within another command
* `GroupName` - If the command is in a group this will not be null
* `Triggers` - If this is a chat command then these will contain all of the chat triggers
* `Actions` - Will contain data about the actions within the command
* `TriggerString` - If this is not a channel point command or chat command then this will contain the event to trigger the command
* `EventParameters` - Will be available at a later date.

## Actions

### Chat
```json
    "Data": {
      "Actions":[{
        "ChatText": "hello there",
        "SendAsStreamer": true,
        "IsWhisper": flase,
        "WhisperUsername": null
      }],
    }
```
* `ChatText` - The text that is sent to the chat
* `SendAsStreamer` - Send as the streamer of bot (at the moment this is always true until the bot functionality is set up)
* `IsWhisper` - If true will be sent as a whisper
* `WhisperUsername` - If is whisper then the username to send it to.

### Command
```json
    "Data": {
      "Actions":[{
        "CommandId": "15142387-2237-42a7-ba57-3d4dea57ef6b",
        "Arguments": "",
        "WaitForCommandToFinish": flase,
        "CommandGroupName": null
      }],
    }
```
* `CommandId` - Id of the command
* `Arguments` - Arguments for the command to run
* `WaitForCommandToFinish` - If true we are waiting for the command to finish before continuing
* `CommandGroupName` - If the command is in a group this will not be null

