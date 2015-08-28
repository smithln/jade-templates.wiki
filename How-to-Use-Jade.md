# Jade Styleguide

We use Jade as a node templating engine for our pages at ATTN: Jade produces HTML, supports dynamic code, and supports reusability. 

To learn more about the Jade language and the extent of its capabilities, [go here](http://jade-lang.com/reference/). You can also practice writing Jade in [this Jade walkthrough](http://www.learnjade.com/tour/intro/).

## Set Up

**Install Jade**

`npm install jade`
or
`npm install jade --global`

**File Types**
Files are appended with `.jade`

**Syntax Highlighting**
Use Atom's Package Manager to install [language-jade](https://atom.io/packages/language-jade)

## Important Notes

### The basics of writing Jade

The first word in your line is your `<html>` tag. To add an ID or class to a tag, do the following:
```
// tag
p

// add ID
p#id-name

// add class
p.class-name

// add ID + class
p.class-name.another-class-name#id-name.even-another-class-name
```

Add text by adding a space after your tag. For large blocks, append your text with an indent and a pipe.
```
p Hello World!

p
  | This is the first line of my text block
  | and it continues, to this line
  | because it can.
```

Elements + Tags are nested using indents, or can utilize what Jade calls Block Expansion. Be careful with text + block expansion, as a misplaced `:` can attribute text to a tag.
```
// indents
nav
  ul
    li
    li

// block expansion
div: a.link: p.link__text Hello World!
```

Attributes are added using `()`.
```
input(type="text", name="login")
```

Use Template Includes when adding partials to your markup
```
// subscribe-form.jade
.subscribe-form
  form(role="form", method="post").subscribe
    h3 Form Title
    input(type="text, placeholder="your email"...
```
```
// page.jade
p I am a page
include subscribe-form
```

*Jade also supports variable assignments, sequence + object iterations, conditionals, mixins and much more.*

### Interpolation

Jade supports interpolation, which we use for many of our object calls.

**String Interpolation, Escaped**
```
div.taxonomy--header 
  span #{story.issue}
```

**String Interpolation, Unescaped**
```
div.story__body 
  include partials/message--fb.html
    !{story.body}
```

**When Using Interpolation w/ element ID's**
Treat the ID like an attribute
```
main.content.page--story.page--story-featured-img(id="story-#{story.id}", ...
```

**TODO:** 
- Stress importance of Semantic Markup
- Less is more

## Our Use

**TODO:**
- Add info about jade features
- Explain conditionals
- Explain includes
- Explain mixins