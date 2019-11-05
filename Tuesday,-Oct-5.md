I had set my project up with Node and Express. After a while I was thinking, why should I even need it? I am building a small application and as the assessment is to work with html blocks, it's easier to use html with vanilla js. I don't need any server side rendering, because I can do it with client side rendering, so the Express server is also unnecessary. The reason I used node, was because I had used it in the first Svelte project. In conclusion, I've set up a new structure and removed node and npm from my app.

So the next step in developing my app, was to decide which data I need to fetch. So I wrote the following query:

```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT	 ?herkomst ?herkomstLabel ?herkomstLabelSub ?herkomstLabelSubSub ?herkomstLabelSubSubSub ?herkomstLabelSubSubSubSub WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?herkomst .
  ?herkomst skos:prefLabel ?herkomstLabel .
  ?herkomst skos:narrower ?herkomstSub .
  ?herkomstSub skos:prefLabel ?herkomstLabelSub .
  ?herkomstSub skos:narrower ?herkomstSubSub .
  ?herkomstSubSub skos:prefLabel ?herkomstLabelSubSub .
  ?herkomstSubSub skos:narrower ?herkomstSubSubSub .
  ?herkomstSubSubSub skos:prefLabel ?herkomstLabelSubSubSub .
  ?herkomstSubSubSub skos:narrower ?herkomstSubSubSubSub .
  ?herkomstSubSubSubSub skos:prefLabel ?herkomstLabelSubSubSubSub
}
```

I am fetching the main category 'Geografische herkomst'. From there I am narrowing the category down to subcategories. The next step is to collect all the objects of it and count.

### ----

I've also practiced to clean data from a dataset. I used the column study debt of the CMD survey dataset. My goal was to achieve a clean dataset with average study debts. So to do it I had to write a code that does things step for step.
1. String to array
2. For each item of the array -> if: contains '-' --> remove and split to array.
3. Now for each item I would have a array with 2 values --> add up the numbers and divide by 2
4. There is also empty fields --> do nothing
5. Fields that contain a string ('Geen studieschuld') & ('Meer dan ..) --> clean up
6. if ('Geen studieschuld') --> 0
7. if ('Meer dan ....) --> remove 'meer dan'

```
function CleanAndCalcAverage() {
    string
        .split(/\n/)
        .forEach(() => {
            
        })
}
```

### ----

Further I've pitched my concept to Cindy. She was excited about it and hadn't any comment on it.