# Server - Client

## DB Related

URL: `/api/<type>/<task>`

Data: Anything

Function: Redirect to DB's interface `/api/<type>/<task>`

## Command
URL: `/api/command`

Data: 
```
{
    "sid": "Security ID",
    "uis": "User ID",
    "hid": "Hardware ID",
    "cmd":"Command"
}
```

Function: Send command to Server

## Query Info

URL: `/api/hardware`

Data: 
```
{
    "sid": "Security ID",
    "uis": "User ID",
    "hid": "Hardware ID"
}
```

Function: Query Hardware's Info

# Server - Intelligence Controller

## Submit data to IC when A new user command came
```
{
    "sensors": [
        {
            "online": 0,
            "type": "???",
            "data": "offline",
            "last": 156789
        },
        {
            "online": 1,
            "type": "Camera",
            "data": "True",
            "last": 156789.3
        }
    ],
    "device": {
        "online": 1,
        "type": "Light",
        "data": "True",
        "last": 156789.3
    },
    "cmd": "Command",
    "authority": 0
}
```

## Submit data to IC when sensors' data changed
```
{
    "sensors": [
        {
            "online": 0,
            "type": "???",
            "data": "offline",
            "last": 156789
        },
        {
            "online": 1,
            "type": "Camera",
            "data": "True",
            "last": 156789.3
        }
    ],
    "device": {
        "online": 1,
        "type": "Light",
        "data": "True",
        "last": 156789.3
    }
}
```