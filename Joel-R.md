Download the csv file from https://github.com/rodriguezmDNA/pythonproblems (I downloaded the data originally from Keggle but put it on my github for easier access.

1. There is something funny about the headers. Use a pandas method to remove redundant data

<details><summary>1 (answer)</summary>
<p>

The first two rows contain both contain column names, use the first one (index 0) as a header and drop the other (which would be the first row, with index 0 - but technically, second row in the raw data)

```python
sfArt = pd.read_csv('sf-sf-civic-art-collection/sf-civic-art-collection.csv',header=0)
sfArt = sfArt.drop(0) # Remove the first row which has duplicated column names 
sfArt.head(5)
```

</p>
</details>

2. Which artist is the most frequent found in the collection, and how many paintings are there?


<details><summary>2 (answer)</summary>
<p>

```python
sfArt.artist.value_counts().head(1)
```

</p>
</details>



3. From this artist, what are the names and dates of his works?


<details><summary>3 (answer)</summary>
<p>

```python
freqArtist = sfArt.artist.value_counts().head(1).index[0]
sfArt[sfArt.artist == freqArtist][["created_at","title"]]
```

</p>
</details>


---

source: https://www.kaggle.com/san-francisco/sf-sf-civic-art-collection#sf-civic-art-collection.csv