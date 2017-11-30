# AngraDB WEB API

### GET operations

#### Alive
* URI: /
* Returns: 200 OK

#### List all databases (não funciona)
* URI: /
* Returns: a list of all available databases

#### DB Info (não funciona)
* URI: /db/**&lt;db_name&gt;**/info
* Returns: size, number of documents, and so on

#### List all documents of a DB (não funciona)
* URI: /db/**&lt;db_name&gt;**
* Returns: all documents 

#### Returns a document with Id
* URI: /db/**&lt;db_name&gt;**/**&lt;key&gt;**
* Returns: a document

### POST operations

#### Creates a database 
* URI: /db/create
* Payload: db_name
* Returns: ok

#### Creates a document 
* URI: /db/**&lt;db_name&gt;**/doc
* Payload: a document
* Returns: ok

#### Update a document 
* URI: /db/**&lt;db_name&gt;**/update/**&lt;id&gt;**
* Payload: a document
* Returns: ok

### DELETE operations

#### Delete a document with Id
* URI: /db/**&lt;db_name&gt;**/**&lt;key&gt;**
* Returns: ok

#### Delete a database (não funciona)
* URI: /db/**&lt;db_name&gt;**
* Returns: ok
****