1. First, look to [README.md](https://github.com/RaRe-Technologies/gensim-data/blob/master/README.md)
2. Download data, split if needed `cat data.gz | split -d -b 1950m > data.gz_`
3. Calculate md5 `md5sum *`
4. Implement `__init__.py` with `load_data` (and `Dataset` if needed).
5. Check that all works correctly
6. Make a release of new data.
7. Update `list.json` according to new data (don't forget to fill-up all fields)
8. Update `README.md` with `generate_table.py`

