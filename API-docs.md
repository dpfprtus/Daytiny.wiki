## Information Submit<br>
> [POST] /api/user/survey

- request <br>
```
{
    "phoneNumber" : "01056478911",
    "surveyList" : "['A','B']"

}  
```
                                 
- response<br>
```
> 200 OK
{
   "message": "success"
}

> 400(Bad Request)
{
   "error" : "error message"
}

```

## PhoneNumber Submit<br>
> [POST] /api/user/phone

- request <br>
```
{
    "phoneNumber" : "01056478911",
}  
```
                                 
- response<br>
```
> 200 OK
{
   "message": "Phone number is valid"
}

> 409(Duplicated)
{
   "error" : "Phone number is duplicated"
}

> 400(Bad Request)
{
   "error" : "error message"
}
```
