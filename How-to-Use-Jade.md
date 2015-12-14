# Jade Styleguide

We use Jade as a node templating engine for our pages at ATTN: Jade produces HTML, supports dynamic code, and supports reusability. 

To learn more about the Jade language and the extent of its capabilities, [go here](http://jade-lang.com/reference/). You can also practice writing Jade in [this Jade walkthrough](http://www.learnjade.com/tour/intro/).

The below will help you when writing Jade for [attn.com](http://www.attn.com) templates.

## Table of Contents
1. [Set Up](#set-up)
2. [Important Notes](#important-notes)
3. [Our Use](#our-use)
    - [Basic Formatting](#basic-formatting)

## Set Up

**Install Jade**

```
npm install jade
```

**File Types**  

Files are appended with `.jade`

**Syntax Highlighting**  

Use Atom's Package Manager to install [language-jade](https://atom.io/packages/language-jade)

**Code Linter**  

Use Atom's Package Manager to install [linter-jade](https://atom.io/packages/linter-jade)

## Important Notes

**TODO:** 
- Stress importance of Semantic Markup
- Less is more

## Our Use

### Basic Formatting  
When possible, use a minimal approach to formatting. We'll explore a few use-cases later in this document that describe exceptions to this rule. 

This means: 
- Do not use `div` to specify a `<div>` element. Reference the element by its class or ID only
- Write class names and ID names using appropriate `.` and `#` notation

```jade
//- Bad
div.wrapper
  header(class="header--main")
    a(href="/") Logo

//- Good
.wrapper
  header.header--main
    a(href="/") Logo
```

### Attributes
When writing attributes, make sure you do the following:
- List all attributes in alphabetical order
- List all attributes in a list format for readability, not a long string
- Use commas to separate attributes

```jade
//- Bad
main(
data-id="#{story.id}" data-url="/#{story.path}" class=typeof story.image_url !== "undefined" ? "page--story-featured-img" : "" class="content page--story" id="story-#{story.id}"
)

//- Good
main(
  class="content page--story",
  class=typeof story.image_url !== "undefined" ? "page--story-featured-img" : "",
  data-id="#{story.id}",
  data-url="/#{story.path}",
  id="story-#{story.id}"
)
```
