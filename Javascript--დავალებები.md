## 1. ფუნქციის შესახებ
### 1.1 ჯამი
დაასრულეთ წარმოდგენილი ფუნქცია **sum**, ისე რომ მან დააბრუნოს **x** და **y**-ის ჯამი.

```js
/**
 * @param {number} a
 * @param {number} b
 */
function sum(a, b){
    return;
}

//ფუნქციის მარტივი გამოყენება
console.log(sum(1, 3));
console.log(sum(2, 5));
```

### 1.2 ნამრავლი
დაასრულეთ წარმოდგენილი ფუნქცია **multiply**, ისე რომ მან დააბრუნოს **x** და **y** რიცხვების ნამრავლი.

```js
/**
 * @param {number} a
 * @param {number} b
 */
function multiply(a, b){
    return a * b;
}
```

## 2. სტრიქონები I - String
### 2.1 სტრიქონის სიგრძე

დაასრულეთ ფუნქცია **getTextLenght** ისე, რომ დააბრუნოს მასზე გადაცემული **text** პარამეტრის სიგრძე.

```js
/**
 * @param {string} text
 */
function getTextLength(text){
    return text.length;
}

// ფუნქციის მარტივი გამოყენება
console.log(getTextLength("მაგიდა"));
console.log(getTextLength ("Levani"));
console.log(getTextLength ("არგენტინა"));
```

### 2.2 სტრიქონის გამთავრულება

დაასრულეთ ფუნქცია **textInUpperCase** ისე, რომ მასზე გადაცემული **text** სტრიქონი  გამთავრულებული დააბრუნოს.

```js
/**
 * @param {string} text
 */
function textInUpperCase(text){
    return text.toUpperCase() ;
}

// ფუნქციის მარტივი გამოყენება
console.log(textInUpperCase("ANA"));
console.log(textInUpperCase("George"));
```

### 2.3 სტრიქონის ასოების დაპატარავება

დაასრულეთ ფუნქცია **textInLowerCase** ისე, რომ მასზე გადაცემული **text** სტრიქონის ასოები დაპატარავებული დააბრუნოს.

```js
/**
 * @param {string} text
 */
function textInLowerCase(text){
    return name.toLowerCase() ;
}

// ფუნქციის მარტივი გამოყენება
console.log(textInLowerCase("Anastasia"));
console.log(textInLowerCase("ARGENTINA"));
```

### 2.4 პირველი ასონიშნის აღება

დაასრულეთ ფუნქცია **getFirstChar** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის პირველი ასონიშანი.

```js
/**
 * @param {string} text
 */
function getFirstChar(text){
    return ;
}
```js
// ფუნქციის მარტივი გამოყენება
console.log(getFirstChar("გიორგი"));
console.log(getFirstChar("ამსტერდამი"));
```

### 2.5 ბოლო ასონიშნის აღება

დაასრულეთ ფუნქცია **getLastChar** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის ბოლო ასონიშანი.

```js
/**
 * @param {string} text
 */
function getLastChar(text){
    return ;
}

// ფუნქციის მარტივი გამოყენება
console.log(getLastChar("მზე"));
console.log(getLastChar("პარიზი"));
```

### 2.6 გამოტოვეთ პირველი ასონიშანი

დაასრულეთ ფუნქცია **skipFirstChar** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის ყველა ასონიშანი პირველის გარდა.

```js
/**
 * @param {string} text
 */
function skipFirstChar(text){
    return text.subscript(1);
}

// ფუნქციის მარტივი გამოყენება
console.log(text.skipFirstChar("ხპარიზი"));
```

### 2.7 ქვესტრიქონი

დაასრულეთ ფუნქცია **getFiveChars** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის ექვსი ასონიშნი დაწყებული მე-2 ასონიშანიდან.

```js
/**
 * @param {string} text
 */
function getFiveChars(text){
    return text.subscript(1,7);
}

// ფუნქციის მარტივი გამოყენება
console.log(text.getFiveChars("ტანმოვარჯიშე"));
```

### 2.8 სტრიქონების კონკეტენაცია (გაერთიანება)

დაასრულეთ ფუნქცია **concatStrings** ისე, რომ დააბრუნოს მასზე გადაცემული **firstString** და **lastString** სტრიქონების გაერთიანებით მიღებული სტრიქონი

```js
/**
 * @param {string} firstString
 * @param {string} lastString
 */
function concatStrings(firstString, lastString){
    return firstString + lastString;
}

// ფუნქციის მარტივი გამოყენება
console.log(text.concatStrings("დედას ", "გეფიცები" ));
```


### 2.9 სტრიქონის ინტერპოლაცია

დაასრულეთ ფუნქცია **sayHi** ისე, რომ ჩააინტერპოლიროს მასზე გადაცემული **name** ცვლადი სტრიქონში "გამარჯობა name"

```js
/**
 * @param {string} name
 */
function sayHi(name){
    return `გამარჯობა ${name}`;
}

// ფუნქციის მარტივი გამოყენება
console.log(sayHi("ბონდო"));
```

### 2.10 სტრიქონის ინტერპოლაცია ვრცლად

დაასრულეთ ფუნქცია **getFullName** ისე, რომ ინტერპოლაციის გამოყენებით დააბრუნოს ადამიანის სახელი და გვარი 

```js
/**
 * @param {string} firstName
 * @param {string} lastName
 */
function getFullName(firstName, lastName){
    return `${ firstName } ${ lastName }`;
}

// ფუნქციის გამოყენება
console.log(getFullName("ბონდო", "დევდარიანი"));
```

### 2.11 მრავალხაზიანი სტრიქონი 

დაასრულეთ ფუნქცია **getMultilineText** ისე, რომ დააბრუნოს მრავალხაზიანი სტრიქონი. თქვენ ახალ ხაზზე უნდა დაამატოთ ახალი სტრიქონი **ძალიან მაგარია!**

```js
function getMultilineText() {
    return `ეს ფილმი
           ძალიან მაგარია!`;
}

//ფუნქციის გამოყენება
console.log(getMultilineText());
```

### 2.12 სიტყვის პირველი ასოს გამთავრულება

დაასრულეთ ფუნქცია **capitalizeWord** ისე, რომ მასზე გადაცემული word არგუმენტის პირველი ასო გაამთავრულოს, ხოლო დანარჩენი ასოები დაპატარავებულები დააბრუნოს. 
ეს მეთოდი JavaScript-ში არ არსებობს, ასე რომ თქვენ მოგიწევთ მისი შექმნა. მოგიყვანთ სიტყვის პირველი ასოს გამთავრულების მაგალითს: **gEorGe** უნდა შეიცვალოს **George**-თი 

```js
/**
 * @param {string} word
 */
function capitalizeWord(word){
    return word[0].toUpperCase() + word.substring(1).toLowerCase();
}

//ფუნქციის გამოყენება
console.log(capitalizeWord ("ann")); //Ann
console.log(capitalizeWord ("tbilisi")); //Tbilisi
console.log(capitalizeWord ("suBmarinE")); //Submarine
```

### 2.13 ცარიელი სიმბოლოების წაშლა სტრიქონიდან

დაასრულეთ ფუნქცია **removeExtraSpaces**, რომელიც მასზე გადაცემული **txt** სტრიქონიდან წაშლის თავში და ბოლოში ცარიელ სიმბოლოებს (არსებობის შემთხვევაში)

```js
/**
 * @param {string} txt
 */
function removeExtraSpaces(txt){
    return txt.trim();
}

//ფუნქციის გამოყენება
console.log(removeExtraSpaces(" რა ხდება "));
```

### 2.14 სტრიქონი იწყება ქვესტრიქონისაგან

დაასრულეთ ფუნქცია **tbilisiIsFirstWord**, რომელიც დააბრუნებს true-ს, თუ მასზე გადაცემული პარამეტრი **text** იწყება სიტყვა "თბილისი"-თ, წინააღმდეგ შემთხვევაში დააბრუნებს false-ს. 

```js
/**
 * @param {string} text
 */
function tbilisiIsFirstWord(text){
        return text.startsWith("Amsterdam");
}

//ფუნქციის გამოყენება
console.log.tbilisiIsFirstWord("თბილისი საქართველოს დედაქალაქია"));
```

***

## 3. რიცხვები
### 3.1 რიცხვის გადაქცევა სტრიქონად 

დაასრულეთ ფუნქცია **convertNumToString** რომელიც მასზე გადაცემულ რიცხვს გადააქცევს და დააბრუნებს სტრიქონად.
```js
/**
 * @param {number} num
 */
function convertNumToString(num){
    return Number.parseInt(num, 10);
}

//ფუნქციის გამოყენება
console.log(convertNumToString(35));
console.log(convertNumToString(77));
console.log(convertNumToString(96));
```


### 3.2 სტრიქონი გადაქცევა რიცხვად

დაასრულეთ ფუნქცია **convertStringToNum**, რომელიც მასზე გადაცემულ სტრიქონს გადააქცევს და დააბრუნებს რიცხვად.
```js
/**
 * @param {string} string
 */
function convertStringToNum(string){
    return Number.parseInt(string, 10); //42
}

//ფუნქციის გამოყენება
console.log(convertStringToNumber("37"));
console.log(convertStringToNumber("102"));
console.log(convertStringToNumber("57"));
```

### 3.3 რიცხვების გაყოფა

დაასრულეთ ფუნქცია **divideNumbers**, რომელიც მასზე გადაცემულ ორ რიცხვს x და y-ს ერთმანეთზე გაყოფს.
```js
**
 * @param {number} x
 * @param {number} y
 */
function divideNumbers(x, y){
    return x/y;
}

//ფუნქციის გამოყენება
console.log(divideNumbers(4, 2));
console.log(divideNumbers(15, 5));
```

### 3.4 განაყოფის ნაშთი

დაასრულეთ ფუნქცია **divisionRemainder**, რომელიც დააბრუნებს მასზე გადაცემულ ორი რიცხვის **x** და **y**-ს ერთმანეთზე გაყოფით მიღებულ ნაშთს.
```js
**
 * @param {number} x
 * @param {number} y
 */
function divisionRemainder(x, y){
    return a % b;
}

//ფუნქციის გამოყენება
console.log(divisionRemainder(12, 2));
console.log(divisionRemainder(11, 6));
```

### 3.5 ლუწი რიცხვის დადგენა

დაასრულეთ ფუნქცია ## 1. ფუნქციის შესახებ
### 1.1 ჯამი
დაასრულეთ წარმოდგენილი ფუნქცია **sum**, ისე რომ მან დააბრუნოს **x** და **y**-ის ჯამი.

```js
/**
 * @param {number} a
 * @param {number} b
 */
function sum(a, b){
    return;
}

//ფუნქციის მარტივი გამოყენება
console.log(sum(1, 3));
console.log(sum(2, 5));
```

### 1.2 ნამრავლი
დაასრულეთ წარმოდგენილი ფუნქცია **multiply**, ისე რომ მან დააბრუნოს **x **და **y **რიცხვების ნამრავლი.

```js
/**
 * @param {number} a
 * @param {number} b
 */
function multiply(a, b){
    return a * b;
}
```

## 2. სტრიქონები I - String
### 2.1 სტრიქონის სიგრძე

დაასრულეთ ფუნქცია **getTextLenght** ისე, რომ დააბრუნოს მასზე გადაცემული **text** პარამეტრის სიგრძე.

```js
/**
 * @param {string} text
 */
function getTextLength(text){
    return text.length;
}

// ფუნქციის მარტივი გამოყენება
console.log(getTextLength("მაგიდა"));
console.log(getTextLength ("Levani"));
console.log(getTextLength ("არგენტინა"));
```

### 2.2 სტრიქონის გამთავრულება

დაასრულეთ ფუნქცია **textInUpperCase** ისე, რომ მასზე გადაცემული **text** სტრიქონი  გამთავრულებული დააბრუნოს.

```js
/**
 * @param {string} text
 */
function textInUpperCase(text){
    return text.toUpperCase() ;
}

// ფუნქციის მარტივი გამოყენება
console.log(textInUpperCase("ANA"));
console.log(textInUpperCase("George"));
```

### 2.3 სტრიქონის ასოების დაპატარავება

დაასრულეთ ფუნქცია **textInLowerCase** ისე, რომ მასზე გადაცემული **text** სტრიქონის ასოები დაპატარავებული დააბრუნოს.

```js
/**
 * @param {string} text
 */
function textInLowerCase(text){
    return name.toLowerCase() ;
}

// ფუნქციის მარტივი გამოყენება
console.log(textInLowerCase("Anastasia"));
console.log(textInLowerCase("ARGENTINA"));
```

### 2.4 პირველი ასონიშნის აღება

დაასრულეთ ფუნქცია **getFirstChar** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის პირველი ასონიშანი.

```js
/**
 * @param {string} text
 */
function getFirstChar(text){
    return ;
}
```js
// ფუნქციის მარტივი გამოყენება
console.log(getFirstChar("გიორგი"));
console.log(getFirstChar("ამსტერდამი"));
```

### 2.5 ბოლო ასონიშნის აღება

დაასრულეთ ფუნქცია **getLastChar** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის ბოლო ასონიშანი.

```js
/**
 * @param {string} text
 */
function getLastChar(text){
    return ;
}

// ფუნქციის მარტივი გამოყენება
console.log(getLastChar("მზე"));
console.log(getLastChar("პარიზი"));
```

### 2.6 გამოტოვეთ პირველი ასონიშანი

დაასრულეთ ფუნქცია **skipFirstChar** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის ყველა ასონიშანი პირველის გარდა.

```js
/**
 * @param {string} text
 */
function skipFirstChar(text){
    return text.subscript(1);
}

// ფუნქციის მარტივი გამოყენება
console.log(text.skipFirstChar("ხპარიზი"));
```

### 2.7 ქვესტრიქონი

დაასრულეთ ფუნქცია **getFiveChars** ისე, რომ დააბრუნოს მასზე გადაცემული **text**-ის ექვსი ასონიშნი დაწყებული მე-2 ასონიშანიდან.

```js
/**
 * @param {string} text
 */
function getFiveChars(text){
    return text.subscript(1,7);
}

// ფუნქციის მარტივი გამოყენება
console.log(text.getFiveChars("ტანმოვარჯიშე"));
```

### 2.8 სტრიქონების კონკეტენაცია (გაერთიანება)

დაასრულეთ ფუნქცია **concatStrings** ისე, რომ დააბრუნოს მასზე გადაცემული **firstString** და **lastString** სტრიქონების გაერთიანებით მიღებული სტრიქონი

```js
/**
 * @param {string} firstString
 * @param {string} lastString
 */
function concatStrings(firstString, lastString){
    return firstString + lastString;
}

// ფუნქციის მარტივი გამოყენება
console.log(text.concatStrings("დედას ", "გეფიცები" ));
```


### 2.9 სტრიქონის ინტერპოლაცია

დაასრულეთ ფუნქცია **sayHi** ისე, რომ ჩააინტერპოლიროს მასზე გადაცემული **name** ცვლადი სტრიქონში "გამარჯობა name"

```js
/**
 * @param {string} name
 */
function sayHi(name){
    return `გამარჯობა ${name}`;
}

// ფუნქციის მარტივი გამოყენება
console.log(sayHi("ბონდო"));
```

### 2.10 სტრიქონის ინტერპოლაცია ვრცლად

დაასრულეთ ფუნქცია **getFullName** ისე, რომ ინტერპოლაციის გამოყენებით დააბრუნოს ადამიანის სახელი და გვარი 

```js
/**
 * @param {string} firstName
 * @param {string} lastName
 */
function getFullName(firstName, lastName){
    return `${ firstName } ${ lastName }`;
}

// ფუნქციის გამოყენება
console.log(getFullName("ბონდო", "დევდარიანი"));
```

### 2.11 მრავალხაზიანი სტრიქონი 

დაასრულეთ ფუნქცია **getMultilineText** ისე, რომ დააბრუნოს მრავალხაზიანი სტრიქონი. თქვენ ახალ ხაზზე უნდა დაამატოთ ახალი სტრიქონი **"ძალიან მაგარია!"**

```js
function getMultilineText() {
    return `ეს ფილმი
           ძალიან მაგარია!`;
}

//ფუნქციის გამოყენება
console.log(getMultilineText());
```

### 2.12 სიტყვის პირველი ასოს გამთავრულება

დაასრულეთ ფუნქცია **capitalizeWord** ისე, რომ მასზე გადაცემული word არგუმენტის პირველი ასო გაამთავრულოს, ხოლო დანარჩენი ასოები დაპატარავებულები დააბრუნოს. 
ეს მეთოდი JavaScript-ში არ არსებობს, ასე რომ თქვენ მოგიწევთ მისი შექმნა. მოგიყვანთ სიტყვის პირველი ასოს გამთავრულების მაგალითს: **gEorGe** უნდა შეიცვალოს **George**-თი 

```js
/**
 * @param {string} word
 */
function capitalizeWord(word){
    return word[0].toUpperCase() + word.substring(1).toLowerCase();
}

//ფუნქციის გამოყენება
console.log(capitalizeWord ("ann")); //Ann
console.log(capitalizeWord ("tbilisi")); //Tbilisi
console.log(capitalizeWord ("suBmarinE")); //Submarine
```

### 2.13 ცარიელი სიმბოლოების წაშლა სტრიქონიდან

დაასრულეთ ფუნქცია **removeExtraSpaces**, რომელიც მასზე გადაცემული **txt** სტრიქონიდან წაშლის თავში და ბოლოში ცარიელ სიმბოლოებს (არსებობის შემთხვევაში)

```js
/**
 * @param {string} txt
 */
function removeExtraSpaces(txt){
    return txt.trim();
}

//ფუნქციის გამოყენება
console.log(removeExtraSpaces(" რა ხდება "));
```

### 2.14 სტრიქონი იწყება ქვესტრიქონისაგან

დაასრულეთ ფუნქცია **tbilisiIsFirstWord**, რომელიც დააბრუნებს true-ს, თუ მასზე გადაცემული პარამეტრი **text** იწყება სიტყვა "თბილისი"-თ, წინააღმდეგ შემთხვევაში დააბრუნებს false-ს. 

```js
/**
 * @param {string} text
 */
function tbilisiIsFirstWord(text){
        return text.startsWith("Amsterdam");
}

//ფუნქციის გამოყენება
console.log.tbilisiIsFirstWord("თბილისი საქართველოს დედაქალაქია"));
```

***

## 3. რიცხვები
### 3.1 რიცხვის გადაქცევა სტრიქონად 

დაასრულეთ ფუნქცია **convertNumToString** რომელიც მასზე გადაცემულ რიცხვს გადააქცევს და დააბრუნებს სტრიქონად.
```js
/**
 * @param {number} num
 */
function convertNumToString(num){
    return Number.parseInt(num, 10);
}

//ფუნქციის გამოყენება
console.log(convertNumToString(35));
console.log(convertNumToString(77));
console.log(convertNumToString(96));
```


### 3.2 სტრიქონი გადაქცევა რიცხვად

დაასრულეთ ფუნქცია **convertStringToNum**, რომელიც მასზე გადაცემულ სტრიქონს გადააქცევს და დააბრუნებს რიცხვად.
```js
/**
 * @param {string} string
 */
function convertStringToNum(string){
    return Number.parseInt(string, 10); //42
}

//ფუნქციის გამოყენება
console.log(convertStringToNumber("37"));
console.log(convertStringToNumber("102"));
console.log(convertStringToNumber("57"));
```

### 3.3 რიცხვების გაყოფა

დაასრულეთ ფუნქცია **divideNumbers**, რომელიც მასზე გადაცემულ ორ რიცხვს **x** და **y**-ს ერთმანეთზე გაყოფს.
```js
**
 * @param {number} x
 * @param {number} y
 */
function divideNumbers(x, y){
    return x/y;
}

//ფუნქციის გამოყენება
console.log(divideNumbers(4, 2));
console.log(divideNumbers(15, 5));
```

### 3.4 განაყოფის ნაშთი

დაასრულეთ ფუნქცია **divisionRemainder**, რომელიც დააბრუნებს მასზე გადაცემულ ორი რიცხვის **x** და **y**-ს ერთმანეთზე გაყოფით მიღებულ ნაშთს.
```js
**
 * @param {number} x
 * @param {number} y
 */
function divisionRemainder(x, y){
    return a % b;
}

//ფუნქციის გამოყენება
console.log(divisionRemainder(12, 2));
console.log(divisionRemainder(11, 6));
```

### 3.5 ლუწი რიცხვის დადგენა

დაასრულეთ ფუნქცია **isEven**, რომელიც დააბრუნებს true-ს, თუ მასზე გადაცემული **a** რიცხვი ლუწია. შეეცადეთ არ გამოიყენოთ **if** ოპერატორი. უბრალოდ დაწერეთ პირობა, რომლის დროსაც a იქნება ლუწი. მოგვიანებით ავხსნით ეს მეთოდი როგორ მუშაობს.
```js
/**
 * @param {number} a
 */
function isEven(a){
    return a % 2 === 0;
}

//ფუნქციის გამოყენება
console.log(isEven(6));
console.log(isEven(3));
console.log(isEven(18));
```

### 3.6 კენტი რიცხვის დადგენა

დაასრულეთ ფუნქცია **isOdd**, რომელიც დააბრუნებს **true**-ს, თუ მასზე გადაცემული **a** რიცხვი ლუწია. შეეცადეთ არ გამოიყენოთ **if** ოპერატორი. უბრალოდ დაწერეთ პირობა, რომლის დროსაც a იქნება კენტი. მოგვიანებით ავხსნით ეს მეთოდი როგორ მუშაობს.
```js
/**
 * @param {number} a
 */
function isOdd(a){
    return a % 2 === 1;
}

//ფუნქციის გამოყენება
console.log(isOdd(9));
console.log(isOdd(13));
console.log(isOdd(8));
```





დაასრულეთ ფუნქცია **isEven**, რომელიც დააბრუნებს true-ს, თუ მასზე გადაცემული **a** რიცხვი ლუწია. შეეცადეთ არ გამოიყენოთ **if** ოპერატორი. უბრალოდ დაწერეთ პირობა, რომლის დროსაც a იქნება ლუწი. მოგვიანებით ავხსნით ეს მეთოდი როგორ მუშაობს.
```js
/**
 * @param {number} a
 */
function isEven(a){
    return a % 2 === 0;
}

//ფუნქციის გამოყენება
console.log(isEven(6));
console.log(isEven(3));
console.log(isEven(18));
```

### 3.6 კენტი რიცხვის დადგენა

დაასრულეთ ფუნქცია **isOdd**, რომელიც დააბრუნებს **true**-ს, თუ მასზე გადაცემული **a** რიცხვი ლუწია. შეეცადეთ არ გამოიყენოთ **if** ოპერატორი. უბრალოდ დაწერეთ პირობა, რომლის დროსაც a იქნება კენტი. მოგვიანებით ავხსნით ეს მეთოდი როგორ მუშაობს.
```js
/**
 * @param {number} a
 */
function isOdd(a){
    return a % 2 === 1;
}

//ფუნქციის გამოყენება
console.log(isOdd(9));
console.log(isOdd(13));
console.log(isOdd(8));
```





