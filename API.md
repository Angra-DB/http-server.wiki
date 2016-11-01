# AngraDB WEB API

### GET operations

#### List all databases 
* URI: /
* Returns: a list of all available databases

#### DB Info 
* URI: /db/<db_name>/info
* Returns: size, number of documents, and so on

#### List all documents of a DB
* URI: /db/<db_name>
* Returns: all documents 

#### Returns a document with Id
* URI: /db/<db_name>/<key>
* Returns: a document

### POST operations

#### Creates a database 
* URI: /db/<db_name>
* Returns: ok

#### Creates a document 
* URI: /db/<db_name>/doc
* Payload: a document
* Returns: ok
