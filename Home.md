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
* Other Bulma Features
## Training Module Overview
The main focus of this training module is to cover the basic components of the Bulma Framework. The concept behind the training is to learn how to create a responsive, organized, and stylish web-application using the Bulma Framework. We will be using Visual Studio 2019 to modify a simple MVC application to show off the Bulma CSS Framework. You will need prior experience working with Visual Studio, HTML and CSS. You will also need to download a GitHub starter file and follow the lab instructions to make it responsive and stylish. By the end of this training module you will be able to implement the Bulma framework, while using its various classes and modifiers in your own applications.


### Learning Objectives:
* Users will be able to import and use the Bulma framework.
* Basic understanding of popular Bulma stylings, utilities, and techniques.
* Style a webpage using the Bulma classes and “is- or has- modifiers”.

## Introduction to the Bulma Framework
Bulma is a popular CSS library that is used to enhance web pages and helps limit the amount of CSS needed by a programmer. Some other notable attributes of Bulma is that it is a free open source framework that provides simple and easy to use components to build responsive web interfaces. With simple to use components Bulma provides a faster turn-around time and, as stated before, limits the total amount of CSS needed in a web page. Bulma can be implemented into a web page with one simple CSS file by CDN. Some of the biggest benefits of Bulma include lightweight, responsive design, simple syntax, highly customizable, and easy to use. Due to its responsiveness Bulma is very mobile friendly.

Bulma features six main colors which can be implemented using the following modifiers:
1. is-primary
1. is-link
1. is-info
1. is-success
1. is-warning
1. is-danger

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


