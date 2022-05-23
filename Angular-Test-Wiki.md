Welcome to Word Occurence Counter using ionic-angular.

This project is made for demo purpose only.

# Understanding User Requirements/Intent
First part before developing anything is always to understand user intent/requirement and make necessary mapping for it.

```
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

# Struggle and Process
### Determining the definition of word
Since main process here is to parse and process sentence and turn them into word occurence, it is important to define what "word" is first. Common definition for word is
```
a single distinct meaningful element of speech or writing, used with others (or sometimes alone) to form a sentence and typically shown with a space on either side when written or printed.
```
I am struggling at first for several reasons since separator is only space :
* is @instagram (e.g an instagram username) considered a word?
* is trailing or leading non word character (e.g: apostrophe, hyphen, dot, comma, etc) considered part of word?
* is singular character considered a word? (e.g: # or -)
* is Apple same as apple (case-insensitive?)
* and so on..

I decide to go simple with below definition : 
1. word is separated by space
1. trailing comma and/or dot and/or non word is not considered as part of word
1. word is case-insensitive

### Unit test struggle
Honestly, I never used/touch unit testing before (as usually I run the test manually by human-hand to ensure all functionality) so writing a unit test would be a challenge. 
However, digging deep into unit testing it proves to be very helpful to do basic semantic and logic testing to our code.

### Brainstorming component
Since app only need basic text area and text input, we don't need to make custom component. However, text input would then used to make API call and it is always good practice to separate API call as a service. Since user required us to do business logic on an Injectable component, we should separate those logics into separate service/Injectable also. In summary, our app would need : 
* A single page component to display input and result (lets call them HomePage component)
* A service to perform API call (lets call them ApiService)
* A service to perform parsing and counting word (lets call them WordCounterService)

### Requirements
We will use ionic-angular framework to build this app. As per today, ionic is using version 6.1 with Angular >= 11.x support

# How it works
## api call service
```sh
grabText(url): Observable<any> {
    return this.http.get<any>(url);
  }
```
basically we just give URL as parameter and we will return the data as observable

## word count service
this service basically would have 2 main function : 
* countWords - to perform parsing of given text and fill array of object container with word and occurence
* getWordList - giving positive number as a parameter, this function should return sliced number of object from array container
### countWords function
```sh
wordCounterContainer: any[] = []; //this would be better if we declare interface for this, but for simplicity let it be like this for now
```
property above is used to declare an array called wordCounterContainer, this array will hold parsed word and occurence from given text

```sh
countWords(bodyText: string): Promise<any> {
    return new Promise((resolve, reject) => {
      if (bodyText.length === 0 || !bodyText) {
        reject(false);
      }

      let _array = [];
      bodyText.trim().replace(/  +/g, ' ').toLowerCase().split(" ").filter((v, i, a) => a.indexOf(v) === i).forEach((word) => {
        let _cleanword = word.replace(/\W+$/gi, "");
        let _occurence = 0;
        if (_cleanword.match(RegExp('\\w+'))) {
          let _check = bodyText.toLowerCase().match(RegExp(`(^|\\s+|)${_cleanword}(\\s|[.,]+|\$)`, "gi"));
          if (!_check) _occurence = 0;
          else _occurence = _check.length;

          !_array.some(i => i.word == _cleanword) && _array.push({ word: _cleanword, occurence: _occurence });
        }
      });

      _array.sort((a, b) => {
        return b.occurence - a.occurence;
      });
      this.wordCounterContainer = _array;

      resolve(true);
    });
  }
```
this function is wrapped inside a promise so we can perform chaining in HomePage component later. 
basically if parameter given is empty string or null, we should reject this call.

```sh
bodyText.trim().replace(/  +/g, ' ').toLowerCase().split(" ").filter((v, i, a) => a.indexOf(v) === i).forEach((word) => {
        ...
      });
```
breaking this function down : 
* trim() - remove leading and trailing whitespace from string parameter
* replace(/  +g/, ' ') - replace excessive space into single space
* toLowerCase() - transform string into lowercase (to ensure case-insensitive)
* split(" ") - transform string into array, where each array element is a word from giiven string separated by space
* filter((v, i, a) => a.indexOf(v) === i) - to filter the array so we get unique value. This is first filter
* forEach - loop the aray

in each loop we would perform below code 
```sh
        let _cleanword = word.replace(/\W+$/gi, "");
        let _occurence = 0;
        if (_cleanword.match(RegExp('\\w+'))) {
          let _check = bodyText.toLowerCase().match(RegExp(`(^|\\s+|)${_cleanword}(\\s|[.,]+|\$)`, "gi"));
          if (!_check) _occurence = 0;
          else _occurence = _check.length;

          !_array.some(i => i.word == _cleanword) && _array.push({ word: _cleanword, occurence: _occurence });
     
```
breaking it down : 
* _cleanword = word.replace(/\W+$/gi, "") - basically we clean each array of element so they don't contain any non-word (e.g: dennys' should be dennys, bang. should be bang)
* if (_cleanword.match(RegExp('\\w+'))) - if element contain no word (e.g: single $ character only), we would do nothing and leave it
* let _check = bodyText.toLowerCase().match(RegExp(`(^|\\s+|)${_cleanword}(\\s|[.,]+|\$)`, "gi")); - basically we check each word element and check whether word appear in given text or not. 
* if (!_check) _occurence = 0; else _occurence = _check.length; - if checking above ok, then set occurence, else leave it
* !_array.some(i => i.word == _cleanword) && _array.push({ word: _cleanword, occurence: _occurence }); - this line is used to perform 2nd filter so same word won't be pushed to array

```sh
array.sort((a, b) => { return b.occurence - a.occurence;});
this.wordCounterContainer = _array;
``` 
breaking it down again : 
* we sort the array so we would get most occured word on top
* we assign processed and assign our processed array into wordCounterContainer property

### getWordList

```sh
getWordList(_num: number) {
    if (_num <= 0) return [];
    else return this.wordCounterContainer.slice(0,_num);
  }
```
above function is pretty straight forward, we just call the function with expected number of words we would get and return it

## Put it together
On HomePage component, main input described in below code 
```sh
    <form [formGroup]="formHandler" (ngSubmit)="doSubmit(formHandler.value)" class="login-form" action="#"
      method="post">
      <ion-label>
        <p class="text-info" *ngIf="apiCallProgress">wait loading api call....</p>
        <p class="text-info" *ngIf="!apiCallProgress">or enter sentence below</p>
      </ion-label>

      <ion-item>
        <ion-textarea formControlName="textControl" placeholder="Enter text here..." required autofocus  rows="8"
          [readonly]="apiCallProgress"></ion-textarea>

      </ion-item>
      <p class="text-counter">Number of characters : {{ formHandler.value.textControl.length }}</p>
      <p class="text-counter" *ngIf="!formHandler.valid">Text area should not empty</p>

      <div class="submit-container">
        <ion-button type="submit" expand="block" [disabled]="!formHandler.valid || apiCallProgress">Get Word Count
        </ion-button>
      </div>
    </form>
```

and if we dig deep on the submit process 

```sh
doSubmit(f: any) {
    this.wcs.countWords(f.textControl).then(res => {
      if (res) {
        this.showWordCount();
      };
    });
  };

  showWordCount() {
      this.wordList = this.wcs.getWordList(this.wordCount);
      this.numberOfWords = this.wcs.getTotalWordLength();

  }
```
upon submitting form value, we will call word count service to parse and process string into chunked words. Function is wrapped in promise so we can chain this function and make sure service is done processing first before assigning service property to internal component property (calling showWordCount)

# Enhancement and possible enhancement
I decide to play a little bit and at below small feature : 
* display total words count
* allow user to choose how many words occurence to be displayed on the list (for each 10 words until max words)

So, .ts file would look like this now 
```sh
doSubmit(f: any) {
    this.wcs.countWords(f.textControl).then(res => {
      if (res) {
        this.showWordCount(true);
      };
    });
  };

  showWordCount(bool: boolean) {
    this.wordCounterLoading = true;
    setTimeout(() => {
      this.wordList = this.wcs.getWordList(this.wordCount);
      this.numberOfWords = this.wcs.getTotalWordLength();
      let step = ~~(this.numberOfWords/10);
      this.wordGroupCount = Array.from({ length: step }, (_, i) => (i+1)*10);
      if (this.numberOfWords % 10 !== 0) {
        this.wordGroupCount.push(this.numberOfWords);
      }
      if (bool) this.wordCount = this.wordGroupCount[0];
      this.wordCounterLoading = false;
    }, 500);

  }
```

Parameter is used to check whether function called manually by user (hence sending parameter true) or called internally (parameter false). If function is called manually then value for select box would always be first element of wordGroupCount. setTimeout() function only used in order to show loading process :)

```sh
      let step = ~~(this.numberOfWords/10);
      this.wordGroupCount = Array.from({ length: step }, (_, i) => (i+1)*10);
      if (this.numberOfWords % 10 !== 0) {
        this.wordGroupCount.push(this.numberOfWords);
      }
      if (bool) this.wordCount = this.wordGroupCount[0];
```
this portion of code is used to get value to be displayed on selectBox.

# Unit Testing
