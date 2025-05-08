The analysis of embedded spaces will need, at a minimum, two data structures. One will contain the embedding coordinates, and the other will provide the metadata describing the attributes of the entities embedded (text reports, images, etc). In this section we'll load a few data structures containing both, assorted from work by Lee, Praful, Jeya, Inês, Daniel and Lorena. Let's set the table using the following snippet:

```javascript
console.log(`data structures study at \n${Date()}`);
embedStats = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))
mason =  await (await fetch('https://raw.githubusercontent.com/epiverse/pubCloud/refs/heads/main/dceg_publications_title-abstract_gemini.json')).json()
praful = await embedStats.unzipURL('https://raw.githubusercontent.com/epiverse/pathembed/refs/heads/main/tcgaSlideEmbeddings.json.zip')
```
## Mason
### Extract embedding vectors
```javascript
await mason.map(docs=>docs.embeddings[0].vector)
```
### Extract metadata
```javascript
await embedStats.masonMeta2tsv(['id','journalTitle','year','keywords'],mason)
```
## Praful
### Extract embedding vectors
```javascript
vectorsPraful = praful.map(x=>x.embedding)
```
Note how "praful" is an array of objects where one of the attributes is "embedding" while "mason" stores the vectors as an entry in the attribute "embeddings". The resulting array of embedding vectors is of course the same, and can readily be converted in a tsv file that, for example, [tensorflow projector](https://projector.tensorflow.org) could consume. Let's start by recalling the number of points, ```n=1833``` and the dimensionality of each of them, ```m=768```:

```javascript
n = vectorsPraful.length
m = vectorsPraful[0].length
```
and now format them as tsv, creating a table with ``` n=1833 rows```, each with ```m=768 values```:

```javascript
tsvPraful = vectorsPraful.map(v=>v.join('\t')).join('\n')
// creating "vectorsPraful.tsv" file in downloads folder, 
// that Excel will have no trouble loading as a ```n x m``` table:
embedStats.saveFile(tsvPraful,"vectorsPraful.tsv")  
```
which TFprojector will be happy to display:
![tsvPraful](https://github.com/user-attachments/assets/cf29c762-c594-49b2-a015-6d70277bf1c7)

### Extract metadata
Praful's original object array treats vector embeddings just like a metadata attribute, i.e. ```praful.map(x=>x.embedding)```, will extract the embeddings. Similarly, the creation of a tsv file with metadata should be straight forward. Note the embeddings array, ```vectorPraful```,  has 1833 entries, but the associated attribute ```sumbitter_id``` only has 662 unique submitters. The metadata format could therefore be used to study which submitters are associated with more than one submission.

#### Count unique submitter_id
Checking the ```662``` unique count:
```javascript
uniqueLength = [... new Set(praful.map(x=>x.submitter_id))].length
```
### Metadata String
Generating metadata file for tensorflow projector
```javascript
tsvPrafulMeta = (await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))).docs2meta(praful,['submitter_id','case_id'])
```
```javascript
(await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))).saveFile(tsvPrafulMeta,'tsvPrafulMeta.tsv')
```