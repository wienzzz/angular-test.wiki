# Determining the definition of word
Since main process here is to parse and process sentence and turn them into word occurence, it is important to define what "word" is first. Common definition for word is
```sh
a single distinct meaningful element of speech or writing, used with others (or sometimes alone) to form a sentence and typically shown with a space on either side when written or printed.
```
I am struggling at first for several reasons since separator is only space :
* is @instagram (e.g an instagram username) considered a word?
* is trailing or leading non word character (e.g: apostrophe, hyphen, dot, comma, etc) considered part of word?
* is singular character considered a word? (e.g: # or -)
* and so on..

I decide to go simple with below definition : 
1. word is separated by space
1. trailing comma and/or dot is not considered as part of word

# Unit test struggle
Honestly, I never used/touch unit testing before (as usually I run the test manually by human-hand to ensure all functionality) so writing a unit test would be a challenge. 
However, digging deep into unit testing it proves to be very helpful to do basic semantic and logic testing to our code.