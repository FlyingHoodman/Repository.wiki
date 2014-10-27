### GET

GET- Anfrage:  
`jQuery.ajax( S_dataUrl, {`   
S_dataUrl: "/idmrestapi/v2/service/ET_xxx(ID="+mskey_von_user+", TASK_GUID=guid'"+taskGuid.NAME_IN_config.js+"');   
`beforeSend: function (request) {`  
`request.setRequestHeader("X-CSRF-Token", "Fetch");`  
`request.setRequestHeader("Accept", "application/json");`  
`request.setRequestHeader("Content-Type", "application/json");`  
`},`  
`async : true,`  
`success: function (responseJSON, statustext, httpresponse )`  
`{`  
`csrf_token = httpresponse.getResponseHeader("X-CSRF-Token");`  
`responseJSON = responseJSON.d;`  
`}`  
`});`  



### POST