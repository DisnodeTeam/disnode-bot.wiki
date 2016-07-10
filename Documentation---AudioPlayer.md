# Audio Player
## Disnode Documentation

## Functions
### playFile(name, parsedMsg, cb)
* name (string) the name of the audio file
* parsedMsg (object) a parsedMsg is an object passed to a command via the command handler when the handler executes a command.
* cb (Function) return a function with a variable that hold a string value that could return one of two values "loud" is returned if the volume given is louder than the maxVolume option. "notfound" is returned when the user who makes the request is not in a voice Channel.