In this use-case we'll be loading tensors and metadata from Praful's 

## DK + Data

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
embedStats.saveFile(vectorsTsv,"vectorsTCGAtiles.tsv")
```