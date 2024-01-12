<details open>
<summary><code>:not()</code></summary><br>

**HTML Elements**
```html
<li>list 1</li>
<li class="_2nd">list 2</li>
<li>list 3</li>
<li>list 4</li>
```
**Code**
```js
Snizzle("li:not(._2nd)");
```
**Output:**
```html
<li>list 1</li>
<li>list 3</li>
<li>list 4</li>
```

</details>
<details>
<summary><code>:has()</code></summary><br>

**HTML Elements**
```html
<li>list 1</li>
<li>list 2</li>
<li><span>list 3<span></li>
<li>list 4</li>
```
**Code**
```js
Snizzle("li:has(span)");
```
**Output:**
```html
<li><span>list 3<span></li>
```

</details>
<details>
<summary><code>:filter()</code></summary><br>

**HTML Elements**
```html
<li>list 1</li>
<li class="_2nd">list 2</li>
<li>list 3</li>
<li>list 4</li>
```
**Code**
```js
Snizzle("li:filter(._2nd)");
```
**Output:**
```html
<li class="_2nd">list 2</li>
```

</details>
<details>
<summary><code>:contains()</code></summary><br>

**HTML Elements**
```html
<h1>first Header tag</h1>
<h1>second header tag</h1>
<h1>third header of size 32px</h1>
```
**Code**
```js
// case-sensitive method
Snizzle("h1:contains('Header')");
```
**Output:**
```html
<!-- case-sensitive -->
<h1>first Header tag</h1>
```

</details>
<details>
<summary><code>:icontains()</code></summary><br>

**HTML Elements**
```html
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
<h1>1km is equal to 1000meter</h1>
<h1>1000meter is eQual to 1km</h1>
```
**Code**
```js
// case-insensitive
Snizzle("h1:icontains('equal')");
```
**Output:**
```html
<!-- case-insensitive -->
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
<h1>1km is equal to 1000meter</h1>
<h1>1000meter is eQual to 1km</h1>
```

</details>
<details>
<summary><code>:match()</code></summary><br>

**HTML Elements**
```html
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
<h1>1km is equal to 1000meter</h1>
<h1>1000meter is eQual to 1km</h1>
```
**Code**
```js
Snizzles("h1:match(\\d+inch)");
```
**Output:**
```html
<h1>1 feet is Equal to 12inch</h1>
<h1>12 inch is equaL to 1feet</h1>
```

</details>
<details>
<summary><code>:lang()</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>
<details>
<summary><code>:not</code></summary><br>

**HTML Elements**
```html
```
**Code**
```js

```
**Output:**
```html
```

</details>