Custom items, such as the ones created by the [Hatter](https://silverfeelin.github.io/Starbound-Hatter/), can be added to the Wardrobe by putting the item descriptors into a Wardrobe item file. You can do this by creating a new mod.

## Metadata

* Make sure the Wardrobe is included.

`/_metadata`
```json5
{
  "author": "You",
  "name" : "MyCustomItems",
  "friendlyName" : "My custom items",
  "description": "Wardrobe custom items",
  "includes" : ["Wardrobe"]
}

```

## Patch

* Add your custom item file to the Wardrobe.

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

* Define your custom items.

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