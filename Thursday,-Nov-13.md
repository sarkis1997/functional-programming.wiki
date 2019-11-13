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

