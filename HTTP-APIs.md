# HTTP API
The Meross app talks directly with a HTTP API endpoint when the user firstly register. So far, it seems that the API offer the following methods:
- Login
- Device listing
- App usage tracing (TBD)
- Register (TBD)

## Login
The login operation aims at exchanging the user's credentials for some tokens that can be later used for both HTTP API and for the MQTT broker authentication.

Request:
```HTTP
POST /v1/Auth/Login HTTP/1.1
Host: iot.meross.com
Content-Type: application/json
vender: Meross
AppVersion: 1.3.0
AppLanguage: EN
User-Agent: okhttp/3.6.0

{"email": "YOUR_EMAIL", "password": "YOUR_PASSWORD"}
```

Successful Response:
```JSON
{"userid": "XXXX", "email": "YYYYYYYYY@XXXX.ZZZ", "token": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX", "key": "XXXXXXXXXXXXXXXXXXXXXXXXXXX"}
```

There are three interesting parameters returned by the login request:
- userid: the user id associated to a specific email address. Internally, email is never used except for login purposes. 
- token: access token for HTTP API.
- key: access token used in MQTT communication

## Device listing
This endpoint is used by the application in order to list all the devices that have been paired by the user. So, by quering this endpoint, you'll get all the devices associated to your account.


Request:
```HTTP
POST /v1/Device/devList HTTP/1.1
Host: iot.meross.com
Authorization: Basic <token_acquired_via_login>
Content-Type: application/json
vender: Meross
AppVersion: 1.3.0
AppLanguage: EN
User-Agent: okhttp/3.6.0

{"params": "<method_parameters>", "sign": "<md5hash>", "timestamp": 0, "nonce": "<nonce_value>"}
```
Where:
- <method_parameters> is the base64 representation of the json data that the method expects as parameters. In this case, the method expects and empty object "{}", so its base64 representation would be "e30="
- <token_acquired_via_login> is a placeholder for the token acquired via the login request
- 0 is the current timestamp in milliseconds. This should not be 0, but the current timestamp (integer value)
- A nonce value, randomly generated as a 16 aplhanumeric sequence (digits and upper case letters)
- <md5hash> is the base64 encoded MD5 digest of the concatenation of:
  - The constant string: "23x17ahWarFH6w29"
  - The timestamp
  - The nonce value
  - The method parameters
