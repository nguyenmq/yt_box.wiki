# RPC Messages
All RPC messages are JSON strings that at minimum require a 'cmd' object.These messages are sent between the frontend Flask application and the backend queue manager.

## Commands
Available commands
```
// Commands
CMD_REQ_ADD_VIDEO       // add video link to queue
CMD_REQ_QUEUE           // request current state of queue
CMD_REQ_NOW_PLY         // request now playing video
CMD_REQ_ADD_USER        // remote requests to add user to server

// Responses
CMD_RSP_QUEUE           // response to queue request
CMD_RSP_NOW_PLY         // response to now playing request
```

## Submit Video
Remote submits a youtube link to the server
```
{
    "cmd" : "CMD_REQ_ADD_VIDEO",
    "link" : "<video link>"
}
```

## Get Queue
Remote requests the current state of the video queue
```
{
    "cmd" : "CMD_REQ_QUEUE"
}
```

## Respond Queue
Server responds to the queue request
```
{
    "cmd" : "CMD_RSP_QUEUE",
    "videos" : [
        {
            "name" : "<video name>",
            "id" : "<youtube id>"
        }
    ]
}
```

## Request Now Playing Video
Remote requests the now playing video
```
{
    "cmd" : "CMD_REQ_NOW_PLY"
}
```

## Respond to Now Playing Video
Server responds to the now playing request
```
{
    "cmd" : "CMD_RSP_NOW_PLY",
    "video" : {
        "name" : "<video name>",
        "id" : "<youtube id>"
    }
}
```

## Add user
Remote adds user
```
{
    "cmd" : "CMD_REQ_ADD_USER",
    "username" : "<name>"
}
```
