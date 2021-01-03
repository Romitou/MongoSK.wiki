MongoDB is a document-oriented database. Its advantage is that you have the scalability and flexibility you want by choosing it as your database. This database has numerous drivers in a wide range of languages, greatly facilitating development on all platforms. As you can see, MongoSK uses [mongo-java-driver](https://github.com/mongodb/mongo-java-driver) in itself!

### Ok cool, but how do I get started?
You now have two options to start using MongoDB!

➡️ **You have your own machine.** Cool! That means you can host your data yourself for free on your machine. For that, you just have to download and install the [MongoDB Community Server](https://mongodb.com/try/download/community), and here we go!

➡️ **You wish to use a third party host.** No problem at all! This is only by personal experience and you are free to choose your host, but I personally recommend [MongoDB Atlas](https://cloud.mongodb.com/). Your cluster will be fully managed and you will have at your disposal a cluster management panel.

⚠️ **Please read more about security with MongoDB**. By default, no authentication is required because no external connection is possible. If you change the database listening options, make sure that the database is properly protected.

### I don't understand how your thing works!

As you know, this database is built on documents. The documents contain different fields of different types (text, number, date ...). These documents are contained in collections, which belong to databases. These databases belong to the server you will need to connect to. Yes, it sounds complicated, then look at this:

![](https://skript-mc.fr/forum/uploads/monthly_2020_09/1071575208_mongoschemaa.png.9c5e69614b8e3443c6520802c6ca8e5d.png)

And this is how the data is structured! Understanding is essential for the rest of the tutorial. If this is still not clear to you, do not hesitate to ask for help (find useful links in the footer).