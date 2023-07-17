This documentation explains the architecture of the OpenSearch-Metadata-Hub.

# Runtime architecture

![Runtime_Architecture drawio](https://github.com/amosproj/amos2023ss02-open-search-meta-data-hub/assets/66528947/cf865aaa-929d-4581-b75f-767ad5694920)


## MetaDataHub

This is a platform build by the company GrauData to search and find data by using specific MetaData. 

### MDH-Database
The MetaDataHub uses a PostgresSQL database to store documents with various Metadata-tags. This data can be requested.

## OpenSearch-MDH

### OpenSearch Node 
This Docker container contains one so called "OpenSearch Node". This node allows to systematically storage data by indexing it. Each data (JSON-document) gets an unique ID and belongs to a predefined Index.

### OpenSearch Dashboard
Next to the "OpenSearch Node" an additional dashboard as a administrative tool runs in a Docker container. This Dashboard has an interface to the "OpenSearch Node" Docker container and can be accessed via a Web-Browser.

### Application
The main application runs in a third Docker container called "Application". This container consists of two components. 

#### Data-Import
The "Data-Import" component functions as an import script to automatically import data from the MetaDataHub into the "OpenSearch Node" and keep this data up to date by employing a cronjob that runs regularly. Via a Python SDK and a GraphQL query various data can be requested from the MetaDataHub and then be uploaded into the OpenSearch Node that runs in the other Docker container. This is done by using a Python library called "opensearch-py". 

Note, that you can easily create your own GraphQL-Queries, if needed. For this purpose, just have a look on `src/application/res/import-script/graphql_queries.py`.

#### Web-Server
The "Web-Server" is the second component of the Application Docker container and builds the front-end interface between the user and the data stored in the "OpenSearch Node". The server runs via the Python framework "Flask". Additionally some JavaScript code is used to make the front-end dynamic. Via the Python library "opensearch-py" and "Flask" information about the data can be transferred to the Web-Server and then be displayed on a Web-Browser