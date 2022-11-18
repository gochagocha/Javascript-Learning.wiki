## 6. მასივები I
### 6.1 ცარიელი მასივი
დაასრულეთ ფუნქცია **getBlankArray** ისე, რომ მან დააბრუნოს ცარიელი მასივი.
```js
function getEmptyArray(){
    return ;
}

//ფუნქციის გამოყენება
console.log(getEmptyArray());
```
### 6.2 ელემენტების რაოდენობა მასივში
დაასრულეთ ფუნქცია **getNumOfComponents** ისე, რომ მან დააბრუნოს მასზე გადაცემული **components** მასივის ელემენტების რაოდენობა.
```js
/**
 * პარამეტრი components {array} 
 */
function getNumOfComponents(components){
    return components.length;
}

//ფუნქციის გამოყენება
console.log(getNumOfComponents([44, 'აბგდ', 'M', 35]));
```


### 6.3 ელემენტების დამატება მასივში

დაასრულეთ ფუნქცია **addBoll** ისე, რომ მან დამატოს "ბურთი"  მასზე გადაცემულ **toys** მასივს და დააბრუნოს იგივე მასივი.
```js
/**
 *  პარამეტრი toys {array}
 */

function addBoll(toys){ 
	return;
}

//ფუნქციის გამოყენება
console.log(addBoll(["ოვერბორდი", "პაზლი", "ლეგო"]));
```

### 6.4 რაიმე ელემენტის დამატება მასივში

დაასრულეთ ფუნქცია addToy, რომელსაც გადაეცემა პარამეტრებად ცვლადი toy და მასივი toys. ფუნქციამ უნდა დააბრუნოს toys მასივი, რომელშიც დამატებული იქნება toy ცვლადის მნიშვნელობა.
```js
/**
 *  პარამეტრი toys {array}
 *  პარამეტრი toy {string}
 */

function addToy(toys, toy){
	return ;
}

//ფუნქციის გამოყენება
console.log(addToy(["ოვერბორდი", "პაზლი", "Lego"], "Yo-yo"));
```

### 6.5 მასივის პირველი  ელემენტის მიღება

დაასრულეთ ფუნქცია getFirstToy, ისე რომ დააბრუნოს მასზე გადაცემული toys მასივიდან პირველი ელემენტი.
```js
/**
 *  პარამეტრი toys {array}
 */

function getFirstToy(toys){
	return ;
}

//ფუნქციის გამოყენება
console.log(getFirstToy(["ოვერბორდი", "პაზლი", "Lego"]));
```


### 6.6 მასივის ბოლო  ელემენტის მიღება

დაასრულეთ ფუნქცია getLastToy, ისე რომ დააბრუნოს მასზე გადაცემული მასივის ბოლო ელემენტი.
```js
/**
 *  პარამეტრი toys {array}
 */

function getLastToy(toys){
	return ;
}

//ფუნქციის გამოყენება
console.log(getLastToy(["ოვერბორდი", "პაზლი", "Lego"]));
```

### 6.7 მასივის ელემენტების ციკლით გავლა

ციკლით გაიარეთ მასივის ყოველი ელემენტი და კონსოლზე გამოიტანეთ ისინი.
```js
/**
 * პარამეტრი components   {array} 
 */
function loopThroughComponents(components){

}

//ფუნქციის გამოყენება
loopThroughComponents([44, 'აბგდ', 'M', 35, true]);
```

### 6.8 მასივის ელემენტების ციკლით გავლა და ცვლადის მნიშვნელობის დაბრუნება

**loopThenGetItem** ფუნქციიდან დააბრუნეთ ცვლადი item-ის მნიშვნელობა და შეასრულეთ components.forEach იტერაცია.
```js
/**
 * პარამეტრი components {array} 
 */
function loopThenGetItem(components){

    return ;
}

//ფუნქციის გამოყენება
console.log(loopThenGetItem(["კაფე", "რესტორანი", "ბარი"]));
```


### 6.9 გამოთვალეთ ყველა ფასის ჯამი

დაასრულეთ ფუნქცია **sumPrices** ისე, რომ დააბრუნოს მასზე გადაცემული ფასების Prices მასივში შემავალი ყველა ფასის ჯამი. ჩვენ ჯერ არ გაგვივლია reduce, ასე რომ, თუნდაც იცოდეთ, არ გამოიყენოთ ის.
```js
/**
 * პარამეტრი prices {array} 
 */
function sumPrices(prices){
    return ;
}

//ფუნქციის გამოყენება
console.log(sumPrices([25,77, 1002, 0, 57])); 
```

### 6.10 გამოთვალეთ ყველა უარყოფითი რიცხვის ჯამი

დაასრულეთ ფუნქცია sumNegativeNums ისე, რომ დააბრუნოს მასზე გადაცემული nums მასივში შემავალი ყველა უარყოფითი რიცხვის ჯამი.
```js
/**
 * პარამეტრი nums  {array} 
 */
function sumNegativeNums(nums){
    return ;
}

//ფუნქციის გამოყენება
console.log(sumNegativeNums([15,-7, 10, -37, -57]));
```

### 6.11 გამოთვალეთ ყველა ლუწი რიცხვის ჯამი

დაასრულეთ ფუნქცია **sumEvenNums** ისე, რომ დააბრუნოს მასზე გადაცემული nums მასივში შემავალი ყველა ლუწი რიცხვის ჯამი. რიცხვები შეიძლება იყოს როგორც დადებითი, ასევე უარყოფითი.
```js
/**
 * პარამეტრი nums  {array} 
 */
function sumEvenNums(nums){
    return ;
}

//ფუნქციის გამოყენება
console.log(sumEvenNums([16,-3, 10, -32, -57]));
``` 

### 6.12 გამოთვალეთ ყველა კენტი რიცხვის ჯამი
```js
/**
 * პარამეტრი nums  {array} 
 */
function sumOddNums(nums){
    return ;
}

//ფუნქციის გამოყენება
console.log(sumOddNums([16,-3, 10,17, -57]));
```

### 7. ფუნქციები I
### 7.1 ნაგულისხმევი არგუმენტები

დაასრულეთ ფუნქცია **telmeHi** ისე, რომ დააბრუნოს **Hi** და მას მიაყოლოს არგუმენტად გადაცემული **name**-ის მნიშვნელობა. თუ **name**-ი არ გადაეცემა ფუნქციას, ნაგულისხმევი არგუმენტი იყოს **Guys** 
```js
/**
 * პარამეტრი name {string} 
 */ 

function telmeHi(name){
    return ;
}

//sample usage
console.log(telmeHi("მიშა")) ;
console.log(telmeHi()) ;
```

### 7.2 ნაგულისხმევი არგუმენტები რიცხვისთვის

დაასრულეთ ფუნქცია **squared** ისე, რომ დააბრუნოს მასზე გადაცემული არგუმენტის კვადრატი. თუ არგუმენტი არ გადაეცემა ნაგულისხმევი არგუმენტი იყოს 1. 
```js
/**
 * პარამეტრი x {number} 
 */

function squared(x){
    return ;
}

//ფუნქციის გამოყენება
console.log(squared(7)) ;
console.log(squared()) ;
```

### 7.3 ნამრავლის ფუნქციის განსაზღვრა

დაასრულეთ ფუნქცია **multiplication** რომელსაც გადაეცემა ორი რიცხვითი არგუმენტი და დააბრუნებს მათ ნამრავლს.  თუ არგუმენტი არ გადაეცემა ნაგულისხმევი არგუმენტები იყოს 1.

```js
/**
 * პარამეტრი x {number}
 * პარამეტრი y {number} 
 */
function multiplication(x, y){
    return ;
}

//ფუნქციის გამოყენება
multiplication(7, 9); // 63
multiplication(); // 1
```

### 7.4 ცვლადით ფუნქციის განსაზღვრა

განსაზღვრეთ ფუნქცია **multiplication** ცვლადის საშუალებით. 

const multiplication = function (x, y){
    return x * y;
}

//ფუნქციის გამოყენება
multiplication(7, 9); // 63










დავალება
ისრული ფუნქცია 

გადააკეთეთ წარმოდგენილი multiplication ფუნქცია ისრულ ფუნქციად. შეინარჩუნეთ მისი სახელიც და ლოგიკაც.

const multiplication = function (x, y){
    return x * y;
}


// გადაკეთების შემდეგ 
const multiplication = (x, y) => {
    return x * y;
}


//ფუნქციის გამოყენება
multiplication(7, 9); // 63











დავალება
ისრული ფუნქცია squared 

განსაზღვრეთ ისრული ფუნქცია squared, რომელიც დააბრუნებს მასზე გადაცემული არგუმენტის კვადრულ მნიშვნელობას.

/**
 * პარამეტრი a {number} 
 */

Const squared = (a) => {
    return a * a;
}

//ფუნქციის გამოყენება
console.log(squared(9)) ; // დააბრუნებს 81



დავალება
ციკლში ისრული ფუნქცია 

წარმოდგენილ მაგალითში .forEach-ში გამოყენებული ფსევდო ფუნქცია გადააკეთეთ ისრულ ფუნქციად

/**
 * პარამეტრი components {array}
იყო
function loopThroughComponents(components){
    components.forEach(function(component) {
        console.log(component);
    });
}
 */

function loopThroughComponents(components){
    components.forEach((component) => {
        console.log(component);
    });
}

//ფუნქციის გამოყენება
loopThroughComponents(["ანა", "ნიკა", "ქეთი"]);











დავალება
ისრული ფუნქცია priceSum

განსაზღვრეთ ისრული ფუნქცია priceSum, რომელიც დააბრუნებს მასზე გადაცემული ფასების მასივის ჯამს.

/**
 * პარამეტრი prices {array} 
 */

const priceSum = (prices) => {
    let sum = 0;
    prices.forEach((price) => {
        sum += price;(sum = sum + price)
    });
    return sum;
}

//ფუნქციის გამოყენება
console.log(priceSum ([25, 0, 53, 107])) ; // დააბრუნებს 185













