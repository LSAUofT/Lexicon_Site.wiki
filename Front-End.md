Django manages a lot of front-end stuff for you through its templates.

## How To Format Old Frontend Files Correctly

- Key Points:
    - at the very top of every HTML file, include the line `{% load static %}` — this tells Django it needs to handle static files
    - go through the page and find each place that a .css, .js, or an image file name is mentioned
        - it may be helpful to do a ctrl + f for the word ‘src’ and ‘href’ — i’m pretty sure the file names associated with these are the only ones that need to be replaced
        - once found, replace the file name with `" '<name of file>' %}"` — the single quotes are important!!
            - an example from Home.html:
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c1f56603-ed88-41a0-844f-28c1496ccff8/Untitled.png)
            
- Note for images:
    - image files need to go inside a separate directory called ‘images’, so the filename for .png  / .jpeg files needs to include that, like so:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fe637732-2d49-41fe-99f8-7446f8d3db70/Untitled.png)
    
- Note on file structure:
    - inside each app directory (see the [[Django page](https://www.notion.so/Django-a4175c5bff364aaa90eee9059da28c2d)](https://www.notion.so/Django-a4175c5bff364aaa90eee9059da28c2d) here on Notion for a better description of the file structure you can expect), there should be a directory called static, inside of which is an ‘images’ directory: .css and .js files specific to this app go in the static directory, and images specific to this app go in the images directory
    - if you have a static file that’s going to be used in multiple apps, put it in the static directory that is on the same level as the `manage.py` file
        - TEMPORARY NOTE: i am assuming the ‘base’ app we currently have will display the About, Contact, and Home page, so static files for those pages can go in the static directory inside the directory named ‘base’
- Note on recycling HTML code:
    - it is also possible to have Django take some base HTML code (e.g. the code for making a navbar) and include it in a different file, so you don’t need to have the same bit of code repeated in every HTML file that uses it
        - to do this, place this line about the ‘load static’ line in your HTML file: `{% include '<small piece of HTML filename>' %}`
    - for a particular example, see [https://www.geeksforgeeks.org/django-creating-a-multi-page-website/](https://www.geeksforgeeks.org/django-creating-a-multi-page-website/) — scroll down to about halfway or ctrl + f ‘Now, for the static file’

## File Structure

- I mean really this is just the backend section about how to manage static files
- good news: it will run correctly and display the page correctly
    - bad news:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d354fc2a-46cb-4363-a472-235415f76fee/Untitled.png)
    
- If you want to see how an HTML file is supposed to look, you can select the file in PyCharm, right-click, and choose Open In > Browser > [browser of your choosing]

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1ad627bc-2d93-4920-abd3-ebd9e0af292b/Untitled.png)

- Each time in an HTML file there is a reference to a CSS/js/png file, we need to replace that with `"{% static '<name of file>' %}"` — the single quotes are important!!
- Put  {% load static %} for each file