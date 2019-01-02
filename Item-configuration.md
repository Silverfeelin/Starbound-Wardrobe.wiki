The Wardrobe item configuration defines what items should be visible in the Wardrobe interface. Starbound lacks the API needed to dynamically load items from the item database, so this solution allows us to patch in any clothing that can be spawned.

* [`/wardrobe/wardrobe.config`](https://github.com/Silverfeelin/Starbound-Wardrobe/blob/master/wardrobe/wardrobe.config)

# Item files

The main method of supplying the Wardrobe with items is by patching in an item file into the Wardrobe item configuration. Item files should be uniquely named to avoid conflicts with other mods. The item file can be located anywhere, but the `wardrobe` folder is recommended to keep the item file separate from other assets.

**`/wardrobe/wardrobe.config.patch`**

```json5
[
  {
    "op": "add",
    "path": "/mod/-", // can also be 'vanilla' or 'custom'
    "value": "/wardrobe/itemFile.json"
  }
]
```

**`/wardrobe/itemFile.json`**

The format of this file is described in [[Item file format]].  
You should also check out [Silverfeelin/Starbound-WardrobeItemFetcher](https://github.com/Silverfeelin/Starbound-WardrobeItemFetcher). This tool can be used to create the item file from an assets folder, `pak` or `zip`.

## `vanilla`

The Wardrobe defines vanilla items present in the base game. You won't need to patch this.

## `mod`

Mods usually add their own clothing to this section to show up in the 'Mod' tab. This separates the clothing from the vanilla items, making it easier for users to find the right items.

## `custom`

The custom item section should define items that work without any mods. Generally these list custom items created through directives-based drawables, such as those created by the [Hatter](https://github.com/Silverfeelin/Starbound-Hatter) tool.

An example can be found in [`/wardrobe/custom_sample.json`](https://github.com/Silverfeelin/Starbound-Wardrobe/blob/master/wardrobe/custom_sample.json). Please note that this file is not loaded by the Wardrobe so the item will not show up in-game.

# Item providers

> Most clothing mods will not need an item provider because their clothing fits all species with normal body types. That said, these items will show up even on species that can't use such clothing.

A newer method of providing items to the Wardrobe is by supplying the Wardrobe with an item provider. This is a script that can run some code to determine what items should be made available to the Wardrobe. This is especially useful for species mods that have irregular body types.

The script runs from the context of a scripted interface, meaning you can access tables such as `player` and `world`.  
Items should be imported under the global variable `import`. The format is identical to that of an [item file](#item-files).

Just like item files, you should use a unique name for the item provider script, and it is highly recommended to put the script in the `wardrobe` folder.

**`/wardrobe/wardrobe.config.patch`**

```json5
[
  {
    "op": "add",
    "path": "/scripts/mod/-", // can also be 'vanilla' or 'custom'
    "value": "/wardrobe/itemProvider.lua"
  }
]
```

**`/wardrobe/itemProvider.lua`**

This provider simply makes the item file available to one species, and not to any other species. Other options include limiting items to gender or even known blueprints or techs. You could also loop over all items from the `root.assetJson` call and filter them.

```lua
if player.species() == "myspecies" then
  import = root.assetJson("/wardrobe/itemFile.json")
end
```