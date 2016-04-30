#Standard account to Bot account conversion using Postman
###NOTE: This is the longer/harder way. Using the conversion file in this repository is easier and faster. 
###(See that wiki for instructions)

**What you need**:
* Google Chrome
* Postman (an extension for Google Chrome, get it at http://getpostman.com)

**Steps**:   
* Open https://discordapp.com/developers/applications/me          
* If you are required to log in your Discord account, do it      
* Click the button that says "New Application". Fill in the information and press "Create Application"     
* You will see the button "Create a bot account". If you are going to create a new account, press it. If you have an existing account, don't press it, but continue reading. Before you continue, write down the app ID.       
* Now open https://discordapp.com/channels/@me. Log out of your account, and login with your bot account.         
* Press F12 to open the Developer Console         
* Press the Network tab, and type a message. Click on the "typing" text that just appeared       
* Open Headers           
* Search for something like this: `authorization:alkdfOISDOn223welkD` (your token will be longer). Save it, and don't give it to anyone! If you give it, your account is at risk.    
* Now do the same with your account. Remember to type down both tokens!      
* Open Postman.   
* Postman will ask you to create an account. We don't need that, press Skip at the bottom   
* Press the word GET and change it to POST   
* In the field where it says "Enter request URL" type this: https://discordapp.com/api/oauth2/applications/:id/bot. Change `:id` to the ID you got (eg. /10101010101/bot)         
 __DON'T CLICK SEND!__   
* Press the button Headers. Press the field key, and a new row with a tick should appear. Make 2 rows (there will be 3 including the one that makes new rows). Type this in the first row: (syntax is key - value)  
`Authorization - your token, not the bot's one`   
`Content-Type - application/json`   
* Now press body, press raw and type this in the text field:
```
{
    "token": "putbottokenhere"
}
```
* Press Send! If you did everything correctly, you should have got this:
```
{
"username": "botnamehere", <--- your bot's username
"bot": true, 
"token": "bot-token", <--- token. SAVE IT! This is what you will login with
"avatar": "(some code or null)", <--- avatar token, it can be either something like 17281736hagdsauydgs or null. 
"discriminator": "0000", <--- This is the bot's tag. Just like the one you need to invite friends
"id": "132254000253894656" <--- your bot account ID
}
```
If you open your application page again, on the place where the "Create a bot account" button was, you will see your bot account's info. The token in there is your new username/password!    

__Congratulations!__ You just converted your bot account to a bot one in the API. That account now has that fancy bot badge!