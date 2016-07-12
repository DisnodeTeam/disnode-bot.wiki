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
         "desc": "Tests Context Calling!",       
          "usage": "testcontext"
`         

# Manager Functions 
### addSayCommand(command, say)     
**Creates a Say Command**            
`command` [String] - Command        
`say` [String] - String to Print on Command    
