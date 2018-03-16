New dictionary data structure
-----------------------------
### Current format
The basic dictionary is too simplistic:

* It creates duplicates in lists when using simplified Chinese.
* The characters feature multiple times in lists if pronunciation differs.
* It provides 1:1 conversions between traditional and simplified, even when a simplified character takes the role of multiple traditional characters.
* The URIs are not semantic as they rely on search result ordering (which may even be subject to change).

### New format
The new format is a single hanzi dictionary (+ pinyin dictionaries and eventually an English-Chinese one):

````Clojure
{::word       "国"
 ::scripts    #{::simplified}
 ::variations {::traditional #{"國"}}
 ::uses       {"ɡuo2" #{"country"
                       "nation"
                       "China"}}}
````

In the new hanzi dictionary, each entry's key is a Chinese word or character. Its value is a single map taking the shape presented above, e.g. "国" might be a key and the above map would then be it's value.

* :scripts can contain :simplified, :traditional, and possibly other types in the future (e.g. :kanji og :hanja).
* The :traditional script :variations and possible :simplified variations are all listed directly in the entry when applicable.
* :usages contains a map from Pinyin keys to the sets of definitions.

The reason that the :script key exists rather than two separate dictionaries, is the insight that simplified/traditional characters are really just formalised variants and both sets should just be considered as two subsets of a larger hanzi set. Many words and characters are identical across the two scripts.

### New behaviour of simp/trad button
Since the opposing script's data is now no longer pre-loaded and since there is going to be several one-to-many or even many-to-many relationships in the new data structure, it is not possible to switch between scripts in the way that was done before. Perhaps the button should die completely? ~~It will, if it doesn't find a new purpose.~~ **It is still needed to switch between traditional/simplified classifiers, embedded hanzi and other parts of the dictionary entry. Not going away now.**

### Extensions to entries
External resources other than CC-CEDICT can be used to add new useful info when available.

#### Classifiers

````Clojure
{...
 ::classifiers {::traditional #{}
                ::simplified  #{}}
 ...}
````

Classifiers are retained, although possibly in a simplified form (no pinyin included).

#### Frequency

````Clojure
{...
 ::frequency {::word 0.22
              ::character 0.531}
 ...}
````

This shows normalised frequency scores for a word. The character score is only available for single characters and is relevant since it a character might be a frequent component of other words, while not necessarily being frequently (or ever) used as a word in itself.

The info could be used to display whether a word is in common use on a dictionary entry page (very useful for learners). A separate frequency list data structure could also be used to build /frequency/words and /frequency/characters endpoints.


Sound component chains
----------------------
The sound components of various characters can be traced back to a "sound radical" of sorts which may contain helpful information for learning the character. An example is 蔬 (as in "蔬菜") which is categorised with the grass radical up top and a sound component below. The sound component is 疏 (shū -- sparse, scanty), but _its_ sound component is 疋 (pǐ, shū) which is a pictogram and doesn't contain a sound component of its own. This could then be considered a "sound radical". These connections could easily be established from the makemeahanzi data set and precomputed and put into every character entry (perhaps displayed as a chain of sorts, e.g. 疏 <- 疋).

As a further help to learners, any matching Pinyin final or initial should be underlined or otherwise marked, e.g. for the chain described in the previous paragraph, every syllable would be underlined all the way back in the chain. One issue that this represents is when Pinyin has inconsistent representations of sounds, e.g. 悔 huì from mei3 from mu3. In this case, there needs to be a sort of rhyming dictionary mapping of Pinyin finals.

Don't confuse with
------------------
This could be implemented based on character decomposition and perhaps sorting by stroke count and/or frequency for the varying component. Maybe limited to 1-3 characters. This would require data for stroke counts and perhaps using stroke composition to approximate components that look alike.

Use ruby tags throughout project
--------------------------------
Pinyin usually always follows characters. The ruby tag is the standard for representing a phonetic representation of scripts like Chinese.

https://www.w3schools.com/tags/tag_ruby.asp

Special font for seal script
----------------------------
For character entries. Is it possible to selectively download single characters? (it is: https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/webfont-optimization) Or perhaps enable in setting which required referring to external source?

Didot font can be referenced from Google fonts: https://fonts.google.com/specimen/GFS+Didot

Use instaparse rather than regex for pinyin?
-------------------------------------------
Will need to look more into this. Might fix potential issues in the regexes, but introduce others.