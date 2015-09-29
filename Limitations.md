# IE® Conditional Comments
Downlevel-hidden comments are supported with or without nested conditions:
```html
<!--[if lt IE 7]>
  <![if gt IE 5]>
    <link href="stylesheets/ie.css" media="screen" rel="stylesheet" type="text/css"/>
  <![endif]>
<![endif]-->
```
Downlevel-revealed comments are ignored. You can and *should* recreate this functionality with custom helpers.