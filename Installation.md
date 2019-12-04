Installation can be a challenge. Don't hesitate to ask!
***
* Install Visual Studio [Code](https://code.visualstudio.com/download)
* Install [node.js](https://nodejs.org/en/download/)
* npm install [coffeescript](https://www.npmjs.com/package/coffeescript)
* Add Extension `Run on Save` by emeraldwalk.
  * Add this configuration to `Run on Save`:
```
"emeraldwalk.runonsave": {
	"autoClearConsole":true,
	"commands": [
		{"match": "\\.coffee$", "cmd":  "cd ${workspaceRoot} && coffee.cmd -M -b -o js -c coffee"},
        ]
    },
```
  * Use `View|Output|Run On Save` to see the result of the transpilation.
* Copy three files from the template [project](https://github.com/ChristerNilsson/p5Dojo2/tree/master/ID)
  * [index.html](https://raw.githubusercontent.com/ChristerNilsson/p5Dojo2/master/ID/index.html)
  * [coffee/sketch.coffee](https://raw.githubusercontent.com/ChristerNilsson/p5Dojo2/master/ID/coffee/sketch.coffee)
  * [coffee/nilsson.coffee](https://raw.githubusercontent.com/ChristerNilsson/p5Dojo2/master/ID/coffee/nilsson.coffee)
* Add Extension `Live Server`
  * Start by clicking on `Go Live`