Welcome to Word Occurence Counter using ionic-angular.

This project is made for demo purpose only.

# Understanding User Requirements/Intent
First part before developing anything is always to understand user intent/requirement and make necessary mapping for it.

```sh
Please build a web app that accepts two different types of input.
1. Wrap the textarea (and/or input) + submit inside an Angular Reactive Form. Show some
usage of reactive features of said form (maybe a letter counter outside the box or any sort
of validation).
2. Create a second input which expects a URL, loads the content (comes as JSON). You
should use the "description" property of the response, (see
https://random-data-api.com/api/restaurant/random_restaurant as a sample of data) and
then counts the words within the text. Use Angular's Http service, do not transform the
observable into a promise.
3. Once you have top 10 most used words in the body of text, display them in a tabular
fashion (divs or table) along with the count of word occurrences. The loading, logc should
not be conducted in the component, but by creating a Injectable to handle the business
logic. Then use dependency injection in the components accordingly.
4. Implement the above injectable in a way that it can hold the results in an array within the
Injectable (not just return the results).
5. Write a unit test for the function that counts the words from a body of text e.g.
countWords(text: string) => [{word: string, occurences: number}]
```
Based on given statement above then I would assume user intent is to : 
* Make a web app with a text area where user can input the text manually (point number 1) or input can be loaded from API call (point number 2)
* when submitted, then application should parse and process given text input and display used words and occurence (point number 3)
* logic should be done within Injectable (point 4), so lets give user option to chose on how much number should be displayed
* Write unit test to ensure the code is passing basic unit testing

Based on given requirements above, expect the app to look something like this 
[![mockup.png](https://i.postimg.cc/j56tgKzy/mockup.png)](https://postimg.cc/VrNxvxZN)

