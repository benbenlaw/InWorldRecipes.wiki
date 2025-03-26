**Drop Item In Fluid Converts Fluid**

Drop an item into a fluid source to covert it into a different one. Example below shoulds a Gold Ingot dropped into Water to create Lava. Destory items destroys the items


```js
{
  "type": "inworldrecipes:drop_item_in_fluid_converts_fluid",
  "dropped_item":
    {
      "item": "minecraft:gold_ingot",
      "count": 9
    }
  ,
  "fluid": "minecraft:water",
  "new_fluid": "minecraft:lava"
  "destroy_items": true
}
```