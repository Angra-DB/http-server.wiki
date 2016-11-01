# AngraDB WEB API

### GET operations

#### List all databases 
* URI: /
* Returns: a list of all available databases

#### DB Info 
* URI: /db/**&lt;db_name&gt;**/info
* Returns: size, number of documents, and so on

#### List all documents of a DB
* URI: /db/**&lt;db_name&gt;**
* Returns: all documents 

#### Returns a document with Id
* URI: /db/**&lt;db_name&gt;**/**&lt;key&gt;**
* Returns: a document

### POST operations

#### Creates a database 
* URI: /db/**&lt;db_name&gt;**
* Returns: ok

#### Creates a document 
* URI: /db/**&lt;db_name&gt;**/doc
* Payload: a document
* Returns: ok
****