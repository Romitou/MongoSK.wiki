⚠️ **Before you start connecting to a server**, it is very important to read the previous article : [MongoDB, what is that? 🍃](https://github.com/Romitou/MongoSK/wiki/MongoDB,-what-is-that%3F-%F0%9F%8D%83). This one will document you on the various ways to set up a MongoDB server and its knowledge how the data are structured and the general functioning.

As this add-on supports the connection to several Mongo servers, you will have to work with clients. They are all associated with a remote Mongo server, their role is to be the intermediary for all requests and data reception from the Mongo server.

### Create a new client
```applescript
connect to [the] mongo[db] [(server|host)] %string% (named|with name|as) %string%
create [a] [new] mongo[db] client to [(server|host)] %string% (named|with name|as) %string%
```
You will need to specify the connection address to the server as well as a name for your client. Here is some examples of syntaxes:
```applescript
create a new mongo client to server "mongodb://127.0.0.1" with name "my-client"
create a new mongo client to server "mongodb+srv://<username>:<password>@xxx.xxx.xxx.mongodb.net/<dbname>?retryWrites=true&w=majority" with name "my-client"
```
ℹ️ You can find more information on the formatting of the Mongo address in the [official documentation](https://docs.mongodb.com/manual/reference/connection-string/).

[wip]
