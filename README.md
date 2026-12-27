# The Steps of Humility and Pride

Bernard of Clairvaux. A Modern English Translation with Latin Source Texts.
Edited by Brian Junyor. Regula Benedicti Trust. RBT-002, version 1.2.

The English translation, notes and editorial matter are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Latin text
is in the public domain. Linked manuscript images remain subject to their
libraries’ terms. Included typefaces are distributed under the SIL Open Font
License; see their license files.

The approved bilingual model is in `book/`. `edition.json` holds the exact
version metadata; no edition text is edited in an export. The kit builds the
complete HTML, EPUB, plain text and TEI files.

```sh
python -m pip install lxml
python build-digital.py book dist --release --tei-schema /path/to/tei_all.rng
python check-digital.py book dist
java -jar /path/to/epubcheck.jar dist/steps-v1.2.epub
```

The official TEI All schema is maintained at
<https://tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng>.
To regenerate the cover image, install Pillow and run `python make-cover.py`.
The standalone HTML embeds fonts so it can be read offline. The EPUB leaves
reading typography and page colors to the reader’s app.
