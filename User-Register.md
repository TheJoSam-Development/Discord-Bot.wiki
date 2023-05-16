# User Register
### WARNING! This feature is not fully finished
***

If you want to use the current User Register
_Currently only Manual addition_

The Register must first be integrated (will be added soon) or u make this happen with your plugin/command.  
User Registers made are currently not encrypted, all information you need about an registered user you will find with 3 simple functions

Here you will find an short **How To**:  

Firstly import the user register using the sysdir method
```
import sys

currentdir = os.path.dirname(os.path.realpath(__file__))
parentdir = os.path.dirname(currentdir)
sys.path.append(parentdir)
# Now you can import anything of this Bot

from api import user_register
```

Now you can create an UserRegister object (for best performance add this anywere so it is only loaded once)  
```
register = user_register.UserRegister('yourpathtofile.csv')
```

To add or remove an User
```
# Add user
register.add_user(user) # user must be an discord user object

# Remove user
register.delete_user() # Not Implemented yet
```

Or your most needed feature is reading data
```
register.get_user_by_id(user_id[str]) # Discord user ID as input
```

***
### NOTE
This is still an early version and will be modified heavily,
so watch after updates that changed the Register this page