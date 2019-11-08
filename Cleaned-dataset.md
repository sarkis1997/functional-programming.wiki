### About
The CMD survey dataset had a column containing the study debt of each student.
Each cell was filled with 2 numbers concatenated with a '-'.
The purpose of my code is to calculate the average of this two numbers.

### First step of thinking:

String to array\
For each item of the array -> if: contains '-' --> remove and split to array.\
Now for each item I would have a array with 2 values --> add up the numbers and divide by 2\
There is also empty fields --> do nothing\
Fields that contain a string ('Geen studieschuld') & ('Meer dan ..) --> clean up\
if ('Geen studieschuld') --> 0\
if ('Meer dan ....) --> remove 'meer dan'\
function CleanAndCalcAverage() {\
    string\
        .split(/\n/)\
        .forEach(() => {\
            \
        })\
}


I've tried functions like:

```
function CleanData() {
    let array = string.split(/\n/)

    let newArray = function() {
            for (i = 0; i < array.length; i++) {
                array[i].split('-')
        }
        return newArray
    }
```
and

```
    for (let i of array) {
        return i.split('-')
    }
```
and
```
   array.forEach(item => {
       return item.split('-')
    })
```

this worked for one item
```
return array[1].split('-')
```
so the problem is the loop.\
**...A few hours later**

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
<hr>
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

