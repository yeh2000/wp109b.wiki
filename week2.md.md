# 第二週筆記

## 圖片 The alt Attribute

```html
<!DOCTYPE html>
<html>
<body>

<img src="img_typo.jpg" alt="Girl with a jacket">

<p>If we try to display an image that does not exist, the value of the alt attribute will be displayed instead. </p>

</body>
</html>
```

## 文字顏色 The style Attribute

```html
<!DOCTYPE html>
<html>
<body>

<h2>The style Attribute</h2>
<p>The style attribute is used to add styles to an element, such as color:</p>

<p style="color:#EBBAB9;">This is a baby pink paragraph.</p>

</body>
</html>
```
## 字體放大 Bigger Headings

```html
<!DOCTYPE html>
<html>
<body>

<h1 style="font-size:50px;">Heading 1</h1>

<p>You can change the size of a heading with the style attribute, using the font-size property.</p>

</body>
</html>
```
## 段落 paragraphs

### 空格、水平線、換行

```html
<!DOCTYPE html>
<html>
<body>

<p>
This paragraph
contains a lot of lines
in the source code,
but the browser 
ignores it.
</p>
<hr/>
<p>
This paragraph
contains  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  a lot of spaces
in the source     code,
but the  browser 
ignores it.
</p>
<hr/>
<p>
The number of lines in a paragraph depends on the size of the browser window.<br>If you resize the browser window, the number of lines in this paragraph will change.
</p>

</body>
</html>

```


### 詩句

```html

<!DOCTYPE html>
<html>
<body>

<p>The pre tag preserves both spaces and line breaks:</p>

<pre>
   My Bonnie lies over the ocean.

   My Bonnie lies over the sea.

   My Bonnie lies over the ocean.
   
   Oh, bring back my Bonnie to me.
</pre>

</body>
</html>

```

