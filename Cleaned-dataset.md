The survey had a column containing the study debt of each student.
Each cell was filled with 2 numbers concatenated with a '-'.
The purpose of my code is to calculate the average of this two numbers.

Still trying to clean up the data.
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