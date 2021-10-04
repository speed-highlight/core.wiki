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
code[class*="shj-lang-"] {...}
```

Change multiline style,
```css
[class*="shj-lang-"]:not(code) {...}
```

Change the default header thing
```css
[class*="shj-lang-"]:not(code):before {...}
```

## Get creative :art:

Feel free to get creative and change other more fancy things,
and if you need more answer the default css file can maybe help you