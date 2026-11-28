# GameMaster language packs

Word data downloaded on demand by the GameMaster app (game: Proximity). Each release holds one pack per language:

- `<lang>.json`: metadata and the word list (frequency-sorted)
- `<lang>.bin`: int8 word vectors, `dims` values per word

Built from the fastText Common Crawl vectors (`cc.<lang>.300`). The build keeps the most frequent lowercase words (up to 500k), unit-normalizes and mean-centers them, applies PCA (300 → 150 dims) and quantizes each vector to int8.

## License and attribution

These files are derived from the [fastText word vectors](https://fasttext.cc/docs/en/crawl-vectors.html) by Facebook AI Research, licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The derived data in this repository is shared under the same license.

> E. Grave, P. Bojanowski, P. Gupta, A. Joulin, T. Mikolov, *Learning Word Vectors for 157 Languages*, LREC 2018.
