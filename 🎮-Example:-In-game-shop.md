On this page, we will show you from A to Z how to create a personal player account with different information.

### 1. Connect to the server
First, make sure you have a MongoDB server running. We have previously explained everything about how to get started with MongoDB on [this page](https://github.com/Romitou/MongoSK/wiki/%F0%9F%9A%80-Get-started!).

First of all, we will get our server connection address. It will look like this: `mongodb://[username:password@]host1[:port1][,...hostN[:portN]][/[defaultauthdb][?options]]` ([official documentation](https://docs.mongodb.com/manual/reference/connection-string/)). For example, if you host the MongoDB server on the same machine as your server, it will look like: `mongodb://foo:bar@127.0.0.1`. If you are on Mongo Atlas, you will find it on your management panel.