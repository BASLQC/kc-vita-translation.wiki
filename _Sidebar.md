[[http://imgur.com/yjcLJum.png|alt="BA Logo"|height=200px|width=200px]]

[**Bibliotheca Anonoma**](https://github.com/bibanon/bibanon/wiki) [Software Liquidation Commission](https://github.com/baslqc/)

Kancolle Vita Translation
=========================

* [[Home]]
* [[To Do]]
* [[Repositories]]
* [[Compilation Process]]
  * [[JSON Structure]]
  * [[KC3 Autogenerator]]
* [[Installation Process]] - How to get the translation files on your Vita and in the Kancolle game.
* [[Non Translation XMLs]] - No translation necessary for these, just stats.
* [[Graphical Assets]] - Images, UI, etc.
* [[Glossary]] - Dictionary for Localizations

## How To Translate

You will need commit access to our repository to contribute directly. But if you don't, you can [fork our repository](https://help.github.com/articles/fork-a-repo/), then [submit a pull request.](https://help.github.com/articles/about-pull-requests/)

* [Adding Files](https://help.github.com/articles/adding-a-file-to-a-repository/)
* [Editing Files](https://help.github.com/articles/editing-files-in-your-repository/)

## Match with KC3

Matching with KC3 is done to make use of their existing multilanguage translations. Some differences have to be mitigated.

* (Done) [[Ships|mst_ship]] `mst_ship.xml`
* (Done) [[Equipment|mst_slotitem]] `mst_slotitem.xml` 
* (Done) [[Enemy Ship Types|mst_stype]] `mst_stype.xml`
* (Done) [[Quotes|mst_shiptext]] `mst_shiptext.xml`
* [[Quests|mst_quest]] `mst_quest.xml`

## Translate

* [[Map Names|mst_maparea]] `mst_maparea.xml`
  * [[Map Stages|mst_mapinfo]] `mst_mapinfo.xml`
* [[Expeditions|mst_mission2]] `mst_mission2.xml`
* [[Store Items|mst_payitem]] `mst_payitem.xml`
  * [[Store Item Descriptions|mst_payitemtext]] `mst_payitemtext.xml`
* [[Ship Classes|mst_ship_class]] `mst_ship_class.xml`
* [[Equipment Descriptions|mst_slotitemtext]] `mst_slotitemtext.xml`
* [[Consumable Items|mst_useitem]] `mst_useitem.xml`
* [[Consumable Item Descriptions|mst_useitemtext]] `mst_useitemtext.xml`
* [[Map Enemies|mst_mapenemy]] `mst_mapenemy/` (folder)
* [[Equipment Types|mst_slotitem_equiptype]] `mst_slotitem_equiptype.xml`

## Non-essential Translations

* [[BGM Names (Jukebox)|mst_bgm_jukebox]] `mst_bgm_jukebox.xml`
* [[BGM Names|mst_bgm]] `mst_bgm.xml`
* [[Furniture|mst_furniture]] `mst_furniture.xml`
* [[Furniture Descriptions|mst_furnituretext]] `mst_furnituretext.xml`