# Mismatched "Dynamic Tags"
```handlebars
<{{tag}}> text </tag>
```
The HTML parser cannot know what the runtime value of `{{tag}}` will be, so it will see `</tag>` as either a parent's closer or a stray tag (which will be ignored). Ultimately, you'll end up with an incorrectly structured document.


# IE® Conditional Comments
Downlevel-hidden comments are supported with or without nested conditions:
```html
<!--[if lt IE 8]>
  <![if gt IE 7]>
    <link href="stylesheets/ie.css" media="screen" rel="stylesheet" type="text/css"/>
  <![endif]>
<![endif]-->
```
Downlevel-revealed comments are ignored and their contents will be parsed as HTML:
```html
<![if gte IE 9]>
  <p>Your browser doesn't suck.</p>
<![endif]>
```
You can and *should* recreate this functionality with custom helpers.