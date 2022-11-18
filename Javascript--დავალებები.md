## 1. ფუნქციის შესახებ
### 1.1 ჯამი
დაასრულეთ წარმოდგენილი ფუნქცია `sum`, ისე რომ მან დააბრუნოს `x `და `y`-ის ჯამი.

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
დაასრულეთ წარმოდგენილი ფუნქცია `multiply`, ისე რომ მან დააბრუნოს `x `და `y `რიცხვების ნამრავლი.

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

დაასრულეთ ფუნქცია getTextLenght ისე, რომ დააბრუნოს მასზე გადაცემული text პარამეტრის სიგრძე.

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

დაასრულეთ ფუნქცია `textInUpperCase `ისე, რომ მასზე გადაცემული `text `სტრიქონი  გამთავრულებული დააბრუნოს.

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

დაასრულეთ ფუნქცია `textInLowerCase `ისე, რომ მასზე გადაცემული `text `სტრიქონის ასოები დაპატარავებული დააბრუნოს.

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

დაასრულეთ ფუნქცია `getFirstChar `ისე, რომ დააბრუნოს მასზე გადაცემული `text`-ის პირველი ასონიშანი.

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

დაასრულეთ ფუნქცია `getLastChar `ისე, რომ დააბრუნოს მასზე გადაცემული `text`-ის ბოლო ასონიშანი.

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

დაასრულეთ ფუნქცია `skipFirstChar `ისე, რომ დააბრუნოს მასზე გადაცემული `text`-ის ყველა ასონიშანი პირველის გარდა.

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

დაასრულეთ ფუნქცია `getFiveChars `ისე, რომ დააბრუნოს მასზე გადაცემული `text`-ის ექვსი ასონიშნი დაწყებული მე-2 ასონიშანიდან.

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

დაასრულეთ ფუნქცია `concatStrings`ისე, რომ დააბრუნოს მასზე გადაცემული `firstString` და `lastString` სტრიქონების გაერთიანებით მიღებული სტრიქონი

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

დაასრულეთ ფუნქცია `sayHi `ისე, რომ ჩააინტერპოლიროს მასზე გადაცემული `name `ცვლადი სტრიქონში "გამარჯობა name"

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

დაასრულეთ ფუნქცია `getFullName `ისე, რომ ინტერპოლაციის გამოყენებით დააბრუნოს ადამიანის სახელი და გვარი 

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

დაასრულეთ ფუნქცია `getMultilineText `ისე, რომ დააბრუნოს მრავალხაზიანი სტრიქონი. თქვენ ახალა ხაზზე უნდა დაამატოთ ახალი ხაზი  "ძალიან მაგარია!"

```js
function getMultilineText() {
    return `Template strings 
    are so powerful!`;
}

//ფუნქციის გამოყენება
console.log(getMultilineText());
```
სიტყვის პირველი ასოს გამთავრულება

დაასრულეთ ფუნქცია capitalizeWord ისე, რომ მასზე გადაცემული word არგუმენტის პირველი ასო გაამთავრულებული, ხოლო დანარჩენი ასოები დაპატარავებულები დააბრუნოს. 
ეს მეთოდი JavaScript-ში არ არსებობს, ასე რომ თქვენ მოგიწევთ მისი შექმნა. მოგიყვანთ სიტყვის პირველი ასოს გამთავრულების მაგალითს: "gEorGe" უნდა შეიცვალოს "George"-თი 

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
