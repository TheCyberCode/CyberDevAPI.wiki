## Using the Auth (Checking if player has permission)

Code:

        if(CyberDevAPI.Auth(user, "YourPermHere", CyberDevAPI.ChatColour("&cYou do not have permission to do that!"))){ 
          return true;
        }

