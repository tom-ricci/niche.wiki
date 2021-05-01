## A module to make fetching text and JSON easier.
### Niche:
```js
fetcher
```
### Arguments:
```js
[0|1, url, action(data)]
```
`0|1` **Tnteger**: The type of variable to return. `0` for JSON, `1` for text.

`url` **String**: The url to fetch the information from.

`action(data)` **Function**: What you want to do to the data.
### Usage:
```js
niche("fetcher", [0|1, url, function(data){}]);
```
### Example:
```js
niche("fetcher", [0, "./assets/data.json", function(data){
  console.log(data);
}]);
```
This example will use the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) to store the information in `./assets/data.json` and log it to the console.