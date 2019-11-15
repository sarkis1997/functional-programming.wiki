## Data
This data contains the study debt of students.
The variable is the amount of study debt, which is displayed in ranges or text.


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
function CleanData() {
    const array = string.split(/\n/)
    const items = array.map(item => {
        return item.split('-')
    })

    return items.map(item => {
        if (item.length == 1) {
            return item[0]
        }

        // If it's not one item => 'Geen studieschuld or something',
        // it's a range of numbers (a.k.a. [[1500][2000]])
        let range = item.map(value => {
            // Because quirks
            if (value.includes(', ')) {
                return Number(value.split(', ')[0]) // Throw away second value after ,
            }

            return Number(value) // array of numbers
        })


        return range.reduce((average, currentNumber) => {
            return (average + currentNumber) / range.length
        }).toString().replace('.', ',') //Make string of number + replaces the decimal
    }).join("\r\n") //makes string (with new line) of the items array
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
```
if (item.length == 1) {
            return item[0]
        }
```
* else statement
* 2.1 create variable
    * If: a item contains 1 name(key) --> return the first value of this object (which in this case is a string that didn't contain 2 numbers).
    * else: create a variable that contains: (this is because some faulty survey answer that contains 4 numbers.)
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
* 2.2 last step
    * return function to items.map function and reduces all values to a single value with some logic.
    * Logic for reduce() --> accumulator + currentNumber --> counts up all the numbers and divide by the length of the items.
    * Turn the number into a string
    * Replace all '.' with ','
    * Join() turns the array into a string, the parameter I passed adds a new line for each array element when concatenating to string. (So I can copy paste the string back into the Excel sheet)
```
        return range.reduce((average, currentNumber) => {
            return (average + currentNumber) / range.length
        }).toString().replace('.', ',') //Make string of number + replaces the decimal
    }).join("\r\n") //makes string (with new line) of the items array
}
```
## Result
| Hoe hoog is je studieschuld op dit moment? | Hoe hoog is je studieschuld op dit moment? |
|--------------------------------------------|--------------------------------------------|
| 1000-5000                                  | 3000                                       |
| Geen studieschuld                          | Geen studieschuld                          |
| 5000-10000                                 | 7500                                       |
| Geen studieschuld                          | Geen studieschuld                          |
| 1000-5000                                  | 3000                                       |
| Geen studieschuld                          | Geen studieschuld                          |
| 20000-25000                                | 22500                                      |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
|                                            |                                            |
| Geen studieschuld                          | Geen studieschuld                          |
| 15000-20000                                | 17500                                      |
| 10000-15000                                | 12500                                      |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| 5000-10000                                 | 7500                                       |
| 15000-20000                                | 17500                                      |
| 15000-20000                                | 17500                                      |
|                                            |                                            |
| Meer dan 25000                             | Meer dan 25000                             |
| 5000-10000                                 | 7500                                       |
| 15000-20000                                | 17500                                      |
| Geen studieschuld                          | Geen studieschuld                          |
| 5000-10000                                 | 7500                                       |
| 5000-10000, 15000-20000                    | 8333,333333                                |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| 10000-15000                                | 12500                                      |
| 5000-10000                                 | 7500                                       |
| 20000-25000                                | 22500                                      |
| 10000-15000                                | 12500                                      |
| 1000-5000                                  | 3000                                       |
| 1000-5000                                  | 3000                                       |
| Geen studieschuld                          | Geen studieschuld                          |
| 1000-5000                                  | 3000                                       |
|                                            |                                            |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| 10000-15000                                | 12500                                      |
| Meer dan 25000                             | Meer dan 25000                             |
| 10000-15000                                | 12500                                      |
| Geen studieschuld                          | Geen studieschuld                          |
| 15000-20000                                | 17500                                      |
| 5000-10000                                 | 7500                                       |
| 1000-5000                                  | 3000                                       |
| Geen studieschuld                          | Geen studieschuld                          |
| Meer dan 25000                             | Meer dan 25000                             |
| 1000-5000                                  | 3000                                       |
| Meer dan 25000                             | Meer dan 25000                             |
| 15000-20000                                | 17500                                      |
| 10000-15000                                | 12500                                      |
| 5000-10000                                 | 7500                                       |
| 5000-10000                                 | 7500                                       |
| 15000-20000                                | 17500                                      |
| 5000-10000                                 | 7500                                       |
| Geen studieschuld                          | Geen studieschuld                          |
| Meer dan 25000                             | Meer dan 25000                             |
| 20000-25000                                | 22500                                      |
| 20000-25000                                | 22500                                      |
| 1000-5000                                  | 3000                                       |
| 10000-15000                                | 12500                                      |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| 1000-5000                                  | 3000                                       |
| 1000-5000                                  | 3000                                       |
|                                            |                                            |
| Geen studieschuld                          | Geen studieschuld                          |
| 5000-10000                                 | 7500                                       |
| 20000-25000                                | 22500                                      |
| 1000-5000                                  | 3000                                       |
| 15000-20000                                | 17500                                      |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| Meer dan 25000                             | Meer dan 25000                             |
| Geen studieschuld                          | Geen studieschuld                          |
| Geen studieschuld                          | Geen studieschuld                          |
| 10000-15000                                | 12500                                      |
