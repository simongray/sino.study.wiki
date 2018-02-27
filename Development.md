New dictionary data structure
-----------------------------

### Current format
The basic dictionary is too simplistic:

* creates duplicates in lists when using simplified Chinese
* characters feature multiple times in lists if pronunciation differs
* provides 1:1 conversions between traditional and simplified, even when a simplified character takes the role of multiple traditional characters
* the URIs are not semantic as they rely on search result ordering (which may even be subject to change)

### New format
The new format is a single hanzi dictionary (+ pinyin dictionaries and eventually an English-Chinese one):

´´´´Clojure
{:script :simplified
 :variations {:simplified []  ; not actually set if N/A
              :traditional [國]}
 :usages {"ɡuo2" #{"country"
                   "nation"
                   "China"}}}
´´´´

In the new hanzi dictionary, each entry's key is a Chinese word or character. Its value is a single map taking the shape presented above, e.g. "国" might be a key and the above map would then be it's value.

The :script can be either :simplified, :traditional or :both.

The :traditional script :variations and possible :simplified variations are all listed directly in the entry.

The :usages maps the set of definitions to a Pinyin key. 