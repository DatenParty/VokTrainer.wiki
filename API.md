# API DOCUMENTATION



## /get/lists
returns **all** available **lists**
### Request URL
```url
/get/lists
```


### Example Response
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

### Example Response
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

### Example Response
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

## /add/word
adds **new word** to **dictionary**
### Request URL
```url
/add/word?lang1=_language_&word1=_word_&lang2=_language_&word2=_word_
```


### Example Response
```json
{
  "header": {
    "word1": "Polizei",
    "word2": "policía",
    "lang2": "es",
    "id_dictionary": 21,
    "lang1": "de",
    "status": 200
  }
}
```

## /add/list
creates **new list**
### Request URL
```url
/add/list?title=wiki&lang1=de&lang2=es
```


### Example Response
```json
{
  "header": {
    "list_id": 9,
    "lang2": "es",
    "lang1": "de",
    "title": "wiki",
    "status": 200
  }
}
```

## /add/content
fills list with vocabulary
### Request URL
```url
/add/content?list=_id_list_&words=15,9,...
```
_words_ parameter is one or multiple _id_dictionary_ seperated by commas

### Example Response
```json
{
  "header": {
    "added": [
      "15",
      "9",
      "8",
      "7"
    ],
    "status": 200
  }
}
```