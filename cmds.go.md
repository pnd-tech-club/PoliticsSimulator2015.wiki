**All functions in `cmds.go` should be called via main.go's main()'s primary game loop's case structure.**


    func load()

load currently does _nothing_, it is a \<WIP\>.


    func save()(whoops bool)

save - currently - takes no inputs, and will return a bool that is true if:

- directory reading
- creating file
- opening file
- reading file
- writing file

succeeds. Otherwise, false is returns if/when an error is encountered and/or something bad (might) happen, most likely an unnecessarily obtuse error will be spit back in your face, but the program _shouldn't_ crash or halt itself/panic. save will write a file with the .save suffix with the user's input as the prefix.

Eventually save() will save variables from gameplay and/or the game state/stage (when these features are implemented), enabling loading from the file and (optimally) full, or at least partial (read: majority) recovery from the previous state/session.


    func help()

help is simply a shortcut to a quick print statement that prints a string that should be edited to include all commands that the user should be able to execute, but does not generate this list autonomously.


