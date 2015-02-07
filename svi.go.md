**The `"svi"` package is provided by `svi.go` which should be `go install`'ed independently at compile-time. The `"svi"` package is intended to be portable within Tech Club Go programs and its encouraged therewithin or the addition thereto should be strongly considered if expansion of `svi.go`'s use and content are desired (which it should be).**

    func Filereader(filename string)(lines []string, success int)

Filereader will take the name of a file, read it into memory, then split the contents by line, placing the now-divided file into a string array ([]string) and returning it, plus an integer that equals 0 on success and 1 on failure (to open/read the file).


    func filecheck(e error)

filecheck is useless, but illustrates function interaction (for education or whatever) and should only be called ever by `metaread()`. The input is an "error" type that is checked for failure (nil means everything is a-ok), then attempts to recursively exit every function (eventually ending the program) if possible.


    func metaread()

metaread was the Metareader() (see: main.go) that never was,, but exists for demonstration purposes of a different approach to reading a file than was used in Metareader().


     func YorN(prompt string) (newinputz string, tf bool)

YorN takes in a question string which should be formatted similar to: "Do you like apples?". YorN will then append a " [y/n]: " to the end of the string and get the user's response and process it for a yes/no/y/n response (downcasing it in the process). After receiving a valid yes/no/y/n response YorN will return the yes or no in the form of "y" or "n" and a boolean that is true if everything is a-ok and false if something went horribly wrong.


    func Random(min, max int)(newnum int)

Random takes a minimum and a maximum integer value for a range and then returns an integer up to, but not including the max from the min (including the min as a possibility) pseudo-randomly. The actual random-ness is very, very questionable; anyone willing to write a better random-number-in-a-range-style function is strongly encouraged to do so, the status quo exists soley due to laziness and necessity on short notice.



