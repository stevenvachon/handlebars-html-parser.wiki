# Treating HTML as Text
With regular Handlebars, you're producing a string that will probably be parsed by a browser at some point. This allows you to work with the template in any broken manner you choose, as long as the result is something that can be parsed as HTML/XML:
```handlebars
<tag
  {{#if something}}
    {{#if somethingElse}}attr="value"{{/if}}>text</tag>
  {{else}}
    ></tag>
  {{/if}}
```
This library is different because we are producing HTML fragments (that are no longer text). The above code will result in a messy combination of unexpected text. It will need to be rewritten as:
```handlebars
{{#if something}}
  <tag {{#if somethingElse}}attr="value"{{/if}}>text</tag>
{{else}}
  <tag></tag>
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
Downlevel-revealed comments are parsed as *regular* comments, which is fine for modern browsers, but older versions of IE® **will render them as text content**.
```html
<![if gte IE 9]>
  <p>This will produce unexpected results.</p>
<![endif]>
```
You can and *should* recreate this functionality with custom helpers.

# Spec-Compliant HTML Parsing
Sometimes this will work and sometimes it will not, depending on where your Handlebars expressions are.
```handlebars
<table>
  <a>Should not be here.</a>
  {{#if something}}
    <tr><td>text</td></tr>
  {{/if}}
</table>
```
The `<a>` will be foster parented (moved outside of `<table>`, just as the browser would do) because the HTML parser can see that it is inside a table.
```handlebars
<table>
  {{#if something}}
    <a>Should not be here.</a>
    <tr><td>text</td></tr>
  {{/if}}
</table>
```
The `<a>` will not be foster parented here because the Handlebars expression is a runtime operation that is not and cannot be performed during parsing (and subsequent compilation in your project or third-party library). The alternative would have been to dynamically split the expression into multiple expressions, which not only increases complexity of the parser/compiler, but would impede runtime performance.