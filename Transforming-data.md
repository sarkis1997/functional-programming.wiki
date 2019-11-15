## Data
This data contains the study debt of students.
The variable is the amount of study debt, which is displayed in ranges or text.

## Choices / Features
* Calculate average of numbers
* Empty cells are converted to 0
* Textual 'no study debts' are converted to 0
* Title is kept
* More than 25000 is converted to 27500, because every range of numbers is increased by 5000 and the half is its average. So increasing with 2500 is in my opinion the best choice to make for the 'more than 25000' cell.

| Hoe hoog is je studieschuld op dit moment? |
|--------------------------------------------|
| 1000-5000                                  |
| Geen studieschuld                          |
| 5000-10000                                 |
| Geen studieschuld                          |
| 1000-5000                                  |
| Geen studieschuld                          |
| 20000-25000                                |
| Geen studieschuld                          |
| Geen studieschuld                          |
|                                            |
| Geen studieschuld                          |
| 15000-20000                                |
| 10000-15000                                |
| Geen studieschuld                          |
| Geen studieschuld                          |
| Geen studieschuld                          |
| 5000-10000                                 |
| 15000-20000                                |
| 15000-20000                                |
|                                            |
| Meer dan 25000                             |
| 5000-10000                                 |
| 15000-20000                                |
| Geen studieschuld                          |
| 5000-10000                                 |
| 5000-10000, 15000-20000                    |
| Geen studieschuld                          |
| Geen studieschuld                          |
| Geen studieschuld                          |
| 10000-15000                                |
| 5000-10000                                 |
| 20000-25000                                |
| 10000-15000                                |
| 1000-5000                                  |
| 1000-5000                                  |
| Geen studieschuld                          |
| 1000-5000                                  |
|                                            |
| Geen studieschuld                          |
| Geen studieschuld                          |
| Geen studieschuld                          |
| 10000-15000                                |
| Meer dan 25000                             |
| 10000-15000                                |
| Geen studieschuld                          |
| 15000-20000                                |
| 5000-10000                                 |
| 1000-5000                                  |
| Geen studieschuld                          |
| Meer dan 25000                             |
| 1000-5000                                  |
| Meer dan 25000                             |
| 15000-20000                                |
| 10000-15000                                |
| 5000-10000                                 |
| 5000-10000                                 |
| 15000-20000                                |
| 5000-10000                                 |
| Geen studieschuld                          |
| Meer dan 25000                             |
| 20000-25000                                |
| 20000-25000                                |
| 1000-5000                                  |
| 10000-15000                                |
| Geen studieschuld                          |
| Geen studieschuld                          |
| Geen studieschuld                          |
| Geen studieschuld                          |
| 1000-5000                                  |
| 1000-5000                                  |
|                                            |
| Geen studieschuld                          |
| 5000-10000                                 |
| 20000-25000                                |
| 1000-5000                                  |
| 15000-20000                                |
| Geen studieschuld                          |
| Geen studieschuld                          |
| Meer dan 25000                             |
| Geen studieschuld                          |
| Geen studieschuld                          |
| 10000-15000                                |


## Complete code

```

function cleanData(data) {
	// make an array of the string and split it on new line
    const array = data.split(/\n/);
    // make a new array in the array that splits on '-' to separate 2 values
    const items = array.map(item => {
        return item.split('-')
    });

    // make a new array of the item array
    return items.map(item => {
    	//check the length of each array, if it's 1 do more checks
        if (item.length == 1) {
        	// if value is empty or 'geen studieschuld' return 0
	        if (item == "" || item == "Geen studieschuld") {
		        return item = 0;
	        }
	        // else return 27500 (more then 25000)
	        return item = 27500
        }

        // If it's more than 1 item, it's a range of numbers [[1500][2000]]
        let range = item.map(value => {
            // Because quirks (like more then 2 values seperated with ',' in the range)
            if (value.includes(', ')) {
                return Number(value.split(', ')[0]) // Throw away second value after ,
            }
            return Number(value) // array of numbers
        });

        // here gets the average calculated.
	    // accumulating the values and dividing by the length of the range
        return range.reduce((accumulator, currentNumber) => {
            let average = (accumulator + currentNumber) / range.length;
            // check if it's a whole number, if it's not fix to max 2 decimals
            if (average % 1 !== 0) {
	            return average.toFixed(2)
            }
            return average
        })
	        .toString() //Make strings of numbers
	        .replace('.', ',') //] + replaces all decimals
    })
	    .join("\r\n") //makes one string (with new line) of the items array
}
```

### Pattern
```
const array = string.split(/\n/)
    const items = array.map(item => {
        return item.split('-')
    })
```
1. Split the string into an array based on new line and store in const array.
2. Map (makes new array based after executing function for each item) array into const items.\
Split each item to 2 numbers and return it to const items.\
<br>
<br>

``` 
return items.map(item => { }
```
* In this function will be the following logic.
* 1.1 if statement
    * if a item contains 1 name(key): 
```
if (item.length == 1) {
    if (item == "" || item == "Geen studieschuld") {
                    return item = 0;
                }
    else if (item == "Hoe hoog is je studieschuld op dit moment?") {
        return item;
    }
    return item = 27500
}
```
* 1.2 if statement in if statement
    * Check if:
        * the values are empty or 'geen studieschuld' and return 0
        * check if title
        * else return 27500 (this is where the value is 'meer dan 25000')

* 2.1 Else create variable
    * create a variable 'range' to calculate the average
        * map function which tests each value on containing a ','
            * if true:
               1. return the strings as Numbers
               2. split the value on the first ',' (which throws away the second value)
            * else: return the strings as Numbers
```
let range = item.map(value => {
            // Because quirks
            if (value.includes(', ')) {
                return Number(value.split(', ')[0]) // Throw away second value after ,
            }

            return Number(value) // array of numbers
        })
```
* 3.1 Calculate average
    * return function to items.map function which reduces all the range values to a single value with some logic.
    * Logic for reduce() --> accumulator + currentNumber --> counts up all the numbers and divide by the length of the items.
    * Check if the number is a whole number by dividing by 1 and checking the remainder.
       * if it's remainder is not 0, fix the decimals to 2 and.
       * else return the average number
    * Turn the number into a string
    * Replace all '.' with ',' for European writing style.
    * Join() turns the array into a string, the parameter I passed adds a new line for each array element when concatenating to string. (So I can copy paste the string back into the Excel sheet)
```
        return range.reduce((average, currentNumber) => {
            return (average + currentNumber) / range.length
        }).toString().replace('.', ',') //Make string of number + replaces the decimal
    }).join("\r\n") //makes string (with new line) of the items array
}
```
## Result
| Hoe hoog is je studieschuld op dit moment? |  Hoe hoog is je studieschuld op dit moment? |
|--------------------------------------------|---------------------------------------------------------------|
| 1000-5000                                  | 3000                                                          |
| Geen studieschuld                          | 0                                                             |
| 5000-10000                                 | 7500                                                          |
| Geen studieschuld                          | 0                                                             |
| 1000-5000                                  | 3000                                                          |
| Geen studieschuld                          | 0                                                             |
| 20000-25000                                | 22500                                                         |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
|                                            | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 15000-20000                                | 17500                                                         |
| 10000-15000                                | 12500                                                         |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 5000-10000                                 | 7500                                                          |
| 15000-20000                                | 17500                                                         |
| 15000-20000                                | 17500                                                         |
|                                            | 0                                                             |
| Meer dan 25000                             | 27500                                                         |
| 5000-10000                                 | 7500                                                          |
| 15000-20000                                | 17500                                                         |
| Geen studieschuld                          | 0                                                             |
| 5000-10000                                 | 7500                                                          |
| 5000-10000, 15000-20000                    | 8333,33                                                       |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 10000-15000                                | 12500                                                         |
| 5000-10000                                 | 7500                                                          |
| 20000-25000                                | 22500                                                         |
| 10000-15000                                | 12500                                                         |
| 1000-5000                                  | 3000                                                          |
| 1000-5000                                  | 3000                                                          |
| Geen studieschuld                          | 0                                                             |
| 1000-5000                                  | 3000                                                          |
|                                            | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 10000-15000                                | 12500                                                         |
| Meer dan 25000                             | 27500                                                         |
| 10000-15000                                | 12500                                                         |
| Geen studieschuld                          | 0                                                             |
| 15000-20000                                | 17500                                                         |
| 5000-10000                                 | 7500                                                          |
| 1000-5000                                  | 3000                                                          |
| Geen studieschuld                          | 0                                                             |
| Meer dan 25000                             | 27500                                                         |
| 1000-5000                                  | 3000                                                          |
| Meer dan 25000                             | 27500                                                         |
| 15000-20000                                | 17500                                                         |
| 10000-15000                                | 12500                                                         |
| 5000-10000                                 | 7500                                                          |
| 5000-10000                                 | 7500                                                          |
| 15000-20000                                | 17500                                                         |
| 5000-10000                                 | 7500                                                          |
| Geen studieschuld                          | 0                                                             |
| Meer dan 25000                             | 27500                                                         |
| 20000-25000                                | 22500                                                         |
| 20000-25000                                | 22500                                                         |
| 1000-5000                                  | 3000                                                          |
| 10000-15000                                | 12500                                                         |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 1000-5000                                  | 3000                                                          |
| 1000-5000                                  | 3000                                                          |
|                                            | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 5000-10000                                 | 7500                                                          |
| 20000-25000                                | 22500                                                         |
| 1000-5000                                  | 3000                                                          |
| 15000-20000                                | 17500                                                         |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| Meer dan 25000                             | 27500                                                         |
| Geen studieschuld                          | 0                                                             |
| Geen studieschuld                          | 0                                                             |
| 10000-15000                                | 12500                                                         |
