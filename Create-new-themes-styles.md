# Basics :gear:

In your css file you can import the default styling or start from the ground up,
```css
@import 'default.css';
```

Change the background and default color,
```css
[class*="shj-lang-"] {
	color: ...;
	background: ...;
	...
}
```

Change [token](https://github.com/matubu/speed_highlight_js/wiki/Token-list) style,
```css
.shj-syn-[token-name] {color: ...}
```

Change line numbering style,
```css
.shj-numbers {color: ...}
```

Change inline style,
```css
shj-inline {...}
```

Change oneline style,
```css
.shj-oneline {...}
```

Change multiline style,
```css
.shj-multiline {...}
```

Change the default header thing
```css
[class*="shj-lang-"]:not(code):before {...}
```

## Terminal :technologist:

For terminal coloring you can use [escape color code](https://en.wikipedia.org/wiki/ANSI_escape_code):

| black    | red      | green    | gray     | yellow   | blue     | magenta  | cyan     | white    |
| -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| \x1b[30m | \x1b[31m | \x1b[32m | \x1b[90m | \x1b[33m | \x1b[34m | \x1b[35m | \x1b[36m | \x1b[37m |

```js
export default {
  token_name: 'color code',
};
```

## Get creative :art:

Feel free to get creative and change other more fancy things,
and if you need more answer the default css file can maybe help you