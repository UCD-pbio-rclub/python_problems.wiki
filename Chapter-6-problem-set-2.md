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

#### This question is related to 6.2 Binary Data Formats: Reading Microsoft Excel Files.
#### We are going to look at the list of ballroom dance athletes on World Dancesport Federation. 
Here is the link: https://www.worlddancesport.org/Athlete/List#divisionFilter=General&divisionFilter=Professional&genderFilter=Male&genderFilter=Female&statusFilter=Active&countryFilter=-1&ageGroupFilter=180&ageGroupFilter=179&ageGroupFilter=177&ageGroupFilter=178&ageGroupFilter=175&ageGroupFilter=176&ageGroupFilter=197&ageGroupFilter=198&ageGroupFilter=199&ageGroupFilter=200&ageGroupFilter=201&ageGroupFilter=202&ageGroupFilter=203&ageGroupFilter=204&profileFilter=false&formAction=&Column=AgeGroup&Direction=Ascending&page=1&pageSize=25

### 1. Please download all data from the website and make a dataFrame.

<details><summary>Answer</summary>
<p>

```python
# Download the excel file from the website.

xlsx = pd.ExcelFile('HW6/WDSF Athletes on 2019-01-20.xlsx')
Athletes = pd.read_excel(xlsx, 'Couples')
Athletes.head()

```
</p>
</details>

### 2. Please calculate the number of athletes from each country. Which countries are the top 3 countries have the highest number of athletes in dancesport?

<details><summary>Answer</summary>
<p>

```python
Athletes_Representing = Athletes['Representing']
Athletes_Representing.value_counts()
```
</p>
</details>

### 3. Let's focus on the top1 country that you find from question 2. Make a new excel file with only the athletes from this country and please calculate the number of athletes from each age group in this country.

<details><summary>Answer</summary>
<p>

```python
Top1Athletes = Athletes.Representing.value_counts().head(1).index[0]
Top1Athletes
RussiaAthletes = Athletes[Athletes.Representing == Top1Athletes]
RussiaAthletes
RussiaAthletes.to_excel('HW6/RussiaAthletes.xlsx')
RAthletes_Age = RussiaAthletes['Age group']
RAthletes_Age.value_counts()
```
</p>
</details>


## Rie

I used the stat from Golden State Warriors (https://www.nba.com/warriors/stats).

1. Get the players' stat. (This site contains two tables, so pick up one of the tables to work with). 

<details><summary>Answer</summary>
<p>

```python
data = pd.read_html('https://www.nba.com/warriors/stats', header=0)
table1 = data[0]
# I tried to use requests.get(), but got an error message. 
```
</p>
</details>

2. Convert the extracted data to binary format. 

<details><summary>Answer</summary>
<p>

```python
dat2 = dat1.to_pickle('dat2_pickle')
pd.read_pickle('dat2_pickle') #just for confirmation 
```
</p>
</details>

## Junqi 
From the 1st 250 inputs of the UC Davis page on thegradcafe (https://www.thegradcafe.com/survey/index.php?q=uc+davis&t=a&o=&pp=250)

1. Get the DataFrame 

<details><summary>Answer</summary>
<p>

```python
frame = pd.read_html('https://www.thegradcafe.com/survey/index.php?q=uc+davis&t=a&o=&pp=250', header=0)[0]
print(type(frame))
```
</p>
</details>

2. Find out the most frequent program that people reported in this page.

<details><summary>Answer</summary>
<p>

```python
program = frame['Program (Season)'].value_counts().head(1)
print(program) 
```
</p>
</details>

3. Try the whole process on all the inputs in the database. (Hint: return all the DataFrame into a list and then use pd.concat(dataframe_list). Be careful this method will fuse the DataFrames with their headers. Think how to solve this.) 

## Kae

I want to bake a cake for my friend's birthday. 
I found [this](http://www.recipepuppy.com/about/api/) API with lots of recipes, and I want to find a recipe for a **cake** with **nutella** in it. However, my friend is allergic to eggs, so I can't use any recipes that include eggs.

Please find recipes (and their URLs) of cakes that won't make my friend sick!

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