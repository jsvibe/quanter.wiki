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
## :skip()
## :first
## :last
## :eq()
## :nth()
## :lt()
## :gt()
## :odd
## :even

## :intscript
## :module
## :json
## :extscript

## :theme
## :viewport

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