# Audio Player
## Disnode Documentation

## Functions
### playFile(name, parsedMsg, cb)
* name (string) the name of the audio file
* parsedMsg (object) a parsedMsg is an object passed to a command via the command handler when the handler executes a command.
* cb (Function) return a function with a variable that hold a string value that could return one of two values "loud" is returned if the volume given is louder than the maxVolume option. "notfound" is returned when the user who makes the request is not in a voice Channel.

### stopPlaying(parsedMsg, cb)
* parsedMsg (object) a parsedMsg is an object passed to a command via the command handler when the handler executes a command.
* cb (Function) return a function with a variable that hold a string value that could return "notfound" when the user who makes the request is not in a voice Channel.

### listAll(path, callback, done)
* path (string) path to audio directory
* callback (function) sends the command back one by one as a string
* done (function) this is called when it is finished finding files

### findConnection(id, cb)
* This function's job is to verify that the given id matches a voice connection and send what voiceConenction it uses through the callback. this is used only internally in Audio Player to find what server to play audio on
* id is the  voice id of the voice channel to stop audio playback on
* cb is the callback used to send the verified connection object back to the function that needs it