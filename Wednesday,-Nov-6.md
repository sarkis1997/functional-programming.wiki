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
so the problem is the loop, but I still can't figure out why.