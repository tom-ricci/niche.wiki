### Installation
Add [the package](https://github.com/tom-ricci/niche/packages/763418) to your project.
### Usage
First, require the package:
```js
let niche = require('@tom-ricci/niche');
```
Then, call niche:
```js
niche(/*the module you want to use*/);
```
For example:
```js
let niche = require("@tom-ricci/niche");

function getValues() {
  niche("fetcher", [0, "./assets/data.json", function(data){
    console.log(data);
  }]);
}
```