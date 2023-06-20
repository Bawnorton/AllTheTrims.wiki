# Whitelisting
### For Modpack Developers
#### All The Trims has a tag-driven whitelisting system built in to allow some customisation.

#### Config:
The `allthetrims.json` config file will have the option to ignore the whitelist, this is defaulted to `true`, however, if the modpack developer would like to instead use a whitelisting system where only certain items can be used as materials, set this to `false`. 

#### Data:
The items which are whitelisted will be defined in the whitelist tag located at [`data/allthetrims/tags/items/whitelist.json`](https://github.com/Benjamin-Norton/AllTheTrims/blob/main/src/main/resources/data/allthetrims/tags/items/whitelist.json).

The whitelist uses item ids, so to whitelist stone, for example, the tag should look like this:
```
{
  "replace": false,
  "values": [
    "minecraft:stone"
  ]
}
```

### Note:
This whitelist only covers trims added by All The Trims and will not prevent a user from trimming their armour with a vanilla material or a material that a mod has added to the trim materials.
