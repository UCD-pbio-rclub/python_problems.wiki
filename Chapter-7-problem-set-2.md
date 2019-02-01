# Chapter 7 problem set 2
## John
Find me Beer using this https://api.openbrewerydb.org/breweries?

1. Create a dataframe using the api address above with every brewery in the database. Will need to use page and per_page as parameters. per_page max is 50

2. Filter this data set down to only micro breweries in states that with begin and end with the same letter

3. From the breweries found in part 2, find the farthest north, south, east, and west breweries. You may need to change the dtype of the columns


## Rie  

1. Read csv data named "sRNAalignmentToTE.ForChap7Assignment.013119.csv" in my depository.Inspect the data. (https://github.com/UCD-pbio-rclub/python-data-analysis_RieU/blob/master/sRNAalignmentToTE.ForChap7Assignment.013119.csv)

2. Some columns have number in percentage inside of the parentheses. Remove those parentheses, then place the values inside of parentheses to the separate columns.

## Kae

Let's do some regex practice!

1. Create a random DNA sequence of length 30. Using regex, please convert the DNA sequence to RNA. 

<details><summary>Answer</summary>
<p>

```python
import re
import random

def seqstring(len):
    return ''.join(random.choice("ATCG") for _ in range(len))

DNA=seqstring(30)

regex=re.compile("T")
RNA=(regex.sub("U",noambi))
print(RNA)
```
</p>
</details>  

2. I work for telemarketing company and I've been given a list of phone numbers the branch needs to call today. Luckily for me, I'm only responsible for calling properly formatted (XXX)XXX-XXXX numbers with area codes of either 603 or 503. What regular expression can I use to pull these numbers from my list?
Try [this](https://pythex.org) if you're having trouble.

<details><summary>Answer</summary>
<p>

```
^\((?:603|503)\)[0-9]{3}-[0-9]{4}$
```
</p>
</details>  