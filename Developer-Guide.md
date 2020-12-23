# Project structure
## `/src` Source folder
### `intern`
The sourcefolder has an `intern` part, where the code for internal stuff like the [renderpage](https://developer.catrobat.org/Catblocks/develop/) and the playground ([exact copy from google](https://github.com/google/blockly/blob/gh-pages/tests/playground.html)) is. This code won't be executed when exposed as library. So it is never used in productional environment.


### `library`
In the `library` folder we have the code which is used in productional environment. The class `CatBlocks` from `library/js/lib.js` gets exposed as `window.CatBlocks` when the webpacked library is loaded.

### `common`
The `common` folder contains the parser which converts the XML content from the android XStream library to an JavaScript usable JSON format.

### what does the parser, what the library
### where is the project included (link to share)
### what to do before PR
### how to debug on vscode