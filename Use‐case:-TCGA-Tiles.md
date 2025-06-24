In this use-case we'll be loading tensors and metadata from Praful's 

## SDK + Data

```javascript
embedStats = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))
url = 'https://raw.githubusercontent.com/PrafulB/fese/refs/heads/main/data/wsiPatchEmbeddings.json';
docs= await (await fetch(url)).json()
```

## Extracting embeddings

```javascript
vectors = docs.map(d=>d.embedding)
vectorsTsv = vectors.map(v=>v.join('\t')).join('\n')
embedStats.saveFile(vectorsTsv,"vectorsTCGAtiles.tsv")
```
## Extracting tissue type

```javascript
metaTsv = embedStats.docs2meta(docs,['tcgaClass'])
embedStats.saveFile(metaTsv,"metaTCGAtiles.tsv")
```
#### Sidenote for coders

For developers using the browser devTools as an IDE, importing the SDK dynamically may be particularly convenient. Note how code doesn't need to be updated back in github, keeping it all the SDK invocations local:

```javascript
metaTsv = (await (await import('./embedStats.mjs'))).docs2meta(docs,['tcgaClass'])
```
Of course, one has to remember to replace
```javascript
'./embedStats.mjs'
``` 
back to 

```javascript
'https://epiverse.github.io/embedStats/embedStats.mjs'
```
to update the github hosted version of the SDK.

#### Headless individual metadata, you'd never guess ;-)

If you are preparing your metadata tsv files for tensorflow projector, remember (or an error message will) that single column attributes (i.e. there is only one attribute, say ```['tcgaClass']``` in this use-case) does not expect the header line. You could fix that with

```javascript
metaTsv=metaTsv.replace(/^[^\n]+\n/,'')
```
# [tileTensor projection](https://projector.tensorflow.org/?config=https://gist.githubusercontent.com/jonasalmeida/981283ebc8fc66dff771178f08225c98/raw/5149bb547d531cf2e3472a5c7567e8e0ffbf8583/tileTensor.json).

[click for live projection](https://bit.ly/wsiTiles)

## Snapshots with and without neighbors.

#### All together
![Screenshot 2025-05-09 at 11 34 06 AM](https://github.com/user-attachments/assets/0197503a-9eea-4d2e-b102-c86c23b8caf8)
#### Closest neighbors
![Screenshot 2025-05-09 at 11 33 48 AM](https://github.com/user-attachments/assets/bbfb57dd-1dd1-4cff-8bad-93ae86607f09)
