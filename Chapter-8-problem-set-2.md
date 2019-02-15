# Chapter 8 problem set 2

## John

I decided to write a function that produces random bingo balls.
```python
import random
def RandomBingoNumber():
    letter = random.choice('BINGO')
    if letter == 'B':
        number = str(random.randint(1,16))
    if letter == 'I':
        number = str(random.randint(16,31))
    if letter == 'N':
        number = str(random.randint(31,46))
    if letter == 'G':
        number = str(random.randint(46,61))
    if letter == 'O':
        number = str(random.randint(61,76))
    call = {letter:[number]}
    return call
```
Using this function and everything we have learned so far in this book, create a valid bingo card in the form of a data frame. The numbers on your card must be generated using the function above. There are simpler ways to do this, but we going to do it the hard way. Output should look like this:  
![Bingo Card](https://github.com/UCD-pbio-rclub/python-data-analysis_JohnD/blob/master/examples/BingoCard.PNG?raw=true)
