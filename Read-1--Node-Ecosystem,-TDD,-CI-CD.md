Describe (in plain English) what Array.map() does

Array.map takes an array of data, looks at one piece of that data at a time, does whatever you tell it to do to that piece of data, and then outputs a new array of data.

Describe (in plain English) what Array.reduce() does

Array.reduce takes an array of data, looks at one piece of that data at a time, compares it to another piece of data to do whatever you told it do in this comparison and then outputs a single value.

Provide code snippets showing how to use superagent() to fetch data from a URL and log the result

superagent.get(url)
    .then(data => {
      console.log('google books data:', data.body.items);
      const newBookArr = data.body.items.map(book => {
        return new Book(book.volumeInfo);

With normal Promise .then() syntax
Again with async / await syntax
Explain promises as though you were mentoring a Code 301 level student

Javascript is asynchronous in nature, we still need to be able to run the script as if it were syncronous. Promises allow us to do this by provided a value where a completed output will exist in the future.
 
Are all callback functions considered to be Asynchronous? Why or Why Not?

No. I'm honestly not entirely sure why, still trying to understand why.