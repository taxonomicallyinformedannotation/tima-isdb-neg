# tima-isdb-neg

In silico spectral library (ISDB) in negative ion mode for
[tima](https://github.com/taxonomicallyinformedannotation/tima), prepared from
<https://doi.org/10.5281/zenodo.5607185>. The positive mode library is in
[tima-isdb-pos](https://github.com/taxonomicallyinformedannotation/tima-isdb-pos).

`tima` downloads `wikidata_5607185_neg.rds` from the `main` branch, so the file
must keep its name. Using the prepared file saves more than one hour on a first
build.

The file (874 MB) is stored with Git LFS. To get it from a clone:

```sh
git lfs install
git lfs pull
```
