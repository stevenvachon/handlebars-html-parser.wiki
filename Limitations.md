# IE® Conditional Comments
Downlevel-hidden comments are supported with or without nested conditions:
```html
<!--[if lt IE 8]>
  <![if gt IE 6]>
    <link href="stylesheets/ie.css" media="screen" rel="stylesheet" type="text/css"/>
  <![endif]>
<![endif]-->
```
Downlevel-revealed comments are ignored and their contents will be parsed as HTML:
```html
<![if lt IE 6]>
  <p>Please upgrade your Internet Explorer version.</p>
<![endif]>
```
You can and *should* recreate this functionality with custom helpers.