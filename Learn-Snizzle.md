### :get
```html
<!-- HTML -->
<form method="post">form 1</form>
<form method="get">form 2</form>
<form>form 3</form>
<form method="get">form 4</form>
<form method="post">form 5</form>
```
```js
// Code Syntax
Snizzle(":get");
```
```html
<!-- Output -->
<form method="get">form 2</form>
<form>form 3</form>
<form method="get">form 4</form>
```

## :post
```html
<!-- HTML -->
<form method="post">form 1</form>
<form method="get">form 2</form>
<form>form 3</form>
<form method="get">form 4</form>
<form method="post">form 5</form>
```
```js
// Code Syntax
Snizzle(":post");
```
```html
<!-- Output -->
<form method="post">form 1</form>
<form method="post">form 5</form>
```

## :required
```html
<!-- HTML -->
<input type="email" required/>
<input type="text"/>
<input type="password"/>
```
```js
// Code Syntax
Snizzle(":required");
```
```html
<!-- Output -->
<input type="email" required/>
```

## :valid
```html
<!-- HTML -->
<input type="email" value="codingmodassir@gmail.com" />
<input type="url" />
<input type="color" />
```
```js
// Code Syntax
Snizzle(":valid");
```
```html
<!-- Output -->
<input type="email" value="codingmodassir@gmail.com" />
```

## :invalid
```html
<!-- HTML -->
<input type="email" value="codingmodassir@gmail.com" />
<input type="url" />
<input type="color" />
```
```js
// Code Syntax
Snizzle(":invalid");
```
```html
<!-- Output -->
<input type="url" />
<input type="color" />
```

## :optional
```html
<!-- HTML -->
<input type="checkbox" required/>
<input type="email" disabled/>
<input type="password" />
<input type="number" readOnly/>
```
```js
// Code Syntax
Snizzle(":optional");
```
```html
<!-- Output -->
<input type="email" disabled/>
<input type="password" />
<input type="number" readOnly/>
```

## :name
```html
<!-- HTML -->
<input type="password"/>
<input type="url" name="web-url"/>
<input type="image"/>
<input type="number" name="num"/>
```
```js
// Code Syntax
// First method returns all input containing [name] attributes
Snizzle(":name");
// Second method returns a specific matching named element
Snizzle(":name('web-url')");
```
```html
<!-- Output -->
<!-- First -->
<input type="url" name="web-url"/>
<input type="number" name="num"/>
<!-- Second -->
<input type="url" name="web-url"/>
```

## :writable
```html
<!-- HTML -->
<input type="text" readOnly/>
<input type="text"/>
<input type="text" hidden/>
<input type="text" disabled/>
```
```js
// Code Syntax
Snizzle(":writable");
```
```html
<!-- Output -->
<input type="text"/>
```

## :input
```html
<!-- HTML -->
<textarea></textarea>
<input type="text"/>
<select></select>
<button>submit</button>
```
```js
// Code Syntax
// Returns :input (select, input, button, textarea) elements.
Snizzle(":input");
```
```html
<!-- Output -->
<textarea></textarea>
<input type="text"/>
<select></select>
<button>submit</button>
```

## :button
```html
<!-- HTML -->
<input type="button" />
<input type="text" />
<input type="submit" />
<button>submit</button>
```
```js
// Code Syntax
Snizzle(":button");
```
```html
<!-- Output -->
<input type="button" />
<input type="submit" />
<button>submit</button>
```

## :checkbox
```html
<!-- HTML -->
<input type="checkbox" />
<input type="range" />
<input type="email" />
<input type="password" />
```
```js
// Code Syntax
Snizzle(":checkbox");
```
```html
<!-- Output -->
<input type="checkbox" />
```

## :file
```html
<!-- HTML -->
<input type="password" />
<input type="image" />
<input type="file" />
<input type="submit" />
```
```js
// Code Syntax
Snizzle(":file");
```
```html
<!-- Output -->
<input type="file" />
```

## :image
```html
<!-- HTML -->
<input type="password" />
<input type="url" />
<input type="image" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":image");
```
```html
<!-- Output -->
<input type="image" />
```

## :password
```html
<!-- HTML -->
<input type="password" />
<input type="color" />
<input type="tel" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":password");
```
```html
<!-- Output -->
<input type="password" />
```

## :radio
```html
<!-- HTML -->
<input type="checkbox" />
<input type="radio" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":radio");
```
```html
<!-- Output -->
<input type="radio" />
```

## :reset
```html
<!-- HTML -->
<input type="checkbox" />
<input type="reset" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":reset");
```
```html
<!-- Output -->
<input type="reset" />
```

## :submit
```html
<!-- HTML -->
<input type="checkbox" />
<input type="submit" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":submit");
```
```html
<!-- Output -->
<input type="submit" />
```

## :text
```html
<!-- HTML -->
<input type="checkbox" />
<input type="text" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":text");
```
```html
<!-- Output -->
<input type="text" />
```

## :search
```html
<!-- HTML -->
<input type="checkbox" />
<input type="search" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":search");
```
```html
<!-- Output -->
<input type="search" />
```

## :range
```html
<!-- HTML -->
<input type="checkbox" />
<input type="range" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":range");
```
```html
<!-- Output -->
<input type="range" />
```

## :url
```html
<!-- HTML -->
<input type="checkbox" />
<input type="url" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":url");
```
```html
<!-- Output -->
<input type="url" />
```

## :color
```html
<!-- HTML -->
<input type="checkbox" />
<input type="color" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":color");
```
```html
<!-- Output -->
<input type="color" />
```

## :email
```html
<!-- HTML -->
<input type="checkbox" />
<input type="email" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":email");
```
```html
<!-- Output -->
<input type="email" />
```

## :tel
```html
<!-- HTML -->
<input type="checkbox" />
<input type="tel" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":tel");
```
```html
<!-- Output -->
<input type="tel" />
```

## :number
```html
<!-- HTML -->
<input type="checkbox" />
<input type="range" />
<input type="number" />
```
```js
// Code Syntax
Snizzle(":number");
```
```html
<!-- Output -->
<input type="number" />
```






## :center
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
  <li>list 5</li>
  <li>list 6</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:center");
```
```html
<!-- Output -->
<li>list 3</li>
<li>list 4</li>
```

## :skip()
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
  <li>list 5</li>
  <li>list 6</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("");
```
```html
<!-- Output -->
```

## :first
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:first");
```
```html
<!-- Output -->
<li>list 1</li>
```

## :last
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:last");
```
```html
<!-- Output -->
<li>list 3</li>
```

## :eq()
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:eq(2)");
```
```html
<!-- Output -->
<li>list 3</li>
```

## :nth()
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:nth(1)");
```
```html
<!-- Output -->
<li>list 2</li>
```

## :lt()
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
  <li>list 5</li>
  <li>list 6</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:lt(3)");
```
```html
<!-- Output -->
<li>list 1</li>
<li>list 2</li>
<li>list 3</li>
```

## :gt()
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
  <li>list 5</li>
  <li>list 6</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:gt(2)");
```
```html
<!-- Output -->
<li>list 4</li>
<li>list 5</li>
<li>list 6</li>
```

## :odd
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
  <li>list 5</li>
  <li>list 6</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:odd()");
```
```html
<!-- Output -->
<li>list 2</li>
<li>list 4</li>
<li>list 6</li>
```

## :even
```html
<!-- HTML -->
<ul>
  <li>list 1</li>
  <li>list 2</li>
  <li>list 3</li>
  <li>list 4</li>
  <li>list 5</li>
  <li>list 6</li>
<ul>
```
```js
// Javascript Code Syntax
Snizzle("ul li:even");
```
```html
<!-- Output -->
<li>list 1</li>
<li>list 3</li>
<li>list 5</li>
```



## :intscript
```html
<!-- HTML -->
<script src="https://cdn.jsdelivr.net/npm/snizzle/dist/snizzle-min.js"></script>
<script>
  console.log("Hello Worlds");
</script>
```
```js
// Javascript Code Syntax
Snizzle(":intscript");
```
```html
<!-- Output -->
<script>
  console.log("Hello Worlds");
</script>
```

## :module
```html
<!-- HTML -->
<script src="https://cdn.jsdelivr.net/npm/snizzle/dist/snizzle-min.js"></script>
<script>
  console.log("Hello Worlds");
</script>
<script src="root/dir/example.js" type="module"></script>
```
```js
// Javascript Code Syntax
Snizzle(":module");
```
```html
<!-- Output -->
<script src="root/dir/example.js" type="module"></script>
```

## :json
```html
<!-- HTML -->
<script src="https://cdn.jsdelivr.net/npm/snizzle/dist/snizzle-min.js"></script>
<script>
  console.log("Hello Worlds");
</script>
<script type="application/json">{"id":1, "name":"foo", "adult": true}</script>
```
```js
// Javascript Code Syntax
Snizzle(":json");
```
```html
<!-- Output -->
<script type="application/json">{"id":1, "name":"foo", "adult": true}</script>
```

## :extscript
```html
<!-- HTML -->
<script src="https://cdn.jsdelivr.net/npm/snizzle/dist/snizzle-min.js"></script>
<script>
  console.log("Hello Worlds");
</script>
```
```js
// Javascript Code Syntax
Snizzle(":extscript");
```
```html
<!-- Output -->
<script src="https://cdn.jsdelivr.net/npm/snizzle/dist/snizzle-min.js"></script>
```






## :theme
```html
<!-- HTML -->
<head>
   <title>Snizzle</title>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <meta http-equive="Content-Type" content="text/html; charset=UTF-8">
   <meta name="theme-color" content="#0866aa">
   <meta name="theme-color" content="#0866aa">
   <meta name="apple-mobile-web-app-status-bar-style" content="#0866aa">
   <meta name="msapplication-navbutton-color" content="#0866aa">
   <meta name="color-scheme" content="dark, light">
   <link rel="manifest" href="/manifest.json">
</head>
```
```js
// Javascript Code Syntax
Snizzle(":theme");
```
```html
<!-- Output -->
<meta name="theme-color" content="#0866aa">
<meta name="theme-color" content="#0866aa">
<meta name="apple-mobile-web-app-status-bar-style" content="#0866aa">
<meta name="msapplication-navbutton-color" content="#0866aa">
```
## :viewport
```html
<!-- HTML -->
<head>
   <title>Snizzle</title>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <meta http-equive="Content-Type" content="text/html; charset=UTF-8">
   <meta name="theme-color" content="#0866aa">
   <meta name="theme-color" content="#0866aa">
   <meta name="apple-mobile-web-app-status-bar-style" content="#0866aa">
   <meta name="msapplication-navbutton-color" content="#0866aa">
   <meta name="color-scheme" content="dark, light">
   <link rel="manifest" href="/manifest.json">
</head>
```
```js
// Javascript Code Syntax
Snizzle(":viewport");
```
```html
<!-- Output -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```




## :contains()
## :match()
## :icontains()

## :nth-last-of-type(n)
## :first-child
## :first-of-type
## :last-child
## :last-of-type
## :nth-child(n)
## :nth-of-type(n)
## :only-child
## :only-of-type
## :nth-last-child(n)

## :parent
## :empty
## :not()
## :lang()
## :target
## :focus
## :checked
## :enabled
## :disabled
## :root
## :selected
## :link
## :filter()
## :has()
## :visible
## :hidden
## :header
## :animated
## :offset
## :data()
## :editable
## :active
## :inline
## :charset()