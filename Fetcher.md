## A module to make fetching text and JSON easier.
### Niche:
```js
fetcher
```
### Arguments:
```js
[0|1, url]
```
`0|1`: The type of variable to return. `0` for JSON, `1` for text.

`url`: The url to fetch the information from.
### Usage:
```js
niche("fetcher", [0|1, url]);
```
### Example:
```js
let data = niche("fetcher", [0, "./assets/data.json"]);
```
This example will use the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) to store the information in `./assets/data.json` into the `data` Object.