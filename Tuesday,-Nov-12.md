Followed a lecture given by Danny.

Been struggling all day with fetching data on a proper way.
Before I fetched data like this:

```
const fetchString = fetch(url+"?query="+ encodeURIComponent(query) +"&format=json");
let dataRaw = [];

(fetchData => {
    fetchString
    .then(res => res.json())
    .then(json => {
        dataRaw = json.results.bindings
        loopData()
        dataRaw.forEach(filterHTML)
    })
})()
```

Now I am fetching data like:

```
const newQuery = function(x, y) {
	return (x+"?query="+ encodeURIComponent(y) +"&format=json");
};

export let fetchData = function(url, herkomst) {
	return fetch(newQuery(url, herkomst))
		.then(response => response.json(response))
		.then(data => {
			let dataRaw = data.results.bindings;
			dataRaw.forEach(function (item) {
				fetchedData.push(item);
			})
		})
};
```

I am saving my queries in a different file.\
In the main app file, I can now call the function like: `fetchData(url, herkomst);`\
The 'url' and 'herkomst' parameters are variable, so I can reuse the function with just passing different variables.\
In my case the first parameter is always the same url, but the second one is variable.\
I import these from my queries file, where all my queries are stored. \
So the function I wrote is reusable for every query I want to fetch data for.

The only problem I'm struggling with is that every time I call this fetch function, it saves all the data in the same array (`fetchedData`).\
I need to figure out a way to fix this issue, so I can make links between the nested objects of the dataset.

I've sold this issue through the following code:\
```
fetchData(url, herkomst)
	.then(data => {
		let newArr = data.map(
			item => {
				return item
			}
		)
		console.log(newArr)
	});
```
I fetch the data through the function that returns the data.\
After fetching, I can do anything with the data, like for instance looping through it and making a new array which I console.log.