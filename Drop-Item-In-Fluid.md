**Drop Item In Fluid**

Dropping an item into a fluid converts in into a different one. Example below shows a Diamond dropped into water to create a Emerald. Additional customization fields shown below.

```js
{
  "type": "inworldrecipes:drop_item_in_fluid",
  "dropped_item":
    {
      "item": "minecraft:diamond"
    }
  ,
  "fluid": "minecraft:water",
  "consume_fluid": true,
  "result":
    {
      "id": "minecraft:emerald",
      "count": 1
    }

}
```