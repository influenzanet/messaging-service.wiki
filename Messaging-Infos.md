# Messaging Service Infos

## Setup and test messaging:

Prerequistes: 
- one user with the role of "RESEARCHER" or "ADMIN"  (e.g. add role "ADMIN" to the user's "role" array in the database)
- at least one user with a confirmed account / contact address  (e.g. set account.accountConfirmedAt attribute of the user to greater than 0)
- messaging-service and email-client-service running and configured

For example, using the postman collection:
1. Login with the admin user
2. Call `{{management-api-url}}/v1/messaging/send-message/all-users` with the token for the admin user and the template content (see postman collection).
The `templateDef` defines the body of the email (e.g. in html). The service expects this attrubite from the json to be in base64 encoded. 
3. Check if message arrived in the user's inbox (or spam folder) - (the user with the confirmed account).

If the message not arrives within some seconds, check console of "messaging-service" and "email-client-service" for error messages. 


## Messaging Options:

### Message based on user-event:
Single user receives a message based on a performed action (e.g. registering, trigger password reset workflow, etc.)

### Send message to all users:
Every user of the used instance should get a message (if their contact address was previously confirmed).

### Send message to study participants:
This send a message to participants of a specific study (if their contact address is confirmed) who fulfill the defined condition.
For example, send study reminder message to participants, who did not submit a survey in the last 5 days. Also the condition can be hard-coded with true, to send message to every participant of the study.

## Automatic Message Sending
Message sending can be automatized for messages to all users, and study participants. 

Type: 'study-participants' or 'all-users' control what kind of message should be scheduled. The service message-scheduler will check regularly, if new messages should be sent out.

```
{
    "autoMessage": {
    	"type": "<study-participants or all-users>",
    	"studyKey": "<optional study key>",
    	"nextTime": <posix timestamp of next exectution>,
    	"period": <how often to repeat>,
    	"condition": {<optional condition if sending to study-participants>},
        "template": {
            "messageType": "<message type - e.g. newsletter>",
            "defaultLanguage": "<select this language if users preferred language not available>",
            "translations": [
                {
                    "lang": "<language short code, e.g. en>",
                    "subject": "<subject of the email>",
                    "templateDef": "<email-content-go-template with base64 encoding>"
                }
            ]
        }
    }
}
```