# API DOCUMENTATION



## /get/lists
returns **all** available **lists**
### Request URL
```url
/get/lists
```


### Response
```json
{
  "header": {
    "status": 200
  },
  "results": [
    {
      "lang_2": "en",
      "lang_1": "de",
      "name": "Test",
      "id": 1
    }
  ]
}
```

## /get/words
returns all **words** related to a specific **language**
### Request URL
```url
/get/words?lang=_language_
```
Available languages
* de = German
* en = English
* es = Spanish

### Response
```json
{
  "header": {
    "lang": "de",
    "status": 200
  },
  "results": [
    {
      "id": 1,
      "word": "Wort"
    }
  ]
}
```

## /get/list
returns **vocabulary** for **specific list**
### Request URL
```url
/get/list?list=_id_list_
```
You can find the _id_list_ as _id_ in the response of _/get/lists_

### Response
```json
{
  "header": {
    "lang2": "en",
    "lang1": "de",
    "list": 1,
    "status": 200
  },
  "results": [
    {
      "lang2": "word",
      "lang1": "Wort"
    }
  ]
}
```