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

## Joel R.

This is an API that might be cool to to use also in the next chapter when we use regular expressions. It can search for lyrics, using the artist/band and song 

The url is 
<a href="https://api.lyrics.ovh/v1/"> https://api.lyrics.ovh/v1/ </a>

First, we define the parameters of the search (band AND song)

```python
artist = "queen" #try to use full names
song = "bohemian rhapsody" #with spaces
# This is how the url would look:
url = 'https://api.lyrics.ovh/v1/' #an API that searches lyrics
url= url + artist.lower() + "/" + song.lower()
```

1. How would you interact with the API in python to get the lyrics?

<details><summary>Answer</summary>
<p>

```python
import requests
request = requests.get(url)
request #response should be 200
response = request.json()

```
</p>
</details>

2. What is returned?

<details><summary>Answer</summary>
<p>

```python
print (response)
```
</p>
</details>

<br>
3. what type of object is returned by the request?

<details><summary>Answer</summary>
<p>

```python
type(resp)
```
</p>


<details><summary>3.b</summary>

Could you <em>directly<em> update the key to contain the name of the song  instead of the text "lyrics"?
<p>
```python
Not really, keys are immutable
```
</p>
</details>


</details>
</details>

4. How can you unpack the lyrics into a string object?

<details><summary>Answer</summary>
<p>

```python
lyrics = list(response.values())[0]
print (lyrics)
```
</p>
</details>

## Julin

There is a [RESTful API to query NWS weather forecasts.](https://www.weather.gov/documentation/services-web-api)

I am going to make your life somewhat easier by providing you with a URL that you can use:
`https://api.weather.gov/points/38.5449%2C-121.7405/forecast` will get you the forecast for Davis.

In python get the data returned by that url and parse it to give you a data frame with the name of the day, temperature, wind speed and direction, and the detailed forecast.

<details><summary>Answer</summary>
<p>

```python
import requests

import pandas as pd

url = "https://api.weather.gov/points/38.5449%2C-121.7405/forecast"

resp = requests.get(url)

data = resp.json()

weather = pd.DataFrame(data['properties']['periods'], columns=['name', 'temperature', 'windSpeed', 'windDirection', 'detailedForecast'])
```
</p>
</details>

## Min-Yao

We are going to look at a calendar of all ProAm ballroom dance events in 2019 and future. 
1. use `requests.get(url)` and `pd.read_html` to get all event data from the website. What is the difference?


<details><summary>Answer</summary>
<p>

```python
import requests
url = 'http://www.wdcdance.com/index.php/competitive-dance/calendar-all-events'
resp = requests.get(url)
resp
data = resp.json()

# I am not sure how to get URL of a website for JSON. Could anyone help me with this?

tables = pd.read_html('http://www.wdcdance.com/index.php/competitive-dance/calendar-all-events')
len(tables)

# read_html works. 
```
</p>
</details>

2. You may notice that this generates 93 tables. How to put all of them in one table?

## Kae

I want to bake a cake for my friend's birthday. I found [this](http://www.recipepuppy.com/api/) API with lots of recipes. I'd like to find one that is a **cake** with **nutella** in it. However, my friend is allergic to eggs, so I can't use any recipes with eggs in them.

Please find some recipes (and their links) that will not make my friend sick!


<details><summary>Answer</summary>
<p>

```python

url = "http://www.recipepuppy.com/api/"

parameters = {"i": "nutella", "q" : "cake"}

resp = requests.get(url, params=parameters)

data = resp.json()

searchreturn = data['results']

for all in searchreturn:
    if 'egg' not in all['ingredients']:
        print(all['title'] + " : " + all['href'])
```
</p>
</details>