After you have the server install & gremlin console up and running.

Titan Connection String
Run in gremlin console to connect to your graph in your local dynamo-db

`graph = TitanFactory.open("/path/to/dynamodb-titan-storage-backend/server/dynamodb-titan100-storage-backend-1.0.0-hadoop1/conf/gremlin-server/dynamodb-local.properties");`

In the connection string use "dynamodb-local.properties" to connect to the local dynamoDB
Or  "dynamodb.properties" to connect to your AWS dynamoDB