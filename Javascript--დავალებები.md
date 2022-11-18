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

დაასრულეთ ფუნქცია getLastChar ისე, რომ დააბრუნოს მასზე გადაცემული text-ის ბოლო ასონიშანი.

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

დაასრულეთ ფუნქცია getFiveChars ისე, რომ დააბრუნოს მასზე გადაცემული text-ის ექვსი ასონიშნი დაწყებული მე-2 ასონიშანიდან.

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


