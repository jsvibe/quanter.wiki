## :not()
##### HTML Elements:
```html
<li>list 1</li>
<li class="_2nd">list 2</li>
<li>list 3</li>
<li>list 4</li>
```
##### Code:
```js
Snizzle("li:not(._2nd)");
```
##### Output:
```html
<li>list 1</li>
<li>list 3</li>
<li>list 4</li>
```

## :has()
##### HTML Elements:
```html
<li>list 1</li>
<li>list 2</li>
<li><span>list 3<span></li>
<li>list 4</li>
```
##### Code:
```js
Snizzle("li:has(span)");
```
**Output:**
```html
<li><span>list 3<span></li>
```

## :filter()
##### HTML Elements:
```html
<li>list 1</li>
<li class="_2nd">list 2</li>
<li>list 3</li>
<li>list 4</li>
```
##### Code:
```js
Snizzle("li:filter(._2nd)");
```
##### Output:
```html
<li class="_2nd">list 2</li>
```

## :contains()
##### HTML Elements
```html
<h1>first Header tag</h1>
<h1>second header tag</h1>
<h1>third header of size 32px</h1>
```
##### Code:
```js
// case-sensitive method
Snizzle("h1:contains('Header')");
```
##### Output:
```html
<!-- case-sensitive -->
<h1>first Header tag</h1>
```

## :icontains()
##### HTML Elements:
```html
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
<h1>1km is equal to 1000meter</h1>
<h1>1000meter is eQual to 1km</h1>
```
##### Code:
```js
// case-insensitive
Snizzle("h1:icontains('equal')");
```
##### Output:
```html
<!-- case-insensitive -->
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
<h1>1km is equal to 1000meter</h1>
<h1>1000meter is eQual to 1km</h1>
```

## :match()
##### HTML Elements:
```html
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
<h1>1km is equal to 1000meter</h1>
<h1>1000meter is eQual to 1km</h1>
```
##### Code:
```js
Snizzles("h1:match(\\d+inch)");
```
##### Output:
```html
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
```

## :lang()
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```

## :
#### HTML Elements:
```html
```
#### Code:
```js
```
#### Output:
```html
```