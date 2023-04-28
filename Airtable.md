## Resources, Links

- API REFERENCE: [https://airtable.com/developers/web/api/introduction](https://airtable.com/developers/web/api/introduction)
    - there’s also a community-built API reference for Python specifically! found here: [https://pyairtable.readthedocs.io/en/latest/index.html](https://pyairtable.readthedocs.io/en/latest/index.html)[https://airtable.com/developers/web/api/introduction](https://airtable.com/developers/web/api/introduction)
        - This assumes you are using the API key, which will be deprecated (or possibly *is* deprecated by the time you read this). Sticking a personal access token for the right base (which is like the Airtable Excel .xslx file equivalent) in place of anywhere the API key is used will suffice.
            - every developer needs to create their own personal access token to be able to run anything airtable-related — keep it secret for security
            - for the time being we only need the **data.records:read** scope (you’ll be able to set this when generating personal access token)
        - highly recommend at least skimming Airtable API > Examples section and Getting Started sections
- airtable API encoder: [https://codepen.io/airtable/pen/MeXqOg](https://codepen.io/airtable/pen/MeXqOg)
- potentially handy?? does also assume use of API key: [https://dev.to/matthewvielkind/using-python-and-airtable-3bb7](https://dev.to/matthewvielkind/using-python-and-airtable-3bb7)
- may also have to figure out OAuth: [https://oauth.net/getting-started/](https://oauth.net/getting-started/) (or… maybe not? The OAuth access tokens you receive should be passed with your API requests as a `Authorization: Bearer header` )
    - okay wait no you can just include it as part of the request?? but probably for security reasons want to keep it secret, put in in ENV for now and sort out how to give it to users later? — i also don’t know how to set up and send a request

## some basic notes:

- an airtable environment has six main components:
    - workspace: a collection of bases
    - base: a collection of tables, looks like database, has all unique project information
        - TO FIND BASE ID, FOLLOW THESE STEPS:
            - log into Airtable account
            - go to developer hub by clicking on account icon in the upper right corner and choosing from the dropdown menu
            - click web developer api in the sidebar
            - scroll to the bottom of the introduction page
            - click on the base you want the base id for
            - on this new page, should be a line that says “The ID for this base is [BASE ID HERE]”.
    - table: like a spreadsheet, stores data in rows and columns
    - view: different ways of looking at the data (grid view, gantt table view, gallery view, etc)
    - field: information; different field types include long data, image, date, audio
    - record: one row of the table?? i think?? (this website is extremely vague and confusing but is the source here: [https://hevodata.com/learn/best-airtable-examples/](https://hevodata.com/learn/best-airtable-examples/))
- uses REST api
    - means Representational state transfer: “a software architectural style that describes a uniform interface between physically separate components, often across the Internet in a Client-Server architecture” (wikipedia)
        - you can expect this API to conform to REST design standards
        - more here: [https://www.ibm.com/cloud/learn/rest-apis](https://www.ibm.com/cloud/learn/rest-apis)
- to generate a personal access token
    - log into Airtable account
    - click on the account icon in the upper right
    - click on “Developer Hub”
    - Personal Access Tokens should be an option in the sidebar, you can figure out the rest from there
        - make sure your scope is set to read, and that the environment variable on both your computer and in your IDE is set so that it’s TEMP_KEY=[YOUR ACCESS TOKEN]  (without the square brackets)
            - in Pycharm, should look like this; put the TEMP_KEY=[YOUR ACCESS TOKEN] in the textfield next to Environment Variables:
            
            ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/602b581d-6dd1-46c0-8c5f-0409d8c4ccb0/Untitled.png)
            
    - for more help with this: [https://airtable.com/developers/web/guides/personal-access-tokens](https://airtable.com/developers/web/guides/personal-access-tokens)
- pyairtable:
    - when you do a search with it using `table.all()`, you will get back results from that table in the form of a list containing a dict containing another dict that has all the data for one row of the table
        - outer list is list of search results
        - outer dict contains ‘id’, ‘createdTime’, and ‘fields’ of a record (one row of the table)
        - inner dict associated with the key ‘fields’ is going to have key that is column header, and value that is the value for that particular row