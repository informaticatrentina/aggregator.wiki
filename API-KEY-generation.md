In order to use the Aggregator, an app needs its own API KEY
The API KEY needs to be added in the Aggregator in the `apikey` collection.
This can be done in different ways

`$ mongoimport -d aggregator -c apikey --username user --password pass --jsonArray --file apikey.json`

`apikey.json` file content needs to be something like:

```json
{
  "key" : "ARandoMSTr1ng",
  "application" : "pianosalute", // application name
  "status" : 1,
  "created" : "1422633872" // a timestamp
}
```

or in Mongo shell (easier):

```
> use aggregator
> db.apikey.insert({"key" : "ARandoMSTr1ng", "application" : "pianosalute", "status" : 1, "created" : "1422633872" })
```

### Utilities

* random string generation

  `$ cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 16 | head -n 10`

* timestamp generation

  `$ date +%s`


