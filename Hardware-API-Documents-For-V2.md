#### 1. Allocate Raspi UID

URL : http://SERVER_ADDR/hardware/allocate

Request Parameters : Nothing



#### 2. Update GPIO Data

URL : http://SERVER_ADDR/command/report

Request Parameters :

| Name    | Type   | Explanation     |
| ------- | ------ | --------------- |
| uid     | String | Raspi Unique ID |
| content | String | Sensor Data     |
