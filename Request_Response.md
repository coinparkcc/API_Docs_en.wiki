POST API supports batch requests, the parameters specifications are as follows.
### Parameters Specifications
* Request Format

```
{
    cmds: [
        {
            cmd: 'v1/user',
            body: {
                "name": "xxxx"
            }
        },
        {
            cmd: 'path2',
            body: {
                //params2
            }
        }
    ],
    apikey: "**************",
    sign: "**************"
}
```
```
Description:
	cmds: api request list, supports batch requests (note: the data type must be string)
        cmd: to request specific api path parameters, please see API_Reference
        body: the corresponding parameters of CMD, please see API_Reference
    apikey: system generated apikey
    sign: the md5 encrypted result of cmds by secret is used as the sign
```

* Request Failure Return Format
```
{
	error: {
		code: '1000',
		msg: 'something error'
	}
}
```
```
Description:
	code: Error code
	msg: Error Description 
```

* Request Success Return Format 

```
{
	result: [
		{
			cmd: 'name2',//like user/userInfo
			result: result2 //any type data
		},
		{
			cmd: 'name1',//like user/userInfo
			result: result1 //any type data
		},
		......
	]
}
```

```
Description:
	result: the data in the array corresponds to the requested cmds array. The sequential consistency is not guaranteed.
	Each item in the array has its own corresponding result, and the data type is consistent with the return type of the CMD request.
```