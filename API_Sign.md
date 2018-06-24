Using the REST API for trading, assets inquiry and other operations, one needs to apply for an apikey first.

Speed limit policy: API requests 6 times per second.

### Apply for an apikey ###
* Log in https://www.coinpark.cc/
* Personal center -> API management
* Generate key and secret according to the prompt, and please keep them confidential

### Set the apikey operation permissions ###

* Log in https://www.coinpark.cc/
* Personal center -> API management ->Settings
* Set the apikey operation permissions

### Apply the apikey ###
* Construct the request parameters
```
PATH: apipath
METHOD: POST
PARAMS:
{
	"cmds": "[{\"cmd\":\"user/userInfo\",\"body\":{}}]",
	"apikey":"52135958969bedca0809ac10b9caba758022b0a6",
	"sign":"6a21e39e3f68b6fc2227c4074c7e6a6c"
}
```
```
Description:
	apipath: api request path, for example, https://api.coinpark.cc/v1/user
	cmds: the requested api parameters information
		cmd: to request specific api path parameters, please consult the following list of cmd
		body: the corresponding parameters of CMD, please consult the following list of cmd
	apikey: system generated apikey
	sign: the md5 encrypted result of cmds by secret is used as the sign
```

* Generate the sign

```
// node.js
	var CryptoJS = require("crypto-js");
	var secret = '7b58254791ada6c0194e6341953f862aff9a91b5';
	var cmds = '[{"cmd":"user/userInfo","body":{}}]';
	var sign = CryptoJS.HmacMD5(cmds, secret).toString();//6a21e39e3f68b6fc2227c4074c7e6a6c
```