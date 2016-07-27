# Welcome to the www3_Bootstrap_Tutorial wiki!

## Bootstrap CDN

The advantage of downloading Bootstrap via CDN is that most people have already downloaded it from another website leading to faster load times. 

Include this code:

`<!-- Latest compiled and minified CSS -->`
`<link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">`

`<!-- jQuery library -->`
`<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>`

`<!-- Latest compiled JavaScript -->`
`<script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>`

## To Create My First Bootstrap Page

### 1. Add the HTML5 doctype

Always include this language at the beginning of the page:

`<!DOCTYPE html>`
`<html lang="en">`
  `<head>`
    `<meta charset="utf-8"> `
  `</head>`
`</html>`

This also includes the language attribute (English) and the correct character set.

### 2. Ensure proper rendering and touch zooming.

Use the following code:

`<meta name="viewport" content="width=device-width, initial-scale=1">`

`width=device-width` Matches the width of the document to the device width.

`initial-scale=1` Sets the initial scale of the page to 100%.

### 3. Create a Container

Bootstrap requires a container within which to put the site elements. You have two choices:

1. .container creates a fixed width container
2. .container-fluid creates a full width container that spans the width of the device

## Code for a basic Bootstrap page

This code shows all of the elements above.

`<!DOCTYPE html>`
`<html lang="en">`
`<head>`
  `<title>Bootstrap Example</title>`
  `<meta charset="utf-8">`
  `<meta name="viewport" content="width=device-width, initial-scale=1">`
  `<link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">`
  `<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>`
  `<script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>`
`</head>`
`<body>`
  
`<div class="container">`
  `<h1>My First Bootstrap Page</h1>`
  `<p>This part is inside a .container class.</p>`
  `<p>The .container class provides a responsive fixed width container.</p>`
`</div>`

`</body>`
`</html>`

To change to a full width container, just change `<div class="container">` to `<div class="container-fluid">`

## Bootstrap Grids

The Bootstrap grid system has four classes:

* xs (for phones)
* sm (for tablets)
* md (for desktops)
* lg (for larger desktops)

### Basic Structure of Bootstrap Grids

The following code is the basic structure of a Bootstrap Grid:

`<div class="row">`
  `<div class="col-*-*"></div>`
`</div>`

1. `<div class="row">`  Create a row.

2. `<div class="col-*-*"></div>` Add the desired number of columns. (The numbers in `col-*-*` should always add up to 12.)

Examples: 

To get three equal columns:

`<div class="row">`
  `<div class="col-sm-4">.col-sm-4</div>`
  `<div class="col-sm-4">.col-sm-4</div>`
  `<div class="col-sm-4">.col-sm-4</div>`
`</div>`

To get one small and one large column:

`<div class="row">`
  `<div class="col-sm-4">.col-sm-4</div>`
  `<div class="col-sm-8">.col-sm-8</div>`
`</div>`

## Bootstrap Text and Typography

### Default Settings

Default `<body>` and `<p>` settings: 14px font with a line height of 1.428

All `<p>` elements also have a bottom margin that equals half their computed line height (10px by default).

Bootstrap styles HTML headings as follows:

* h1 36px
* h2 30px
* h3 24px
* h4 18px
* h5 14px
* h6 12px

### Additional text formatting tags:

`<small>` Creates a smaller lighter secondary heading text

`<mark>` Highlights text

`<blockquote>` Sets text aside, adds a shaded line next to a quote
`<footer>` Put under the quote to acknowledge the source in a lighter, smaller format
`<.blockquote-reverse>` Aligns the quote and footer to the right  
NOTE: This is a class of the blockquote. Code should look like this: `<blockquote class="blockquote-reverse">`

`<dl> `Creates a list of descriptive terms. (Similar to <ul> and <ol>.) Use `<dt>` for the top term (bolded) and `<dd>` for secondary terms.

`<code>` to format as code
`<kbd>` to format keyboard strikes

### Contextual Colors and Backgrounds

`.text-muted`  Grayed out
`.text-primary`  Faded blue text
`.text-success`  Faded green text
`.text-info`  Faded dark blue text
`.text-warning`  Faded brown text
`.text-danger`  Faded red text

`.bg-primary`  Navy background, white text
`.bg-success` Light green background, black text
`.bg-info`  Light blue background, black text
`.bg-warning`  Yellow background, black text
`.bg-danger`  Red background, black text

### Additional Classes

There are a lot here, but these looked like ones I might want to refer to later:

`.lead`  Makes a paragraph stand out
`.small`  Smaller text (85% of parent)
`.text-left` / `.text-center` / `.text-right`  Text alignment
`.text-justify`  Full justification text
`.text-uppercase`  Uppercased text

For complete typography library: [http://www.w3schools.com/bootstrap/bootstrap_ref_css_text.asp](http://www.w3schools.com/bootstrap/bootstrap_ref_css_text.asp)

## Bootstrap Tables

A Basic table has light padding and only horizontal dividers.

`<div class="container">`
  `<h2>Basic Table</h2>`
  `<p>The .table class adds basic styling (light padding and only horizontal dividers) to a table:</p>`
  `<table class="table">`
    `<thead>`
      `<tr>`
        `<th>Firstname</th>`
        `<th>Lastname</th>`
        `<th>Email</th>`
      `</tr>`
    `</thead>`
    `<tbody>`
      `<tr>`
        `<td>John</td>`
        `<td>Doe</td>`
        `<td>john@example.com</td>`
      `</tr>`
      `<tr>`
        `<td>Mary</td>`
        `<td>Moe</td>`
        `<td>mary@example.com</td>`
      `</tr>`
      `<tr>`
        `<td>July</td>`
        `<td>Dooley</td>`
        `<td>july@example.com</td>`
      `</tr>`
    `</tbody>`
  `</table>`
`</div>`

Other table classes:
* `.table-striped` Adds horizontal row shading
* `.table-bordered` Adds borders on all cells
* `.table-hover`  Shades rows as you hover the mouse over it
* `.table-condensed`  Cuts padding in half to save space
* `.table-responsive`  Allows table to scroll horizontally on smaller screens

See Contextual Classes to shade the rows certain colors.

## Bootstrap Images

`.img-rounded`  Rounds the corners of the images (but not on IE8)
`.img-circle`  Puts the image in a circle
`.img-thumbnail`  Shapes the image to a thumbnail (thin border)

`  <img src="cinqueterre.jpg" class="img-thumbnail" alt="Cinque Terre" width="304" height="236">`

## Responsive Images

Use `.img-responsive` to auto set an image to block style, 100% width, and auto height so that the image will scale nicely.

`<img class="img-responsive" src="img_chania.jpg" alt="Chania">`

## Image Gallery

You can also create a gallery of of images so that people can click on the smaller images and have them get bigger.

This is the basic code for each pic:

` <div class="row">`
  `<div class="col-md-4">`
    `<a href="pulpitrock.jpg" class="thumbnail">`
      `<p>Pulpit Rock: A famous tourist attraction in Forsand, Ryfylke, Norway.</p> `
      `<img src="pulpitrock.jpg" alt="Pulpit Rock" style="width:150px;height:150px">`
    `</a>`
  `</div>`
 `<div class="col-md-4">` ...

## Responsive Embeds

For videos and such.

`<div class="embed-responsive embed-responsive-16by9">`
  `<iframe class="embed-responsive-item" src="..."></iframe>`
`</div>`

Choose the aspect ratio:

`<!-- 16:9 aspect ratio -->`
`<div class="embed-responsive embed-responsive-16by9">`
  `<iframe class="embed-responsive-item" src="..."></iframe>`
`</div>`

`<!-- 4:3 aspect ratio -->`
`<div class="embed-responsive embed-responsive-4by3">`
  `<iframe class="embed-responsive-item" src="..."></iframe>`
`</div>`

## Jumbotron