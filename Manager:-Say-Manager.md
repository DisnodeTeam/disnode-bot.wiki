# Manager Data
### name:
`SayManager`
### options:
_none_


# Manager Commands
### Add Say    
**Creates A New Custom Say Command**         
`
         "cmd": "addSay",
          "context": "SayManager",
          "run": "cmdAddSay",
          "desc": "Create a new say command!",
          "usage": "addSay [command] [response]"
`         

# Manager Functions 
### addSayCommand(command, say)     
**Creates a Say Command**            
* `command` [String] - Command        
* `say` [String] - String to Print on Command    
