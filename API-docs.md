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
   "message": "success",
}

> 400(Bad Request)
{
   "error" : "error message",
}

>409(phone_number가 중복)
{
   "error" : "phonenumber duplicated",
}
```
