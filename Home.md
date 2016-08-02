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

A jumbotron is a large gray box with rounded corners and enlarged font. It is used to call attention to an area of text. It is important to put the jumbotron inside a container if you don't want it to extend off of the sides of a page.

`<div class="container">`
  `<div class="jumbotron">`
    `<h1>Title Here</h1> `
    `<p>Paragraph text here.</p> `
  `</div>`
  `<p>This is another text.</p> `
`</div>`

### Page Header

Another way to set the heading of a page apart. Adds extra space and a line under the title.

`<div class="page-header">`
  `<h1>Example Page Header</h1>`
`</div>`

## Wells

Adds a rounded border with a gray background color and some padding. Larger wells have more padding

`<div class="well well-sm">Small Well</div>`
`<div class="well">Basic Well</div>`
`<div class="well well-lg">Large Well</div>`

## Alerts

Alerts are predefined formatting with rounded corners, colored background and text. 

[http://www.w3schools.com/bootstrap/bootstrap_alerts.asp](http://www.w3schools.com/bootstrap/bootstrap_alerts.asp)

## Buttons

Bootstrap has 7 predefined button styles. Enter as a class for an `<a>`, `<button>`, or `<input>` element.

`.btn-default` - white
`.btn-primary` - blue
`.btn-success` - green
`.btn-info` - light blue
`.btn-warning` - orange
`.btn-danger` - red
`.btn-link` - slate colored text

### Button Sizes

The following classes can define the different button sizes too:

`.btn-lg`
`.btn-md`
`.btn-sm`
`.btn-xs`

### Block Level Buttons

The button will span the width of the entire parent element.

### Disabled Buttons

Disable a button and put it in a non-clickable state.

`<button type="button" class="btn btn-primary disabled">Disabled Primary</button>`

## Button Groups

You can stick buttons together into a single line. 

`<div class="btn-group">`
add buttons here
`</div>`

Vertical button bar.   `<div class="btn-group-vertical">`

Justified button group: to span the entire width of the parent element. Wrap the buttons in this button class. 

`<div class="btn-group btn-group-justified">`

### Dropdowns

To create a dropdown menu in a button:

`<div class="btn-group">`
  `<button type="button" class="btn btn-primary">Sony</button>`
  `<button type="button" class="btn btn-primary dropdown-toggle" data-toggle="dropdown">`
    `<span class="caret"></span>`
  `</button>`
  `<ul class="dropdown-menu" role="menu">`
    `<li><a href="#">Tablet</a></li>`
    `<li><a href="#">Smartphone</a></li>`
  `</ul>`
`</div>`

To create a dropdown menu in grouped buttons:

`<div class="btn-group">`
  `<button type="button" class="btn btn-primary">Apple</button>`
  `<button type="button" class="btn btn-primary">Samsung</button>`
  `<div class="btn-group">`
    `<button type="button" class="btn btn-primary dropdown-toggle" data-toggle="dropdown">`
    `Sony <span class="caret"></span></button>`
    `<ul class="dropdown-menu" role="menu">`
      `<li><a href="#">Tablet</a></li>`
      `<li><a href="#">Smartphone</a></li>`
    `</ul>`
  `</div>`
`</div>`

## Glyphicons

Mini-icon like characters. 

`<span class="glyphicon glyphicon-name"></span>`

[Complete Glyphicon Reference List](http://www.w3schools.com/bootstrap/bootstrap_ref_comp_glyphs.asp)

## Badges & Labels

### Badges

A small number with a grayed out circle behind it. Shows how many things are related to a particular link. Use the badge element within a span or button class to show.

`<a href="#">News <span class="badge">5</span></a><br>`
`<button type="button" class="btn btn-primary">Primary <span class="badge">7</span></button>`

### Labels

Call attention or provide additional information to something. Use the `.label` class and follow it by one of the six contextual classes `.label-default`, `.label-primary`, `.label-success`, `.label-info`, `.label-warning` or `.label-danger`, within a <span> element to create a label:

Example
`<h1>Example <span class="label label-default">New</span></h1>`

## Progress Bar

You can create a progress bar to show how far someone is through a certain set of procedures.

## Pagination

If you have a lot of pages, bootstrap can add page numbers to the page.

Or, you can use Bootstrap to create breadcrumbs.

`<ul class="breadcrumb">`
  `<li><a href="#">Home</a></li>`
  `<li><a href="#">Private</a></li>`
  `<li><a href="#">Pictures</a></li>`
  `<li class="active">Vacation</li> `
`</ul>`

## Pager

Adds Next/Back buttons.

`<ul class="pager">`
  `<li><a href="#">Previous</a></li>`
  `<li><a href="#">Next</a></li>`
`</ul>`

Aligns buttons to the outside:

`<ul class="pager">`
  `<li class="previous"><a href="#">Previous</a></li>`
  `<li class="next"><a href="#">Next</a></li>`
`</ul>`

## Basic List Groups

Bootstrap creates what looks like a simple table with items. You can add badges too.

When you turn the list into hyperlinks, it highlights the entire row. 

`<div class="list-group">`
  `<a href="#" class="list-group-item">First item</a>`
  `<a href="#" class="list-group-item">Second item</a>`
  `<a href="#" class="list-group-item">Third item</a>`
`</div>`

To label an item as active or disabled, just add `active` or `disabled` to the class.

You can also use the contextual classes to add colors and such.

## Bootstrap Panels

A panel is a basic box with rounded corners that surrounds content.

<div class="panel panel-default">
  <div class="panel-body">A Basic Panel</div>
</div>

A panel heading can be added that will add a shaded box around the heading content. A panel footer does the same at the foot of the content.

`<div class="panel panel-default">`
  `<div class="panel-heading">Panel Heading</div>`
  `<div class="panel-body">Panel Content</div>`
  `<div class="panel-footer">Panel Footer</div>`
`</div>`

You can also use the contextual classes to add color to the outline and shading of a panel.

## Dropdowns

This is another way to create a dropdown link.

## Bootstrap Collapse

Creates a button that hides and shows content.

`<button data-toggle="collapse" data-target="#demo">Collapsible</button>`

`<div id="demo" class="collapse">`
`Lorem ipsum dolor text....`
`</div>`

You can also create collapsible panels and lists that look more like tables.

The accordion collapsible will show one section at a time.

## Tabs and Pills

Tabs have lines around the tabs and pills do not. There are a variety of ways to show a menu as a tab/pill. This code for the dynamic tabs seems the most useful.

<ul class="nav nav-tabs">
  <li class="active"><a data-toggle="tab" href="#home">Home</a></li>
  <li><a data-toggle="tab" href="#menu1">Menu 1</a></li>
  <li><a data-toggle="tab" href="#menu2">Menu 2</a></li>
</ul>

<div class="tab-content">
  <div id="home" class="tab-pane fade in active">
    <h3>HOME</h3>
    <p>Some content.</p>
  </div>
  <div id="menu1" class="tab-pane fade">
    <h3>Menu 1</h3>
    <p>Some content in menu 1.</p>
  </div>
  <div id="menu2" class="tab-pane fade">
    <h3>Menu 2</h3>
    <p>Some content in menu 2.</p>
  </div>
</div>

To use it as a pill, just change the data-toggle attribute to `data-toggle="pill"` .

## NavBar

Go back here for information on how to create the NavBar. This page also contains information on how to make the NavBar collapsible for smaller screens like cell phones.

## Forms

## Form Inputs

Bootstrap supports all the HTML5 input types: text, password, datetime, datetime-local, date, month, time, week, number, email, url, search, tel, and color.

There is a lot more here that I have chosen not to enter at this time.

## Carousel

It is easy to include a sliding carousel of pictures. Just grab the code.

Don't forget to add javascript though or else the slider won't function.

## Modal

The Modal plugin is a dialog box/popup window that is displayed on top of the current page:

## Tooltip

The Tooltip plugin is small pop-up box that appears when the user moves the mouse pointer over an element:

## Popover

Similar to a Tooltip, but can contain more content.

## Scrollspy

The Scrollspy plugin is used to automatically update links in a navigation list based on scroll position. This is what my Life Ananda website uses.

## Affix

Works with Scrollspy. This plugin allows an element to become affixed (locked) to an area on the page. This is often used with navigation menus or social icon buttons, to make them "stick" at a specific area while scrolling up and down the page.

The plugin toggles this behavior on and off (changes the value of CSS position from static to fixed), depending on scroll position.

# Bootstrap Grids

Come back and review this more.

