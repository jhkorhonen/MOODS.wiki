## Building MOODS from git

For building MOODS-python directly from the git repository, you will have to make a link to `core/` under `python` (`core/` is shared by all (hypothetical) scripting language interfaces, so we don't keep it under `python/`):

```sh
cd python/
ln -s ../core/
# For `python setup.py sdist` to work as expected, also do:
cd scripts/
ln -s ../../example-data/
```


For building the C++ parts of MOODS from the github repository, you need [Swig](http://www.swig.org) in addition to your C++ compiler (tested with >=3.0.8). I find it generally convenient to build the extensions in place without doing `python setup.py install` is most convenient:

```sh
# in MOODS/python/ directory
swig -c++ -python -outdir MOODS/ core/scan.i
swig -c++ -python -outdir MOODS/ core/tools.i
swig -c++ -python -outdir MOODS/ core/parsers.i
python setup.py build_ext --inplace
```
