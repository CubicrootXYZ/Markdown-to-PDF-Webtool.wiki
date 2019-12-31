# Documentation
## API

The API has some endpoints for handling Markdown code and PDF files. 

**Convert Markdown to PDF**

Endpoint: `/markdowntopdf`

Provide the Markdown code via a `POST` request using the field `markdown`. The endpoint will convert it and save it to the database. 

Return: The endpoint returns a status (`success` or `failure`) indicating whether the request was successful or not. In the data field is a `key` located, with this key you can later get the file. The `url` in the data field is where the file later will be located, but you really should not use this here, it is more for later expansions. 

**Check if file exists**

Endpoint: `/checkfile`

Provide a key via a `GET` request using the field `key`. The endpoint will return if the corresponding file is available or not. 

_I strongly recommend always using this endpoint before accessing the file. This will prevent the enduser from running into 404 errors and gives the ability to error handle non-existing files._

Return: The endpoint returns a status (`success` or `failure`) indicating whether the request was successful or not. In the data field there is a `file_status` that indicates whether the file exists ("exists") or not ("not exists"). If the file exists an additional `url` will be provided in the data field. This is the url where the file can be downloaded. It simply points to the `file` endpoint.

**Get file**

Endpoint: `/file`

Provide a key via a `GET` request using the field `key`. The endpoint will return the file as byte object. Modern browsers will instantly download the file. 

Return: Returns the file as a byte object or raises a 404 error if the file is not available.