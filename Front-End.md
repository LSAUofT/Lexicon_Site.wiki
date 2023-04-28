The current HTML files were made using Nicepage; this is why the JavaScript and HTML looks bad. Fortunately, Django manages a lot of front-end stuff for you through its templates.

## Key Points

- At the very top of every HTML file, include the line `{% load static %}` — this tells Django it needs to handle static files.
- Each place that a .css, .js, or an image file name is mentioned, replace the file name with `" '<name of file>' %}"` — the single quotes are important!
    - It may be helpful to do a ctrl + f for the word ‘src’ and ‘href’ to find the places that need editing, if continuing to use Nicepage’s generated HTML files
    - An example from Home.html: `<link rel="stylesheet" href="{% static 'Home.css' %}" media="screen">`
    - Links to external webpages do ***not*** need to be edited in this way.

## File Structure

Inside each app directory (see the Django page here on the wiki for a better description of the file structure you can expect), there should be a directory called `static`, inside of which is a directory with the same name as the app. Inside ****that**** is an `images` directory. CSS and JS files specific to this app go in the directory named after the app, and images specific to this app go in the `images` directory.

If you have a static file (images, CSS, JavaScript files) that’s going to be used in multiple apps, put it in the appropriate folder in the `static` directory that is on the same level as the `manage.py` file.

When you put files in these directories, filenames need to include that additional directory.

As an example: `<img src="{% static 'images/finallogo.png' %}" class="u-logo-image u-logo-image-1">`

## Recycling HTML Code

It is also possible to have Django take some base HTML code (e.g. the code for making a navbar) and include it in a different file, so you don’t need to have the same bit of code repeated in every HTML file that uses it.

To do this, place this line about the ‘load static’ line in your HTML file: `{% include '<small piece of HTML filename>' %}`

For a particular example, see [https://www.geeksforgeeks.org/django-creating-a-multi-page-website/](https://www.geeksforgeeks.org/django-creating-a-multi-page-website/) — scroll down to about halfway or ctrl + f ‘Now, for the static file’.

## Additional Notes

- The good news about our current method of handling static photos: this will run and display the page correctly. Bad news: “This method is **************************************grossly inefficient************************************** and probably ****************insecure****************, so **it is unsuitable for production.”** (Django documentation)
- If you want to see how an HTML file is supposed to look, assuming there is no Django template language used anywhere in the file, you can select the file in PyCharm, right-click, and choose Open In > Browser > [browser of your choosing]