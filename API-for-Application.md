### api/application/register

**Request Type** : GET

**Function** : Regist A New User

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4", 
>     "username" : "username",
>     "password" : "password"
> }
> ```
> uid : $User_UID (Administrators)

> ##### Example Response:
>
> ```json
> {
>     "status" : 0, 
>     "msg" : "OK"
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed



### api/application/login

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
>     "username" : "username",
>     "password" : "password"
> }
> ```

> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "uid" : "qw8jeewq",
>     "token" : "********" 
> }
> ```
> status : Error Code When Failed
>
> msg :  Reasons When Failed
>
> uid :  $User_UID
>
> token :  $User_Token



### api/application/addHardware

**Request Type** : GET

**Function** : Register Hareware to School

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "nick" : "Room", 
>     "token" : "********" 
> }
> ```
> uid :  $User_UID (Administrators)
>
> nick :  $Hardware_Nick
>
> token : $User_Token

> ##### Example Response:
>
> ```json
> {
>     "status" : 0, 
>     "msg" : "OK", 
>     "token" : "2e32e3r8"
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed
>
> token : To Register a Hardware



### api/application/removeHardware

**Request Type** : GET

**Function** : Remove Hardware

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq"
> }
> ```
> uid : $User_UID (Administrators)
>
> token : $User_Token
>
> hardware : $Hardware_UID


> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed



### api/application/addSensor

**Request Type** : GET

**Function** : Add Sensor

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq",
>     "sensor" : "SensorA"
> }
> ```
> uid :  $User_UID (Administrators)
>
> token : $User_Token
>
> hardware : $Hardware_UID
>
> sensor : Sensor Name

> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed



### api/application/removeSensor

**Request Type** : GET

**Function** : Remove Sensor

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq",
>     "sensor" : "SensorA"
> }
> ```
> uid : $User_UID (Administrators)
>
> token : $User_Token
>
> hardware : $Hardware_UID
>
> sensor : Sensor Name

> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed


### api/application/hardwareList

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
> }
> ```
> uid :  $User_UID
>
> token :  $User_Token

> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "list" : [
>         { "RoomA" : "qw8jeewq" },
>         { }
>     ]
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed


### api/application/hardware

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq"
> }
> ```
> uid : $User_UID
> token : $User_Token
> hardware : $Hardware_UID

> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "online" : 1,
>     "state" : 1
> }
> ```
> status : Error Code When Failed
> msg : Reasons When Failed
> online : Is Online
> state : Is On



### api/application/sensor

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq"
> }
> ```
> uid : $User_UID
> token : $User_Token
> hardware : $Hardware_UID


> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "sensor" : [
>         { "SensorA" : "DataA" },
>         { "SensorB" : "DataB" }
>     ]
> }
> ```
> status : Error Code When Failed
> msg : Reasons When Failed

### api/application/mode

**Request Type** : GET

**Function** : Change Mode / Get Mode

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq",
>     "mode" : 0
> }
> ```
> uid : $User_UID
> token : $User_Token
> hardware : $Hardware_UID
> mode : $Hardware_Mode (Not Require always, Only For Setting)


> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "mode" : 0
> }
> ```
> status : Error Code When Failed
> msg : Reasons When Failed
> mode : $Hardware_Mode

### api/application/setting

**Request Type** : GET

**Function** : Change Setting / Get Setting

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "e3rq23t4",
>     "token" : "********",
>     "hardware" : "qw8jeewq",
>     "setting" : [
>         { "light" : 255 },
>         { "intencity" : 255 }
>     ]
> }
> ```
> uid : $User_UID
> token : $User_Token
> hardware : $Hardware_UID
> setting : Some Settings


> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "setting" : [
>         { "light" : 255 },
>         { "intencity" : 255 }
>     ]
> }
> ```
> status : Error Code When Failed
> msg : Reasons When Failed
> setting : Some Settings

### api/application/analysis

Not Available