### /api/hardware/register

**Request Type** : GET

**Function** : Add A Hardware To Server.

> ##### Example Parameters:
> ```json
> {
>     "token" : "2e32e3r8",
>     "uid" : "qw8jeewq" 
> }
> ```
> token : Register Token from Server
>
> uid : $Hardware_UID

>##### Example Response:
>
>```json
> {
>     "status" : 0,
>     "message" : "OK"
> }
>```
> status : Error Code When Failed
>
> message : Reasons When Failed



### /api/hardware/alive

**Request Type** : GET

**Function** : Keep Hardware Online & Update State & Receive Orders

> ##### Example Parameters:
> ```json
> {
>     "uid" : "qw8jeewq",
>     "mode" : 0,
>     "state" : 0
> }
> ```
> mode : $System_Mode
>
> state : $System_State

>##### Example Response:
>
>```json
> {
>     "status" : 0,
>     "msg" : "OK",
>     "instr" : [
>         ["Sensor"],
>         ["Video", "Video_ID"],
>         ["Image", "Image_ID"],
>         ["ChangeMode", "0"],
>         ["Setting", "JSON"]
>     ] 
> }
>```
> status : Error Code When Failed
>
> msg : Reasons When Failed
>
> ["Sensor"] : Update Sensor Info Immediately
>
> ["Video", "Video_ID"] : Upload Video
>
> ["Image", "Image_ID"] : Upload Image 
>
> ["ChangeMode", "0"] : Change System Mode
>
> ["Setting", "JSON"] : Change Setting 



### /api/hardware/sensor

**Request Type** : GET

**Function** : Report Sensor State

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "qw8jeewq",
>     "sensors" : [
>         { "SensorA" : "DataA"},
>         { "SensorB" : "DataB"}
>     ]
> }
> ```
> uid : $Hardware_UID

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



### api/hardware/setting

**Request Type** : GET

**Function** : Report Sensor State

> ##### Example Parameters:
>
> ```json
> {
>     "uid" : "qw8jeewq",
>     "status" : 0
> }
> ```

> ##### Example Response:
>
> ```json
> {
>     "status" : 0,
>     "msg" : "OK"
> }
> ```

### api/hardware/analysis

Not Available



### api/hardware/video

Not Available


### api/hardware/image

Not Available