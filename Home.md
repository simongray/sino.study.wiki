Welcome to the sino.study wiki!

# Architecture

## Internal libraries
The app makes use several internal libraries that will eventually be moved out into separate repositories after they have matured. The first one to will probably be sinostudy.pinyin.
 
### sinostudy.pinyin
Can match and convert between different kinds of Hanyu Pinyin.

### sinostudy.dictionary
The dictionary backend.

### sinostudy.rim
Various functions that are too abstract or too generally useful to put in more specialised libraries, i.e. they really should be a part of Clojure core. The name "rim" is play on "core".

# Design

## Logo
The logo should make use of the [middle dot](https://en.wikipedia.org/wiki/Chinese_punctuation) from Chinese punctuation.

> Chinese uses a middle dot to separate characters in non-Han personal names, such as Tibetan, Uyghur, etc. For example "Nur Bekri" ( نۇر بەكرى;), the name of a Chinese politician of Uyghur extraction is rendered as "努尔·白克力" . "Leonardo da Vinci" is often transcribed to Mandarin as: traditional Chinese: 李奧納多‧達‧文西; simplified Chinese: 列奥纳多‧达‧芬奇.

This is a fairly clever idea and makes for a nice logo and funny easter egg. It should probably be ````sino‧study```` and then some basic logo shape following, possibly with a variation in font weight and colour.

## Colour scheme
The colour scheme resembles a Chinese stamp. [Possible source of inspiration here](http://www.chinese-tools.com/tools/seal.html).
