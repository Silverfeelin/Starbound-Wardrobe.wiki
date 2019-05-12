Custom items, such as the ones created by the [Hatter](https://silverfeelin.github.io/Starbound-Hatter/), can be added to the Wardrobe by putting the item descriptors into a Wardrobe item file.

## Patch

`/wardrobe/wardrobe.config.patch`
```json5
[
  {
    "op": "add",
    "path": "/custom/-",
    "value": "/wardrobe/yourUniqueFile.json"
  }
]
```

## Item file

`/wardrobe/yourUniqueFile.json`
```json5
{
  "head":[
    {
      "name": "eyepatchhead",
      "parameters": {
        "icon": "head.png",
        "mask": "?submask=/items/armors/decorative/hats/eyepatch/mask.png",
        "shortdescription": "^orange;Custom Hat",
        "directives": "..."
      }
    }
  ],
  "chest":[],
  "legs":[],
  "back":[]
}
```

Supported item parameters can be found on the [[Item file format]] page.