Documenting and discussing [embedStats SDK](https://github.com/epiverse/embedStats/blob/main/embedStats.mjs).

***

## SDK architecture

embedStatsSDK was developed entirely as a in-browser JavaScript Software Development Kit (SDK), using [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules). A a matter of style, the ES6 modules are, as much as possible, imported dynamically close to the point where the module is needed. See, for example, how the second line of the function unzipURL satisfies a dependency on the JSZip module, only when needed. Note the modern design of JS only loads modules only once. As a consequence, if the analysis does not include compressed data files, the JSZIP dependency doesn't exist at all, and won't be imported.

## Calling SDK modules

```javascript
embedStats = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))
```
Once the SDK is loaded, its modules can be called individually, for example by loading and decompressing a remote file describing an embedded space for Digital Pathology, created by sampling tiles from Whole Slide Images (WSI)

```javascript
docs = await embedStats.unzipURL()
```  

This example illustrates three features of this SDK worth a closer look. The first one is that the [async-await](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Network_requests) pattern is being used to process the data asynchronously. As a consequence, individually module calls can also be made as single liners, as shown below to illustrate this second feature, which is particularly convenient when using the web browser development tools as an IDE.

```javascript
docs = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs')).unzipURL()
```
Finally, you will have noticed that, so far, we've always have a default URL populate that parameter. This third feature is a matter of convenience - such that the default calls are ready as illustrations of what the individual modules do. This implies that if a cascade of modules are involved in a workflow, the cascade of default calls should be configured to work by default as well individual calls. We'll illustrate the cascading later in this documentation (we'll link it back here). Here's an example of a parameterized asynchronous call to retrieve the **much larger** (it will take a minute...) embedded space defined by pathology reports provided by The Cancer Genome Atlas, by "TCGA-Reports: A Machine-Readable Pathology Report Resource for Benchmarking Text-Based AI Models" [https://pmc.ncbi.nlm.nih.gov/articles/PMC10935496](https://pmc.ncbi.nlm.nih.gov/articles/PMC10935496).

```javascript
docs = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs')).unzipURL('https://raw.githubusercontent.com/epiverse/pathembed/refs/heads/main/tcgaPathReports.json.zip')
```