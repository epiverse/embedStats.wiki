Documenting and discussing [embedStats SDK](https://github.com/epiverse/embedStats/blob/main/embedStats.mjs).

***

## SDK architecture

embedStatsSDK was developed entirely as a in-browser JavaScript Software Development Kit (SDK), using [ES6 modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules). A a matter of style, the ES6 modules are, as much as possible, imported dynamically close to the point where the module is needed. See, for example, how the second line of the function unzipURL satisfies a dependency on the JSZip module, only when needed. Note the modern design of JS only loads modules only once. As a consequence, if the analysis does not include compressed data files, the JSZIP dependency doesn't exist at all, and won't be imported.

## Calling SDK modules

```javascript
embedStats = await (await import('https://epiverse.github.io/embedStats/embedStats.mjs'))
```