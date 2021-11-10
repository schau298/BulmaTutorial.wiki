## Welcome to the BulmaTutorial Training Module!
In the following wiki pages you will have everything you need to get a running start using the Bulma Framework.  
### Requirements for the Training Module:
1. Basic understanding of HTML and CSS concepts.
1. A code editor preferably Visual Studio.
1. Basic knowledge of an MVC application.
1. Willing to learn a cool new idea! 
## Table of Contents
* Training Module Overview
* Introduction to Bulma Framework
* Getting Started with Bulma
* Layouts, Reactiveness, and Forms
* Popular Bulma Components
* The Bulma Lab
* External Resources and References 
## Training Module Overview
The main focus of this training module is to cover the basic components of the Bulma Framework. The concept behind the training is to learn how to create a responsive, organized, and stylish web-application using the Bulma Framework. We will be using Visual Studio 2019 to modify a simple MVC application to show off the Bulma CSS Framework. You will need prior experience working with Visual Studio, HTML and CSS. You will also need to download a GitHub starter file and follow the lab instructions to make it responsive and stylish. By the end of this training module you will be able to implement the Bulma framework, while using its various classes and modifiers in your own applications.


### Learning Objectives:
* Users will be able to import and use the Bulma framework.
* Basic understanding of popular Bulma stylings, utilities, and techniques.
* Style a webpage using the Bulma classes and “is- or has- modifiers”.

## Introduction to the Bulma Framework
Bulma is a popular CSS library that is used to enhance web pages and helps limit the amount of CSS needed by a programmer. Some other notable attributes of Bulma is that it is a free open source framework that provides simple and easy to use components to build responsive web interfaces. With simple to use components Bulma provides a faster turn-around time and, as stated before, limits the total amount of CSS needed in a web page. Bulma can be implemented into a web page with one simple CSS file by CDN. Some of the biggest benefits of Bulma include lightweight, responsive design, simple syntax, highly customizable, and easy to use. Due to its responsiveness Bulma is very mobile friendly.

### Bulma Syntax
The Bulma framework contains a very simple styling syntax. To include Bulma syntax into your everyday HTML code you would add a modifier class that starts with either _is-_ or _has-_. For example:

```ruby
<button class="button is-primary">
  Button
</button>
```

Bulma features six main colors which can be implemented using the following modifiers:
1. is-primary
1. is-link
1. is-info
1. is-success
1. is-warning
1. is-danger

Bulma features a super simple sizing scheme. Besides the default size, Bulma includes:

* is-small
* is-medium
* is-large

## Getting Started with Bulma
What makes Bulma so easy is that you only need one CSS file to use most of its functions.
Your code must be set up for the HTML5 doctype, which will ultimately make Bulma work responsively. To make your webpage responsive it is necessary to include this at the top of your code: 
`<!DOCTYPE html>`

It is also necessary to add the responsive viewport meta tag in the top of your document in order for the page to function correctly:
`<meta name="viewport" content="width=device-width, initial-scale=1">`

To include Bulma into your HTML page you will need to add the following CDN to import the Bulma framework:
`<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bulma@0.9.3/css/bulma.min.css">`

To get started using Bulma you can use the following starter code listed below.
```ruby
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Hello Bulma!</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bulma@0.9.3/css/bulma.min.css">
  </head>
  <body>
  <section class="section">
    <div class="container">
      <h1 class="title">
        Hello World
      </h1>
      <p class="subtitle">
        My first website with <strong>Bulma</strong>!
      </p>
    </div>
  </section>
  </body>
</html>
```
## Layouts, Reactiveness, and Forms
### Columns Layout
The Bulma columns layout is powered by Flexbox which means columns can be organized easily. All you need to implement columns in Bulma are the class names of columns and column. 
For example you would wrap the individual columns into a div container with the class of columns to implement the Bulma columns layout.
```ruby
<div class="columns">
  <div class="column">
    First column
  </div>
  <div class="column">
    Second column
  </div>
  <div class="column">
    Third column
  </div>
  <div class="column">
    Fourth column
  </div>
</div>
```

The sizes of the columns can easily be changed using Bulma class modifiers. Some of the common column size modifiers are listed below: 
1. _is-three-quarters_
1. _is-two-thirds_
1. _is-half_
1. _is-one-third_
1. _is-one-quarter_
1. _is-full_

With Bulma you have the ability to divide the columns into a 12 column system. You can specify how many columns you want by using the class modifier is- followed by the number of columns you want. Keep in mind the modifier class is named after how many columns you want out of 12. 

There are two other class modifiers you can add to columns which include is-offset-x and is-narrow. The is-offset-x is used within a column to create an offset look. All you have to do is include the is-offset-x class modifier to the column size class modifier. The same idea also goes with is-narrow. 

Listed below is an example of the is-offset-x class modifier:
```ruby
<div class="columns is-mobile">
  <div class="column is-half is-offset-one-quarter"></div>
</div>

<div class="columns is-mobile">
  <div class="column is-three-fifths is-offset-one-fifth"></div>
</div>

<div class="columns is-mobile">
  <div class="column is-4 is-offset-8"></div>
</div>

<div class="columns is-mobile">
  <div class="column is-11 is-offset-1"></div>
</div>
```
Listed below is an example of how to use the is-narrow class modifier: 
```ruby
<div class="columns">
  <div class="column is-narrow">
    <div class="box" style="width: 200px;">
      <p class="title is-5">Narrow column</p>
      <p class="subtitle">This column is only 200px wide.</p>
    </div>
  </div>
  <div class="column">
    <div class="box">
      <p class="title is-5">Flexible column</p>
      <p class="subtitle">This column will take up the remaining space available.</p>
    </div>
  </div>
</div>
```
### Responsiveness
Bulma does an outstanding job at making web pages responsive. Column responsiveness with Bulma sets up a different column for each breakpoint. The two easiest ways to include responsiveness with Bulma would be to use the is-mobile or is-desktop class modifier. The two modifiers can be added to the starting div class or the div that wraps the columns. 

For example, the following code shows the is-mobile class modifier that creates a mobile friendly interface that will stack the columns. 
```ruby
<div class="columns is-mobile">
  <div class="column">1</div>
  <div class="column">2</div>
  <div class="column">3</div>
  <div class="column">4</div>
</div>
```
If you wanted the responsiveness to be for a desktop or greater size you can just replace the is-mobile with is-desktop in the code listed above. 

You can also decide on custom column size breakpoints for certain viewport sizes. This idea is a little trickier, but can be implemented easily. If you wanted to create custom sizes you would use the column sizes described earlier with a -mobile, -desktop, -widescreen, or -fullhd. An example of this being used is shown below.

```ruby
<div class="columns is-mobile">
  <div class="column is-three-quarters-mobile is-two-thirds-tablet is-half-desktop is-one-third-widescreen is-one-quarter-fullhd">
    <code>is-three-quarters-mobile</code><br>
    <code>is-two-thirds-tablet</code><br>
    <code>is-half-desktop</code><br>
    <code>is-one-third-widescreen</code><br>
    <code>is-one-quarter-fullhd</code>
  </div>
  <div class="column">2</div>
  <div class="column">3</div>
  <div class="column">4</div>
  <div class="column">5</div>
</div>
```
A reference to different layouts and sizes are shown in the table below.

|      |Below 1023px|Desktop Between 1024px and 1215px|Widescreen Between 1216px and 1407px|FullHD 1408px and Above|
| ---- | ---------- | ------------------------------  | ---------------------------------  | --------------------  |
|Class | max-width  | max-width | max-width | max-width |
|.container | Full width | 960px | 1152px | 1344px |
|.container .is-widescreen | Full width | Full width | 1152px | 1344px |
|.container .is-fullhd | Full width | Full width | Full width | 1344px |
|.container .is-max-desktop | Full width | 960px | 960px | 960px |
|.container .is-max-widescreen | Full width | 960px | 1152px | 1152px |

### Bulma Forms
All of Bulma's form controls are designed for consistency and are simple to implement and use.
The following HTML form elements are supported with Bulma:

* `label`
* `input`
* `textarea`
* `select`
* `checkbox`
* `radio`
* `button`
* `help`

Wrapping the code for a from with Bulma's field modifier class acts as a container to keep all form spacing consistent. The field modifier class can be used with a text label, form control, or help text. 

The Bulma form control is a block container used to enhance form controls by wrapping the elements together. The form control class modifier should only be used with input, select, button, and icon. The main reasons to use a container would be to keep spacing consistent, amend and prepend icons to a form, combine form controls into a list and into a group. 

You can change input sizes by using the is-small, is-medium, is-large class modifiers. 

Another neat feature of Bulma is the form addons. Form addons allow you to attach controls together by using a simple class modifier to the field container. An example of this would be the following code where it adds a search button to an input. 
```ruby
<div class="field has-addons">
  <div class="control">
    <input class="input" type="text" placeholder="Find a repository">
  </div>
  <div class="control">
    <a class="button is-info">
      Search
    </a>
  </div>
</div>
```
You can also add other class modifiers to move where you would like the addon at. It is as simple as adding has-addons-right or has-addons-centered after the original field has-addons. There are so many other features within Bulma forms that you can find at the following link [Bulma Forms](https://bulma.io/documentation/form/general/).

Listed below is a full example of a Bulma form using inputs, icons, checkboxes, selects, textarea, and buttons.

```ruby
<div class="field">
  <label class="label">Name</label>
  <div class="control">
    <input class="input" type="text" placeholder="Text input">
  </div>
</div>

<div class="field">
  <label class="label">Username</label>
  <div class="control has-icons-left has-icons-right">
    <input class="input is-success" type="text" placeholder="Text input" value="bulma">
    <span class="icon is-small is-left">
      <i class="fas fa-user"></i>
    </span>
    <span class="icon is-small is-right">
      <i class="fas fa-check"></i>
    </span>
  </div>
  <p class="help is-success">This username is available</p>
</div>

<div class="field">
  <label class="label">Email</label>
  <div class="control has-icons-left has-icons-right">
    <input class="input is-danger" type="email" placeholder="Email input" value="hello@">
    <span class="icon is-small is-left">
      <i class="fas fa-envelope"></i>
    </span>
    <span class="icon is-small is-right">
      <i class="fas fa-exclamation-triangle"></i>
    </span>
  </div>
  <p class="help is-danger">This email is invalid</p>
</div>

<div class="field">
  <label class="label">Subject</label>
  <div class="control">
    <div class="select">
      <select>
        <option>Select dropdown</option>
        <option>With options</option>
      </select>
    </div>
  </div>
</div>

<div class="field">
  <label class="label">Message</label>
  <div class="control">
    <textarea class="textarea" placeholder="Textarea"></textarea>
  </div>
</div>

<div class="field">
  <div class="control">
    <label class="checkbox">
      <input type="checkbox">
      I agree to the <a href="#">terms and conditions</a>
    </label>
  </div>
</div>

<div class="field">
  <div class="control">
    <label class="radio">
      <input type="radio" name="question">
      Yes
    </label>
    <label class="radio">
      <input type="radio" name="question">
      No
    </label>
  </div>
</div>

<div class="field is-grouped">
  <div class="control">
    <button class="button is-link">Submit</button>
  </div>
  <div class="control">
    <button class="button is-link is-light">Cancel</button>
  </div>
</div>
```

## Popular Bulma Components
Bulma has many popular components and elements from button layout and colors, to responsive navbars and menus. Some of the components and elements we will cover are:

* Navbars
* Breadcrumbs and Tabs
* Cards
* Images
* Notifications
* Delete
* Progress Bars

### Navbars
Navbars in Bulma are responsive and they can support images, links, buttons, and dropdowns. Navbars are vital for navigating through websites. Bulma makes it easy by including class modifiers. Listed below are the class modifiers and what they do within a navbar.

* navbar: The main container for a navbar.
* navbar-brand: Usually used to put an image or name on the left side of the navbar.
* navbar-burger: A toggle menu used for mobile devices that shows the navigation.
* navbar-menu: Right side of the navbar and is hidden on mobile devices but shown on desktops.
* navbar-start: Left part of the menu which appears near the navbar brand element.
* navbar-end: Right part of the menu which appears at the end of the navbar.
* navbar-item: Single item of the navbar, usually an anchor tag or div. 
* navbar-link: A link for a dropdown.
* navbar-dropdown: Dropdown menu.
* navbar-divider: Horizontal line dividing navbar elements.

Below is an example of a basic navbar styled with Bulma.

```ruby
<nav class="navbar" role="navigation" aria-label="main navigation">
  <div class="navbar-brand">
    <a class="navbar-item" href="https://bulma.io">
      <img src="https://bulma.io/images/bulma-logo.png" width="112" height="28">
    </a>

    <a role="button" class="navbar-burger" aria-label="menu" aria-expanded="false" data-target="navbarBasicExample">
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
      <span aria-hidden="true"></span>
    </a>
  </div>

  <div id="navbarBasicExample" class="navbar-menu">
    <div class="navbar-start">
      <a class="navbar-item">
        Home
      </a>

      <a class="navbar-item">
        Documentation
      </a>

      <div class="navbar-item has-dropdown is-hoverable">
        <a class="navbar-link">
          More
        </a>

        <div class="navbar-dropdown">
          <a class="navbar-item">
            About
          </a>
          <a class="navbar-item">
            Jobs
          </a>
          <a class="navbar-item">
            Contact
          </a>
          <hr class="navbar-divider">
          <a class="navbar-item">
            Report an issue
          </a>
        </div>
      </div>
    </div>

    <div class="navbar-end">
      <div class="navbar-item">
        <div class="buttons">
          <a class="button is-primary">
            <strong>Sign up</strong>
          </a>
          <a class="button is-light">
            Log in
          </a>
        </div>
      </div>
    </div>
  </div>
</nav>
```

Navbars can also include a fixed or transparent element. For a fixed navabr this can be added by simply including the is-fixed-top or is-fixed-bottom to the nav class. For the transparent navbar you would have to add the class modifier is-transparent to the nav class. 

### Breadcrumbs and Tabs
Breadcrumbs and tabs are another way to include navigation for a webpage using Bulma. The Bulma breadcrumb can be implemented by adding a breadcrumb container and an unordered list. 

An example of breadcrumbs being used is shown below. 

```ruby 
<nav class="breadcrumb is-centered" aria-label="breadcrumbs">
  <ul>
    <li><a href="#">Bulma</a></li>
    <li><a href="#">Documentation</a></li>
    <li><a href="#">Components</a></li>
    <li class="is-active"><a href="#" aria-current="page">Breadcrumb</a></li>
  </ul>
</nav>
```

Tabs are very similar to breadcrumbs and can be implemented by using the class modifier tabs instead of breadcrumb. You can actually turn the code listed above into tabs by simply replacing the classes in the `nav` to "tabs". You can customize the tabs using the size class modifiers and alignment modifiers. 

### Cards
Cards are another amazing component of the Bulma framework. They can be easily implemented using a few class modifiers. Listed below are the components that are recommended to create an amazing card. 

* card: The main container for a card.
* card-header: Horizontal bar with shadowing.
* card-header-title: Left aligned bolded text for a title.
* card-header-icon: A placeholder icon.
* card-image: An image that covers the width of the card.
* card-content: Multipurpose container.
* card-footer: Used usually for horizontal list controls.
* card-footer-item: A repeatable list item. 

Example code for a well developed card is shown below.

```ruby
<div class="card">
  <div class="card-image">
    <figure class="image is-4by3">
      <img src="https://bulma.io/images/placeholders/1280x960.png" alt="Placeholder image">
    </figure>
  </div>
  <div class="card-content">
    <div class="media">
      <div class="media-left">
        <figure class="image is-48x48">
          <img src="https://bulma.io/images/placeholders/96x96.png" alt="Placeholder image">
        </figure>
      </div>
      <div class="media-content">
        <p class="title is-4">John Smith</p>
        <p class="subtitle is-6">@johnsmith</p>
      </div>
    </div>

    <div class="content">
      Lorem ipsum dolor sit amet, consectetur adipiscing elit.
      Phasellus nec iaculis mauris. <a>@bulmaio</a>.
      <a href="#">#css</a> <a href="#">#responsive</a>
      <br>
      <time datetime="2016-1-1">11:09 PM - 1 Jan 2016</time>
    </div>
  </div>
</div>
```

### Images
With Bulma you can add a container to images to make them responsive. some of the features that are included are fixed square, rounded, and retina images. There are seven dimensions you can choose from for images. The seven dimensions are: 

1. image is-16x16
1. image is-24x24
1. image is-32x32
1. image is-48x48
1. image is-64x64
1. image is-96x96	
1. image is-128x128	

You can create an easily rounded image by adding the is-rounded class modifier to the img tag. Going back to retina images it allows you to resize images that may be too big for the container they are in. So using the image is-XxX modifier in the figure class container you can resize an image to fit the container. 

```ruby
<figure class="image is-128x128">
  <img src="https://bulma.io/images/placeholders/256x256.png">
</figure>
```

### Notifications and Delete
Notifications are a very simple element you can add to your webpage with Bulma. The notifications are used to create a bold notification block to alert users of something. Notifications can be perfectly combined with the delete functionality. To implement a notification all you have to do is add the class modifier "notification" to a div class. You can customize notifications with different colors by using the color class modifiers discussed earlier. The delete function is perfect for notifications because it allows the user to clear the notification. The delete functionality is used with a button tag with a class of "delete". You can customize the delete functionality by using the color and size class modifiers. Example code of the notification with the delete functionality is shown below.

```ruby
<div class="notification is-primary">
  <button class="delete"></button>
  Primar lorem ipsum dolor sit amet, consectetur
  adipiscing elit lorem ipsum dolor. <strong>Pellentesque risus mi</strong>, tempus quis placerat ut, porta nec nulla. Vestibulum rhoncus ac ex sit amet fringilla. Nullam gravida purus diam, et dictum <a>felis venenatis</a> efficitur.
</div>
```


### Progress Bars
Progress bars in Bulma are super simple and used to improve the style of the native progress HTML tag. With Bulma you can add colors, sizes, and indeterminate functionality. The indeterminate progress bar is used when the value attribute is missing from the HTML tag. The indeterminate shows the progress bar moving. All of this can be done by adding the class modifiers to the HTML progress tag. Example code of a progress bar with Bulma is shown below. 

```ruby
<progress class="progress is-small is-primary" max="100">15%</progress>
<progress class="progress is-danger" max="100">30%</progress>
<progress class="progress is-medium is-dark" max="100">45%</progress>
<progress class="progress is-large is-info" max="100">60%</progress>
```

## The Bulma Lab
### Lab Overview
This lab will teach you how to completely style a scaffolded database MVC application that has Create, Edit, Delete, Details, and Index View all with Bulma.

Link to lab demonstration: https://drive.google.com/file/d/1frXrWSuyvPPhHUkLKvnY6Gv8V-MW8JFh/view?usp=sharing

To complete this lab you will need:

* Prior experience with MVC applications
* Visual Studio Code 2019
* Experience with HTML and CSS
* Basic understanding of C#

### Part One
1. First off, Download the GitHub Bulma Tutorial project: https://github.com/schau298/BulmaTutorial.git
1. Open the project solution in Visual Studio 2019. 
1. Before anything else, run the **“update-database”** command to download the database to your system.
1. Run the application and take a look at the Elements tab to see some basic styling techniques with Bulma.
1. Now head over to the Bulma Practice tab, this view gives you an example of how Bulma can style a database.
1. The Bulma Lab tab is the database that you are going to be styling with Bulma in this lab.
1. Open the following folder Views > BulmaLab. There is a Create, Edit, Delete, Details, and Index View.
1. First off, open the Index.cshtml file.
1. We are going to be adding the `<!DOCTYPE html>` to the top of the file right above the `<html>` tag.
1. Next we are going to add this code in between the `<html>` and `<body>` tag. This code sets the page up to be Bulma friendly by making the webpage responsive.

```ruby
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bulma@0.9.3/css/bulma.min.css">
</head>
```
11. Now we can start using Bulma. Begin by adding a background color class of your choice to the opening `<body>` tag.
```ruby
<body style="height: 1000px;" class="has-background-primary-light">
```
12. Edit the `<h1>` tag to use the hero, title, and/or the text-weight elements. 
```ruby
<h1 class="hero is-warning title is-1 has-text-weight-bold">Favorite Foods</h1>
```
13. Edit the `<p>` tag to give the Title a subtitle.
```ruby
<p class="subtitle  has-text-info">The Bulma Lab Example</p>
```
14. Style the Create New link by adding the button element to it.
```ruby
<a class="button is-success" asp-action="Create">Create</a>
```
15. Style the table using any of the Bulma table modifiers:
```ruby
<table class="table is-striped is-hoverable is-bordered is-fullwidth has-background-warning-light">
```
16. Style the table header by giving it a darker color and font.
```ruby
<thead class="has-background-warning has-text-weight-bold">
```
17. Style the Edit, Delete, and Details buttons at the bottom of the page by giving them the  “button” modifier and one of the six color modifiers.
```ruby
<a class="button is-small is-warning"></a>
```
18. Now run the project and take a look at the Bulma Lab tab to view your styling on the Index View. 

### Part Two
1. Open the Details.cshtml file in the BulmaLab folder.
1. Since you already know the code that needs to be added to make the webpage Bulma friendly, we added it for you.
1. Edit the `<body>` tag and give your page a background color.
`class="has-background-primary-light"`
1. Edit the `<h1>` tag and add the hero and title element to make it stand out.  
`class="hero is-warning title is-1"`
1. Edit the file to display like this, which uses <div> tags instead and uses the column modifiers.
```ruby
<div class="columns">
            <div class="column is-one-third has-background-danger-light">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Food)</h1>
                @Html.DisplayFor(model => model.Food)
            </div>
            <div class="column is-one-third has-background-danger">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Category)</h1>
                @Html.DisplayFor(model => model.Category)
            </div>
            <div class="column is-one-third has-background-danger-light">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Brand)</h1>
                @Html.DisplayFor(model => model.Brand)
            </div>
            <div class="column is-one-third has-background-danger">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Cost)</h1>
                @Html.DisplayFor(model => model.Cost)
            </div>
</div>
```
6. Style the Columns however you like by giving them using whatever color, size, and text style you want.
7. Just like in part one, give the edit and cancel links a button modifier and color.
`class="button is-warning"`

### Part Three
1. Open the Create.cshtml file in the BulmaLab folder.
1. Edit the body tag to display a has-background- with a color of your choice.
1. Give the `<h1>` tag a hero and title modifier like we have already done in previous sections.
1. Modify the form controls to use Bulma modifiers instead:
```ruby
<form asp-action="Create">
                <div asp-validation-summary="ModelOnly" class="has-text-danger"></div>
                <div class="field">
                    <label asp-for="Food" class="label"></label>
                    <div class="control">
                        <input asp-for="Food" class="input" type="text" placeholder="Apple" />
                        <span asp-validation-for="Food" class="has-text-danger"></span>
                    </div>
                </div>
                <div class="field">
                    <label asp-for="Category" class="label"></label>
                    <div class="control">
                        <input asp-for="Category" class="input" type="text" placeholder="Fruit" />
                        <span asp-validation-for="Category" class="has-text-danger"></span>
                    </div>
                </div>
                <div class="field">
                    <label asp-for="Brand" class="label"></label>
                    <div class="control">
                        <input asp-for="Brand" class="input" type="text" placeholder="Fruity Orchards" />
                        <span asp-validation-for="Brand" class="text-danger"></span>
                    </div>
                </div>
                <div class="field">
                    <label asp-for="Cost" class="label"></label>
                    <div class="control">
                        <input asp-for="Cost" class="input" type="text" placeholder="3" />
                        <span asp-validation-for="Cost" class="text-danger"></span>
                    </div>
                </div>
```
5.  Edit the `<div class="form-group">` to display class=”control" instead. Then put this div inside of another div that uses `<div class=”field”>`.
6. Edit the input class to use the button modifier and a Bulma color like this:
```ruby
	<input type="submit" value="Create" class="button is-success" />
```
7. Edit the final section of the file to use the control modifier in the <div> tag and the button modifier in the `<a>` tag. 
```ruby
<div class="control">
        <a class="button is-danger" asp-action="Index">Cancel</a>
</div>
```
8. To save some time copy everything from <!DOCTYPE html> down.
9. Now open the Edit.cshtml file and paste everything in it. Change any instances of Create to Edit and that is all you need to do for the edit page.

### Part Four
1. Open up the Delete.cshtml file in the BulmaLab folder. 
1. You should be able to copy and paste code from the details view into the delete view like this:
```ruby
<h1 class="hero is-warning title is-1">Are you sure you want to delete this?</h1>
    <div>
        <hr />
        <div class="columns">
            <div class="column is-one-third has-background-danger-light">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Food)</h1>
                @Html.DisplayFor(model => model.Food)
            </div>
            <div class="column is-one-third has-background-danger">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Category)</h1>
                @Html.DisplayFor(model => model.Category)
            </div>
            <div class="column is-one-third has-background-danger-light">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Brand)</h1>
                @Html.DisplayFor(model => model.Brand)
            </div>
            <div class="column is-one-third has-background-danger">
                <h1 class="has-text-weight-bold">@Html.DisplayNameFor(model => model.Cost)</h1>
                @Html.DisplayFor(model => model.Cost)
            </div>
        </div>
    </div>
```
3. Change the `<h1>` tag to something like Delete instead of details like the example code above. 
4. Lastly, add button, color and, styling modifiers to the links at the end of the file like this:
```ruby
<input type="hidden" asp-for="ID" />
        <input type="submit" value="Delete" class="button is-focused is-success" /> |
        <a class="button is-focused is-danger" asp-action="Index">Cancel</a>
```

### Bulma Lab Assessment
Please take the Bulma Lab Assessment: https://docs.google.com/forms/d/e/1FAIpQLSeuPT0h7ZzTbSwZpw19T_1tWW6RqE5wK_39cxXuHKX-W3X7yg/viewform?usp=sf_link

## External Resources and References
This Bulma training module is made possibly by many important external resources and references. You can find the links to helpful resources listed below.
* [Bulma](https://bulma.io/documentation/overview/)
* [Scotch.io](https://scotch.io/bar-talk/get-to-know-bulma-my-current-favorite-css-framework)
* [Hubspot](https://blog.hubspot.com/website/bulma-css)