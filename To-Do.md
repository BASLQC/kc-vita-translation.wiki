## Strategy: Primary Translation format is in XMLs

Our strategy should be to generate the game compatible XMLs, and then do away with the KC3 JSONs. This way, our future successors do not have to deal with any format conversion. For the non english translations, we should leave the untranslated Japanese text in there for future modders to complete.

We can accomplish this by conducting all the conversions as we are able for all the other languages as well as English, using the same IDs on our translate script. Once we complete all that KC3 can correspond with, we mothball the script, delete the JSONs, and leave the processed XMLs to stand alone.

## Non translation XMLs

These files have no need for translation as they are pure data.

* `Xml/debug` - Debug information perhaps from the flash game?
* `Xml/defines` - Battle production rate definition.

All folders and  files below are relative to `Xml/tables/master`.

### Folders

```
mst_map_bgm/
mst_mapcell/
mst_mapcellincentive/
mst_mapenemylevel/
mst_mapincentive/
mst_maproute/
mst_shipget/
```

### Files

```
mst_bgm_season.xml
mst_bgm.xml
mst_const.xml
mst_createship_change.xml
mst_createship_large_change.xml
mst_createship_large.xml
mst_createship.xml
mst_equip_category.xml
mst_equip_ship.xml
mst_equip.xml
mst_files.xml
mst_item_limit.xml
mst_item_package.xml
mst_item_shop.xml
mst_quest_slotitemchange.xml
mst_questcount_reset.xml
mst_questcount.xml
mst_radingrate.xml
mst_radingtype.xml
mst_rebellionpoint.xml
mst_ship_resources.xml
mst_shipgraph.xml
mst_shipgraphbattle.xml
mst_shipupgrade.xml
mst_slotitem_convert.xml
mst_slotitem_remodel_detail.xml
mst_slotitem_remodel.xml
mst_slotitemget2.xml
mst_stype_group.xml
```

## Untranslated Ship Quotes

For the most part these are Kai/Kai Ni with no translation needed. In order to obtain the ship info, we should probably turn Ship name + ID into a hash table, and find the ID related to the base ship name, and use the attributes from there.

The big exception is Iowa, which needs to be manually added in: probably because she was added to the Vita game before the browser.

### Manual Linking

147 Verniy <- 35 (sinfo only)
357 Iowa Kai <- 440
463 Iowa <- 440