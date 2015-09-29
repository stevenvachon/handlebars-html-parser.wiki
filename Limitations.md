# Treating HTML as Text
With regular Handlebars, you're producing a string that will probably be parsed by a browser at some point. This allows you to work with the template in any broken manner you choose, as long as the result is something that can be parsed as HTML/XML:
```handlebars
<tag
  {{#if something}}
    attr="value">text</tag>
  {{else}}
    />
  {{/if}}
```
This library is different because we are producing HTML fragments. The above code will result in a messy combination of unexpected text. It will need to be rewritten as:
```handlebars
{{#if something}}
  <tag attr="value">text</tag>
{{else}}
  <tag/>
{{/if}}
```
This is a more maintainable way of writing templates anyway.

# Mismatched "Dynamic Tags"
```handlebars
<{{tagA}}> text </tag>
{{!-- or --}}
<{{tagA}}> text </{{tagB}}>
```
The HTML parser cannot know what the runtime value of `{{tagA}}` will be, so it will see `</tag>` and `{{tagB}}` as either a parent's closer or as stray tags to be ignored. Ultimately, you'll end up with an incorrectly structured document.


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