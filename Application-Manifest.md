Each application requires a manifest so the mod knows the details of the application.

The file must be a JSON file named the same as your applications registry name ("application_name.json") and placed in the data folder under "apps"

### Example Path

    data/example_mod/apps/example_application.json

## Example manifest file

    {
      "name": "Example Application",
      "version": "0.1.0",
      "author": "Example Author",
      "startPosition": "center"
    }

## Manifest file Options
* name : The name of the application. *Required*
* version : The version of the application. Usually just the version of the applications mod. *Required*
* author : The author of the application. Usually just the author of the applications mod. *Required*
* website : The website of the application. Usually just the website of the applications mod. *Optional*
* startPosition : The start position of the applications window on the screen. Default: centre. *Optional*