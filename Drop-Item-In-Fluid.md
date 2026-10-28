**Drop Item In Fluid**

Dropping an item into a fluid converts in into a different one. Example below shows a Diamond dropped into water to create various drops. Additional customization fields shown below. Fluid can be set to "minecraft:air" to have items converted in world. "add_to_inventory" is optional and defaults to false when not present 

```js
{
  "type": "inworldrecipes:drop_item_in_fluid",
  "dropped_items": [
    {
        "count": 1,
        "item": "minecraft:emerald"

    },
    {
        "count": 1,
        "item": "minecraft:diamond"
    }
  ],

  "fluid": "minecraft:water",
  "consume_fluid": true,
  "results": [
    {
      "item": {
        "count": 2,
        "id": "minecraft:acacia_log"
      }
    },
    {
      "chance": 0.2,
      "item": {
        "count": 1,
        "id": "minecraft:acacia_sapling"
      }
    },
    {
      "chance": 0.1,
      "item": {
        "count": 1,
        "id": "minecraft:stick"
      }
    }
  ],
"add_to_inventory": true

}
```