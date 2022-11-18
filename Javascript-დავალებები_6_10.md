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







