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