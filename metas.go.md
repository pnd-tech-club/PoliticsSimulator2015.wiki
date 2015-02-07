    type Pstats struct

Pstats is a struct that contains only string values that are (in this order, as of 2/7/2015):

1. name (metatype name)
2. pwr (power, can be any integer from -5 to 5)
3. inf (influence, -5 to 5)
4. int (intelligence, -5 to 5)
5. wlth (wealth, -5 to 5)
6. rpt (reputation, -5 to 5)
7. bt (blood type, should be a raw string, use capitalization)
8. pol (political spectrum rating, -5 to 5, with -5 being the most leftist and 5 being the most right-wing)
9. hou (house, use the first letter of the respective - identifying - house, capitalize the letter)

See: `Example.meta` for further explanation and `Default.meta` for the definitive functional implementation thereof.

_Note_: this means that you must convert the strings to integers (or whatever) if you wish to utilize their respective values for calculations (which you should, at some point, stats are _probably_ more than just eyecandy and egotistical stipulation).


    func Metareader(metaname string)(newpstats Pstats, success int)

Metareader takes in a string that should already be the complete file name (i.e. "Default.meta"), etc. Metareader opens the given `.meta` file and reads in the interior stats (this is specialized to the standard provided by `Example.meta`), then returns the values as a Pstats struct and an integer that equals 0 when file reading succeeds and 1 when file reading fails. Metareader should not be explicitly called as a stand-alone function, but rather only when the loading of player stats is necessary, supporting code is required to generate/send the proper filename.

_Note_: this integer does not necessarily imply that the values within the file were/are correct, nor that the values within the file were read properly, simply if the was "read," period. 

