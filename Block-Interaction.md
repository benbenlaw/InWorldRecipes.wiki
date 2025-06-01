This is a more advanced version of the rightclickonblocktransformitems/block recipes it is encouraged to use this version going forward

Example;

```js
{
  "type": "inworldrecipes:block_interaction",
  "click_type": "right",
  "target_block_state": {
    "Name": "minecraft:wheat",
    "Properties": {
      "age": "7"
    }
  },
  "held_item": {
    "item": "minecraft:diamond_sword"
  },
  "output_block_state": {
    "Name": "minecraft:wheat",
    "Properties": {
      "age": "3"
    }
  },
  "results": [
    {
      "item": {
        "count": 2,
        "id": "minecraft:acacia_log"
      }
    },
    {
      "item": {
        "count": 2,
        "id": "minecraft:diamond"
      }
    }
  ],
  "damage_held_item": true,
  "consume_held_item": false,
  "pop_items": false
}
```

"click_type": uses "right" or "left" to choose what interaction you want 