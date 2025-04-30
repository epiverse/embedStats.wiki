The analysis of embedded spaces will need, at a minimum, two data structures. One will contain the embedding coordinates, and the other will provide the metadata describing the attributes of the entities embedded (text reports, images, etc). In this section we'll load a few data structures containing both, assorted from work by Lee, Praful, Jeya, Inês, Daniel and Lorena. Let's set the table using the following snippet:

```javascript
console.log(`data structures study at \n${Date()}`);
embedStats = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))
mason =  await (await fetch('https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/dceg_publications_title-abstract_gemini.json')).json()
praful = await embedStats.unzipURL('https://raw.githubusercontent.com/epiverse/pathembed/refs/heads/main/tcgaSlideEmbeddings.json.zip')
```
## Mason
### extract embedding vectors
```javascript
await mason.map(docs=>docs.embeddings[0].vector)
```
### extract metadata
```javascript
await embedStats.masonMeta2tsv(['id','journalTitle','year','keywords'],mason))
```
## Praful
### Extract embedding vectors
```javascript
praful.map(x=>x.embedding)
```