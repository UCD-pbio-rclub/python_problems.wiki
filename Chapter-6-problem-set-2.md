Ch. 6

## John D.
We are going to being looking at NFL player stats for the 2018 season

1. Using the information provided [here](http://api.fantasy.nfl.com/v1/docs/service?serviceName=playersStats) create the proper url to use with `requests.get(url)` to get the overall stats for each player for the season.

<details><summary>Answer</summary>
<p>

```python
url = 'http://api.fantasy.nfl.com/v1/players/stats'
resp = requests.get(url)
resp
```
</p>
</details>

2. Process the JSON of the response and create a pandas data frame with columns for each player's name, position, team, and season points

<details><summary>Answer</summary>
<p>

```python
data = resp.json()
data2 = data['players']
data3 = pd.DataFrame(data2, columns=['name', 'position','teamAbbr', 'seasonPts'])
```
</p>
</details>

3. Find the top five quarterbacks this season based on points

<details><summary>Answer</summary>
<p>

```python
data3[data3['position']=='QB'].sort_values(by=['seasonPts'], ascending=False).head()
```
</p>
</details>
