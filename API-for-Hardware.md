### /api/hardware/register

**Request Type** : GET

**Function** : Add A Hardware To Server.

> ##### Example Parameters:
> ```json
> {
>    	"token" : "2e32e3r8", // Register Token from Server
>    	"uid" : "qw8jeewq" // $Hardware_UID
> }
> ```
> token : Register Token from Server
>
> uid : $Hardware_UID

>##### Example Response:
>
>```json
>{
>	"status" : 0, // Error Code When Failed
>	"message" : "OK" // Reasons When Failed
>}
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
> 	"uid" : "qw8jeewq",
>    	"mode" : 0, // $System_Mode
>    	"state" : 0, // $System_State
> }
> ```
> mode : $System_Mode
>
> state : $System_State

>##### Example Response:
>
>```json
>{
>	"status" : 0,
>	"msg" : "OK",
>       "instr" : [
>           ["Sensor"], // Update Sensor Info Immediately
>           ["Video", "Video_ID"], // Upload Video
>           ["Image", "Image_ID"], // Upload Image 
>           ["ChangeMode", "0"], // Change System Mode
>           ["Setting", "JSON"] // Change Setting 
>        ] 
>}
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
> 	"uid" : "qw8jeewq",
>       "sensors" : [
>           { "SensorA" : "DataA"},
>           { "SensorB" : "DataB"}
>       ]
> }
> ```
> uid : $Hardware_UID

> ##### Example Response:
>
> ```json
> {
> 	"status" : 0, // Error Code When Failed
> 	"msg" : "OK" // Reasons When Failed
> }
> ```
> status : Error Code When Failed
>
> msg : Reasons When Failed



#### api/hardware/setting

**Request Type** : GET

**Function** : Report Sensor State

> ##### Example Parameters:
>
> ```json
> {
> 	uid : "qw8jeewq", // $Hardware_UID
>       status : 0 // Error Code When Failed
> }
> ```

> ##### Example Response:
>
> ```json
> {
> 	status : 0, // Error Code When Failed
> 	msg : "OK" // Reasons When Failed
> }
> ```



#### api/hardware/analysis

Not Available



#### api/hardware/video

Not Available



#### api/hardware/image

Not Available