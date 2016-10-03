`mst_shiptext.xml` has been fully translated. This was done by matching each ship's quote to the ship name. For the most part, in Kancolle Vita the Kai editions say the exact same thing, but there are some exceptions that we have accounted for below:

* `mst_shiptext.xml` (Done) - Ship description and get message. The items are sorted by ship ID. `Quotes.json` has message ID `1` as get message and `25` as ship info.
  * `dict['mst_shiptext_data']['mst_shiptext'][0]['Id']` - The IDs from `ships.json` from KC3 can be used toward this: the ship names in Unicode can be used as dict keys, and regex replace.

## Manually Matched Ship Quotes

For the most part these are Kai/Kai Ni with no translation needed. In order to obtain the ship info, we should probably turn Ship name + ID into a hash table, and find the ID related to the base ship name, and use the attributes from there.

The big exception is Iowa, which needs to be manually added in: probably because she was added to the Vita game before the browser.

### Manual Linking

* 147 Verniy <- 35 (sinfo only)  
* 357 Iowa Kai <- 440  
* 463 Iowa <- 440  