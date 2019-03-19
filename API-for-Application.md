#### api/application/register

**Request Type** : GET

**Function** : Regist A New User

> ##### Example Parameters:
>
> ```json
> {
> 	"uid" : "e3rq23t4", 
> 	"username" : "username",
> 	"password" : "password"
> }
> ```
> uid : $User_UID (Administrators)

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, 
> 	"msg" : "OK"
> }
> ```
> status : Error Code When Failed
> msg : Reasons When Failed



#### api/application/login

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
> 	"username" : "username",
> 	"password" : "password"
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK", // Reasons When Failed
> 	"uid" : "qw8jeewq", // $User_UID
> 	"token" : "********" // $User_Token
> }
> ```
> status : Error Code When Failed
> msg :  Reasons When Failed
> uid :  $User_UID
> token :  $User_Token



#### api/application/addHardware

**Request Type** : GET

**Function** : Register Hareware to School

> ##### Example Parameters:
>
> ```json
> {
> 	"uid" : "e3rq23t4", // $User_UID (Administrators)
> 	"nick" : "Room", // $Hardware_Nick
> 	"token" : "********" // $User_Token
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK", // Reasons When Failed
> 	"token" : "2e32e3r8" // To Register a Hardware
> }
> ```



#### api/application/removeHardware

**Request Type** : GET

**Function** : Remove Hardware

> ##### Example Parameters:
>
> ```json
> {
> 	"uid" : "e3rq23t4", // $User_UID (Administrators)
> 	"token" : "********", // $User_Token
> 	"hardware" : "qw8jeewq" // $Hardware_UID
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK", // Reasons When Failed
> }
> ```



#### api/application/addSensor

**Request Type** : GET

**Function** : Add Sensor

> ##### Example Parameters:
>
> ```json
> {
> 	"uid" : "e3rq23t4", // $User_UID (Administrators)
> 	"token" : "********", // $User_Token
> 	"hardware" : "qw8jeewq", // $Hardware_UID
> 	"sensor" : "SensorA" // Sensor Name
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK", // Reasons When Failed
> }
> ```



#### api/application/removeSensor

**Request Type** : GET

**Function** : Remove Sensor

> ##### Example Parameters:
>
> ```json
> {
> 	"uid" : "e3rq23t4", // $User_UID (Administrators)
> 	"token" : "********", // $User_Token
> 	"hardware" : "qw8jeewq", // $Hardware_UID
> 	"sensor" : "SensorA" // Sensor Name
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK", // Reasons When Failed
> }
> ```



#### api/application/hardwareList

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
> 	"uid" : "e3rq23t4", // $User_UID
> 	"token" : "********", // $User_Token
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK", // Reasons When Failed
>       "list" : [
>           "RoomA" : "qw8jeewq", // $Hardware_UID : $Hardware_Nick
>           ....
>       ]
> }
> ```





#### api/application/hardware

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
>     uid : "e3rq23t4", // $User_UID
>     token : "********", // $User_Token
>     hardware : "qw8jeewq" // $Hardware_UID
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	status : 0, // Error Code When Failed
> 	msg : "OK", // Reasons When Failed
> 	online : True, // Is Online
> 	state : True // Is On
> }
> ```



#### api/application/sensor

**Request Type** : GET

**Function** : User Login

> ##### Example Parameters:
>
> ```json
> {
>     uid : "e3rq23t4", // $User_UID
>     token : "********", // $User_Token
>     hardware : "qw8jeewq" // $Hardware_UID
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	status : 0, // Error Code When Failed
> 	msg : "OK", // Reasons When Failed
>     sensor : [
>          "SensorA" : "DataA",
>          "SensorB" : "DataB" // Sensor : Data
>     ]
> }
> ```



#### api/application/analysis

Not Available