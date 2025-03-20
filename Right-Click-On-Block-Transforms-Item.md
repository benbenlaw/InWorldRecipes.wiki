**Right Click On Block Transforms Item**

Right clicking with an item converts the used item. Example JSON below shows right clicking a stone block with a diamond pickaxe to spawn various items cobblestone in the world. Additional customization fields shown below.

```js
{
  "type": "inworldrecipes:right_click_on_block_transforms_item",
  "held_item":
    {
      "item": "minecraft:diamond_pickaxe"
    }
  ,
  "target_block": [
    {
      "item": "minecraft:stone"
    }
  ],
  "damage_held_item": false,
  "consume_held_item": true,
  "destroy_target_block": true,
  "pop_item": true,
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
  ]
}
```