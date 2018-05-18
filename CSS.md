Welcome to the Donut Style Guide (tm). This is here to assist you in formatting
your HTML so that it conforms to the rest of the website. If you have any
questions about how to format your CSS or if you think anything is wrong in
this guide, contact Logan Apple (lapple@caltech.edu or loganapple@hotmail.com).

# Important Notes

For the love of all that is good in CSS, wrap your content in a main
container and then a jumbotron:

<div class="container theme-showcase" role="main">
    <div class="jumbotron">...</div>
</div>

If you don't do this, your HTML will break on mobile. Nobody wants that.

Also note that all of the CSS is designed to be modular so you can just
reference multiple classes in a single element to make it how you want it to
be. For instance:

<div class="half-float-right medium-text">...</div>

# General Notes

All links are made such that there is an orange color transition -- this is,
of course, a prominent theme of the website given that Caltech's colors are
white and orange. This is also true for buttons and, honestly, anything you
can hover.

# Buttons

All buttons are automatically equipped with a simple opacity transition,
however to make the button fully formatted and theme compliant, make sure it 
has the .btn class.

<button class="btn">Wow, what a button.</button>

# Containers

As previously mentioned, wrap all of your main content in a jumbotron. That
means the first and only child of the body should be a div with the jumbotron
class. Note that the jumbotron includes several classes that will format forms
automatically.

If you want to make a page where you have two halves, make use of the .half-
float-right and .half-float-left classes for your divs:

<div class="half-float-left">...</div>
<div class="half-float-right">...</div>

Note that on mobile in a portrait orientation, this will display the left-half
on top and the right-half below it.

# Fonts and Text

The primary font for Caltech Donut is Google Open Sans, specifically the 300,
400, and 600 weight variants. If, for any reason, Google stops hosting fonts,
somebody will need to change this. The title font for the homepage is a custom
fonttype that is stored directly on the server as donutfont.ttf. If something
has gone wrong with this, contact Logan Apple at the e-mail addresses given
at the start of this guide.

If you want to change the size of your text, there are three options available:
(1) .large-text, (2) .medium-text, (3) .small-text. These should be included on
your divs which contain your paragraph tags. THESE WILL NOT MODIFY HEADINGS.

If you want to use a heading tag, only h1 and h2 are currently formatted and
supported on the site.

If you want to move your text -- and all objects within a div therein -- you
should include either the .pos-center, .pos-left, or .pos-right classes on your
divs.

# Misc

There are IDs in the CSS setup for the header, footer, and copyright. These are
unique to those objects and should not be applied to anything else. If you
think you have to use them for something you're doing, odds are you're wrong.

# Mobile

What's great about the design of this CSS is that you should never have to worry
about what's going to happen on a mobile device. All of the classes will format
themselves quite nicely on a mobile device assuming you didn't include something
extraneous or misclassify an object by accident. If, however, something has gone
wrong that you are certain was the fault of the style sheet, contact Logan Apple
at either of the email addresses given at the top of this guide.