# Chapter 7 Problem Set 1
## John
Practice with missing data
1. Create a DataFrame using
```python
import pandas as pd
import numpy as np
df = pd.DataFrame(np.random.randn(10, 10), columns= ['a','b','c','d','e','f','g','h','i','j'])
df.iloc[:7, 1:3] = NA
df.iloc[4:8, 5:8] = NA
df.iloc[:,9] = NA
df
```
2. Remove all rows where at least half the columns have missing data
3. Remove all columns where at least half the rows have missing data
4. Combine problems 2 and 3. Does the order matter?
5. Remove all rows which have NA in either column 'b' or 'f'