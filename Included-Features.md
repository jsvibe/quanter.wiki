## XPath Selenium
**Include on**: 26 December 2023 12:25 GMT+0530 (India Standard Time)<br/>
**Support:** Initial version to include XPath Selenium in Snizzle is `1.4.0`. XPath Selenium develope by Shahzada Modassir.
### Usage
```js
// Returns Odd elements order list
Snizzle("li[odd()]");

// Select elements with Full XPath
Snizzle("//*[@id="content"]/div[2]/section/nav/ul/li[3]");
Snizzle("/html/body/main/div/div[2]/section/nav/ul/li[3]");

// Elements with href containing 'text' match from left-to-right
Snizzle("a[start-with(@href='://')]");
// Elements with href containing 'text' match from right-to-left
Snizzle("a[end-with(@href='.com')]");
```