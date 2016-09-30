# chat-app wiki

Here you can find documentation on the frontend and backend. 

# Frontend

# Backend

General Rules for the backend Api: 

- POST requests use application/x-www-form-urlencoded
- All api requests will be prefixed with /api
- All requests that are successful will return a http status of 2**
- All requests that respond with an error because of the user will return a http status of 4**
- All requests that failed because of the server will return a http status of 5**
- Error responses will typically be: ```{"response": "error", "errorType":error_type}``` or ```{"response": "error", "data": [error_1, error_2, error_3, error_4]}```
- Successful responses that don't response with data will typically look like ```{"response": "success"}```
- Successful responses that do return data will typically look like ```{"response": "success", "data": my_data}```
- All authenticated routes will need to include the `Authorization` header with the format: `Bearer TOKEN_HERE` for example: `"Authorization": "Bearer" + token`. Routes below will show if they require Authorization or not.
- A ```...``` in the response for a route represents that there may be potentially more values.

##Routes


#### Auth Routes
- [/signup](#signup)
- [/signin](#signin)
- [/checkUserLoggedIn](#checkuserloggedin)


#### Chat Routes

- [/getChannelMessages](#getchannelmessages)
- [/getInitialUsersTyping](#getinitialuserstyping)
- [/sendChatMessage](#sendchatmessage)
- [/sendUserIsTyping](#senduseristyping)
- [/sendUserStoppedTyping](#senduserstoppedtyping)
- [/deleteMessage](#deletemessage)
- [/updateMessage](#updatemessage)

#### Channel Routes

- [/createNewChannel](#createnewchannel)
- [/getAllChannels](#getallchannels)
- [/checkUserInChannel](#checkuserinchannel)

#### Other Routes

- [404 Route] (#404 route)

---

## Signup

**Url** ```/api/signup```

This route is used for users to signup an account for the chat app. They will also be delivered a jwt token if the signup was successful. This cookie is named auth and will last 1 week.

**Type:** POST

**Encoding** application/x-www-form-urlencoded


**Parameters**

- ```username``` - This is the username the user desires to have

- ```password``` - This is the password that the user desires to have

- ```validationPassword``` - This is the validation of the password, it should obviously by identical to password.

**Responses**

```{"response":"success"}``` - Successful response if nothing is wrong. An cookie named ```auth``` will also be created containing the jwt.

```{"response":"error", "data": ["serverError", ...]}``` - There was an error with the server e.g. db query failed.

```{"response": "error", "data": ["paramUndefined", ...]}``` - Either the ```username``` or ```password``` were undefined

```{"response": "error", "data": ["whitespace", ...]}``` - The user inputted nothing (including white space) for the ```username``` and ```password```.

```{"response": "error", "data": ["tooLong", ...]}``` - If the length of the ```username``` and the ```password``` is over 30

```{"response": "error", "errorType": ["badUsername", ...]}``` - If ```username``` does not match regex pattern.

```{"response": "error" "errorType": ["badPassword", ...] }``` - If ```password``` will not match regex pattern


```{"response": "error",  "errorType": ["passNoMatch", ...]}``` - If ```password``` does not match ```validationPassword```

---

## Signin

**Url** ```/api/signin```

This route is used for users to sign into an already made account.They will retrieve a JSON Web Token if the authentication was successful.

**TYPE** POST

**Encoding** application/x-www-form-urlencoded

**Parameters**

- ```username``` - The users username

- ```password``` - The users password




**Responses**

```{"response": "success"}``` - This implies that the response was successful. A Json Web token will also be present as a cookie named ```auth```.

```{"response": "error", "errorType": "serverError"}``` - This implies that something wrong happened on the server. For example a failed db query.

```{"response": "error", "errorType": "wrongCred"}``` - This implies that the users credentials were incorrect 

## checkUserLoggedIn

*Url* ``` /api/checkUserLoggedIn ```

This route checks if the user is logged in. If they are, then it returns user data.

**Type** GET

**Authentication** True

**Parameters** No Parameters

**Responses**

```
{
  "response": "success",
  "data": {
    "username": "testing",
    "id": 31,
    "iat": 1475042023,
    "exp": 1475646823

  }
}
```

---

## getChannelMessages


**Url** ``` /api/getChannelMessages ```


This route is used to get all the messages from a specific channel. 

**TYPE** GET

**Authentication** True

**Parameters**

- ```channelId``` - The channelId from where the messages will be retrieved from

**Responses**

``` {
     "response": "success",
     "data": [
       {
         "message_id": 1,
         "contents": "\"This is the contents of the messages\"",
         "user_id": 1,
         "username": "usersUsername",
         "chan_id": 1,
         "chan_name": "general"
       }, ...
     ]
    } ```

```{"response": "error", "errorType": "paramError"}``` - The request does not contain the ```channelId``` parameter or it is not a number.

```{"response": "error", "errorType": "notInChannel"}``` - The authenticated user is not in the channel.

```{"response": "error", "errorType": "serverError"}``` - There was an error with the server

---

##getInitialUsersTyping

**Url** ``` /api/getInitialUsersTyping ```

This route gets all the initial users that are currently typing.

**Type** GET

**Authentication** True

**Parameters** 

- ```channelId``` - This will be added later since right now, we only have one channel.

**Responses**

```
{
  "response": "success",
  "data":[
    "Username1",
    "Username2", 
  ]
}
```

```
{
  "response": "error",
  "errorType": "serverError", 
}
```

---

## sendChatMessage

**Url** ``` /api/sendChatMessage ```

This route handles the logic that inserts the chat message into the database. 

**Type** POST

**Encoding** application/x-www-form-urlencoded

**Authentication** True

**Parameters**

- ```channelId``` - The channelId to get insert the message into 
- ```message``` - The message that gets inserted into the database

**Responses**

```{"response": "success"}``` - Signifies that the request was successful and has been inserted into the database.

```{"response": "error", "errorType": "serverError"}``` - There was an error with the server


```{"response": "error", "errorType": "notInChannel"}``` -  The authenticated user is not in the present in the channel.

```{"response": "error", "errorType": "paramError"}``` - An unexpected parameter has appeared. You can most likely ignore this.

```{"response": "error", "errorType": "messageTooLong"}``` - The sent message was too long.
---

## sendUserIsTyping

**Url** ``` /api/sendUserIsTyping ```

This route is called if the user was not typing and then started typing. 

**Type** POST

**Encoding** application/x-www-form-urlencoded

**Authentication** True

**Parameters** No Parameters

**Responses**

```
{
  "response": "success",
}
```

```
{
  "response": "error",
  "errorType": "alreadyTyping",
}
```

```
{
 "response": "error",
 "errorType": "userDoesNotExist",
}
```

```
  "response": "error",
  "errorType": "serverError",
```

---

## sendUserStoppedTyping

**Url** ``` /api/sendUserStoppedTyping ```

This route gets called when the user was typing but then either exits out of the /messages page or the text input is blank. 

**Type** POST

**Encoding** application/x-www-form-urlencoded

**Authentication** True

**Parameters** No Parameters

**Responses**

```
{
  "response": "success",
}
```

```
{
  "response": "error",
  "errorType": "alreadyNotTyping",
}
```

```
{
  "response": "error",
  "errorType": "serverError",
}
```

```
{
  "response": "error",
  "errorType": "userDoesNotExist"
}
```

---

## deleteMessage

**Url** ``` /api/deleteMessage ```

This route handles the deletion of messages.

**Type** DELETE

**Authentication** True

**Parameters**

- ```messageId``` - The messageId of the current message you want to delete
- ```channelId``` - The channelId that the message is in

**Responses**

```
{
  "response": "success",
}
```

```
{
  "response": "error",
  "errorType": "serverError",
}
```

```
{
  "response": "error",
  "errorType": "paramError"
}
```

---

## updateMessage

**Url** ```/api/updateMessage```

This routes handles the updating of a specific message.

**Type** PUT

**Authentication** True

**Parameters**

- ```messageId``` - The id of the message to update
- ```channelId``` - the id of the channel that the message is in
- ```contents``` - The new contents of the message. This will need to be valid JSON e.g. "hello" not hello.

**Responses**

```
{
  "response": "success"
}
```

```
{
  "response": "error",
  "errorType": "serverError",
}
```

```
{
  "response": "error",
  "errorType": "paramError",
}
```

```
{
  "response": "error",
  "errorType": "messageTooLong",
}
```

---

## createNewChannel

**Url** ``` /api/createNewChannel ```

This route handles the logic of creating a new channel.

**Type** POST

**Encoding** application/x-www-form-urlencoded

**Authentication** True

**Parameters**

- ```channelName``` - Then name of the channel to insert into the channel table

**Responses**

```{"response": "success"}``` - The channel has successfully been created.

```{"response": "error", "data": ["serverError"]}```  - There is a server error

```{"response": "error", "data": ["paramUndefined"]}``` - The ```channelName``` is not present in the request body.

```{"response": "error", "data": ["tooLong", ...]}``` - This indicates that the ```channelName``` is too long.

```{"response": "error", "data": ["badName", ...]}``` - The ```channelName``` does not just contain a-z, A-Z, 0-9 and hyphens and underscores.

```{"response": "error", "data": ["channelExists"]}``` - This indicates that the channel already exists.

---

## getAllChannels

**Url** ``` /api/getAllChannels ```

This route gets all the channels from the database. 

**Type** GET

**Authentication** True

**Parameters** No Parameters

**Responses**

```
{
  "response": "success",
  "data": [
    {
      "chan_id": 3,
      "chan_name": "myChannelName"
    }, ...
  ]
}
```


```
{
  "response": "error",
  "errorType": "serverError",
}
```

## checkUserInChannel

**Url** ``` /api/checkUserInChannel ```

This route checks if the user is in the channel.

**Type** GET

**Authentication** True

**Parameters**

- ```channelId``` - The name of the channel to check the user in

**Responses**

```
{
  "response": "success",
}
```

```
{
  "response": "error",
  "errorType": "paramError"
}
```

```
{
  "response": "error",
  "errorType": "notInChannel"
}
```

```
{
  "response": "error",
  "errorType": "serverError"
}
```





