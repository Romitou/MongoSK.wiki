First of all, MongoDB is a completely **document-based database**: a powerful way to easily and quickly save and retrieve your data. This database also offers a powerful architecture to support large volumes of data and traffic. MongoDB also provides many easy-to-use tools for developers (as demonstrated by this addon)! One of the biggest advantages of using MongoDB is that **you don't have to learn SQL**, the language required to manage data from databases like MariaDB.

Your documents will be presented in this form (in JSON):
```json
{
  "name": "Romitou",
  "coins": 480,
  "ranks": [
    {
      "id": 1,
      "name": "MongoSK developer"
    },
    {
      "id": 2,
      "name": "The most handsome"
    }
  ]
}
```