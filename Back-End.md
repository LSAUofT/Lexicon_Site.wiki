A basic overview of important directories.

In the LexiconSite folder:

- This folder has all the actual code for making the site work using Django — this is the larger project folder that Django makes for you and fills with starter files when you start a Django project from scratch. (This should help orient you if you are going through part 1 of the Django beginner’s tutorial and comparing it to the existing code.)

- `venv` has all the stuff needed for setting up a virtual environment
    - This is a way to set up a “space” in your computer where only certain specific libraries are installed, so everyone working on a project can be sure they’re using the same dependencies.

- `LexiconSite` — the second one, inside the first — has code for establishing a Django website. It contains a collection of settings for a particular instance of Django. `__init__.py` initializes this whole folder as a package, so you can use this name to import code inside this folder.
    - According to Django’s tutorial, this folder shouldn’t be in the web server’s doc root because it’s a security risk. I only know what some of these words mean.
    - `settings.py` contains the configuration for this project. There’s a lot here I don’t know about the details of.
    - `urls.py` specifies something like a “table of contents” for the site. Declare URLs here! And also see the “URL Dispatchers” page of Django documentation for details on request handling.
    - `asgi.py` and `wsgi.py` are the entry point for web servers to serve the project. Further details are beyond me.

- `base` and `seach` are both “apps”: directories housing all the stuff needed for their respective web applications. (Take a look at [Django tutorial part 1](https://docs.djangoproject.com/en/4.2/intro/tutorial01/) for what projects vs apps are.)
    - `base` provides all the functionality needed for just displaying unchanging pages (e.g. the About pages, the Home page).
    - `search` is for the website’s search functions, both basic and advanced. Currently, advanced search doesn’t do anything.
    - Since there are on the same level as `manage.py`, these can be imported as their own top-level modules.
    - In general, views are located in `<app-name>/views.py` .

- `static` is where we store images, JavaScript files, and CSS files that will be used by multiple apps. Each type of file is in their own appropriately-named directory.
    - For more on how to handle static files: [https://docs.djangoproject.com/en/4.0/howto/static-files/](https://docs.djangoproject.com/en/4.0/howto/static-files/)
    - Note: the way we are currently handling static files is... bad. Something worth looking into and cleaning up in future.

- `requirements.txt` lists the dependencies for this project.