## 1. ფუნქციის შესახებ
### 1.1 ჯამი
```js
function sum(x, y){
    return x + y;
}
```

### 1.2 ნამრავლი
```js
function multiply(x, y){
    return x * y;
}
```

## 2. სტრიქონები (String) I
### 2.1 სტრიქონის სიგრძე
```js

function getTextLength(text){
    return text.length;
}
```

### 2.2 სტრიქონის გამთავრულება
```js
function textInUpperCase(text){
    return text.toUpperCase();
}
```

### 2.3 სტრიქონის ასოების დაპატარავება

```js
function textInLowerCase(text){
    return name.toLowerCase() 
}
```

### 2.4 პირველი ასონიშნის აღება

```js
function getFirstChar(text){
    return text[0];
}
```

### 2.5 ბოლო ასონიშნის აღება

```js
function getLastChar(text){
    return text[name.length-1];
}
```

### 2.6 გამოტოვეთ პირველი ასონიშანი
```js
function skipFirstChar(text){
    return text.subscript(1);
}
```

### 2.7 ქვესტრიქონი

```js
function getFiveChars(text){
    return text.subscript(1,7);
}
```

### 2.8 სტრიქონების კონკეტენაცია (გაერთიანება)
```js
function concatStrings(firstString, lastString){
    return firstString + lastString;
}
```


### 2.9 სტრიქონის ინტერპოლაცია
```js
function sayHi(name){
    rreturn `გამარჯობა ${name}`;
}
```

### 2.10 სტრიქონის ინტერპოლაცია ვრცლად
```js
function getFullName(firstName, lastName){
    return `${ firstName } ${ lastName }`;
}
```

### 2.11 მრავალხაზიანი სტრიქონი 
```js
function getMultilineText() {
    return `ეს ფილმი
ძალიან მაგარია`;
}
```

### 2.12 სიტყვის პირველი ასოს გამთავრულება

```js
function capitalizeWord(word){
    return txt[0].toUpperCase() + txt.substring(1).toLowerCase();
}
```

### 2.13 ცარიელი სიმბოლოების წაშლა სტრიქონიდან
```js
function removeExtraSpaces(txt){
    return txt.trim();
}
```

### 2.14 სტრიქონი იწყება ქვესტრიქონისაგან

```js
function tbilisiIsFirstWord(text){
        return text.startsWith("თბილისი");
}
```

***

## 3. რიცხვები
### 3.1 რიცხვის გადაქცევა სტრიქონად 
```js
function convertNumToString(num){
    return Number.parseInt(num, 10);
}
```


### 3.2 სტრიქონი გადაქცევა რიცხვად
```js
function convertStringToNum(string){
    return Number.parseInt(string, 10);
}
```

### 3.3 რიცხვების გაყოფა

```js
function divideNumbers(x, y){
    return x / y;
}
```

### 3.4 განაყოფის ნაშთი
```js
function divisionRemainder(x, y){
    return a % b;
}
```

### 3.5 ლუწი რიცხვის დადგენა

```js
function isEven(a){
    return a % 2 === 0;
}
```

### 3.6 კენტი რიცხვის დადგენა
```js
function isOdd(a){
    return a % 2 === 1;
}
```


## 4. ცვლადები

### 4.1 ცვლადის გამოცხადება
```js
function defineVariable(){
     let counter = 0;
     counter++;
     return counter;
}
```

### 4.2 ცვლადი, რომლზეც მეორეჯერ მნიშვნელობის მინიჭება არ ხორციელდება

```js
function defineVariable(){
    const hightLimit = 270;
}
```

## 5. პირობითი ოპერატორები

### 5.1 ასაკის შემოწმება 1

```js
function canRecruited(age){

}
```

### 5.2 ასაკის შემოწმება 2

```js
function canRecruited(age){
    if (age >= 20){
        return true;
}
```

### 5.3 ლოგიკური მნიშვნელობის დაბრუნება
```js
function canRecruited(age){
        return age >= 20;
}
```


## 6. მასივები I
### 6.1 ცარიელი მასივი
```js
function getEmptyArray(){
    if (age >= 20){
        return true;
    } else {
        return false;
    }
}
```
### 6.2 ელემენტების რაოდენობა მასივში
```js
function getNumOfComponents(components){
    return components.length;
}

```


### 6.3 ელემენტების დამატება მასივში

```js
function addBoll(toys){ 
	return;
}
```

### 6.4 რაიმე ელემენტის დამატება მასივში
```js
function addToy(toys, toy){
	return ;
}
```

### 6.5 მასივის პირველი  ელემენტის მიღება
```js
function getFirstToy(toys){
	return ;
}
```


### 6.6 მასივის ბოლო  ელემენტის მიღება
```js
function getLastToy(toys){
	return ;
}
```

### 6.7 მასივის ელემენტების ციკლით გავლა
```js
function loopThroughComponents(components){

}
```

### 6.8 მასივის ელემენტების ციკლით გავლა და ცვლადის მნიშვნელობის დაბრუნება
```js
function loopThenGetItem(components){

    return ;
}
```


### 6.9 გამოთვალეთ ყველა ფასის ჯამი

```js
function sumPrices(prices){
    return ;
}
```

### 6.10 გამოთვალეთ ყველა უარყოფითი რიცხვის ჯამი

```js
function sumNegativeNums(nums){
    return ;
}

```

### 6.11 გამოთვალეთ ყველა ლუწი რიცხვის ჯამი

```js
function sumEvenNums(nums){
    return ;
}
``` 

### 6.12 გამოთვალეთ ყველა კენტი რიცხვის ჯამი
```js
function sumOddNums(nums){
    return ;
}
```

### 7. ისრული ფუნქციები
### 7.1 ნაგულისხმევი არგუმენტები

```js
function telmeHi(name){
    return ;
}
```

### 7.2 სიიდან ფეხბურთელთა გამოტანა კონსოლზე
 
```js
function soccersToConsole(soccers = []) {
    soccers.forEach(function(soccer) {
        console.log(soccer);
    });
```


### 7.3 ისრული ფუნქცია
```js 
const multiplication = (x, y) => {
    return x * y;
}
```

