Today I've set up the basic bubble chart.\
Bubbles are created on the basis of the data.\
Each bubble gets a radius that is based on the minimum and maximum of the object quantity array.\
I've also created a sidebar for better UX.\
Each bubble is clickable and on click it sends it's geoname and object quantity which is been displayed in the sidebar.\

At the moment I am trying to change colors based on the object quantity.
```
let changeColorOnQty = function(d) {
	let dq = Number(d);
	switch(dq) {
		case 5 < 500:
			console.log('kleiner dan 500');
			break;
		case dq > 500 && dq < 5000:
			console.log('kleiner dan 500');
			break;
	}
};
```
I think that switch statements don't work with numbers, so I'll try if statement.

```
let changeColorOnQty = function(d, el) {
	let dq = Number(d);

	if (dq <= 500) {
		el.setAttribute('style', 'background: #f3f8fc');
	}
	 else if (dq > 500 && dq <= 1000) {
		el.setAttribute('style', 'background: #dbe7f4');
	}
	else if (dq > 1000 && dq <= 10000) {
		el.setAttribute('style', 'background: #a6c9df');
	}
	else if (dq > 10000 && dq <= 50000) {
		el.setAttribute('style', 'background: #72a8cf');
	}
	else if (dq > 50000 && dq <= 100000) {
		el.setAttribute('style', 'background: #679fc9');
	}
	else if (dq > 100000 && dq <= 200000) {
		el.setAttribute('style', 'background: #4e88bd');
	}
	else if (dq > 200000 && dq <= 400000) {
		el.setAttribute('style', 'background: #3369aa');
	} else {
		el.setAttribute('style', 'background: #143771');
	}
};
```
This did work.