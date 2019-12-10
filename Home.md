Welcome to the sixtracklib wiki!

[[Particle structure]]

## How to compile and run the tests
```
# We build the test
cd build
rm CMakeCache.txt
cmake .. -DSIXTRACKL_BUILD_EXAMPLES=ON -DSIXTRACKL_ENABLE_PROGRAMM_TESTS=ON 
make
# To have the python working:
cmake ..
cd ../python
pip install -e .
cd ../build

# Run tests
make test

# To regenerate the test-data
make testdata
```

## Installation cheat sheet:
[More info](https://www.evernote.com/shard/s626/sh/48483787-82a7-4c6a-a6fb-7103092dcdd1/03174b635fe345a0569326419caf9fe4)
```
# You will need a recent version on cmake and googletest (compiled and installed from source)

. ~/miniconda3/bin/activate 

git clone https://github.com/giadarol/pysixtrack
cd pysixtrack/
pip install -e .
cd ..

git clone https://github.com/giadarol/sixtracktools
cd sixtracktools
pip install -e .
cd ..

git clone https://github.com/giadarol/cobjects
cd cobjects
pip install -e .
cd ..

pip install cpymad

git clone https://github.com/pycomplete/NAFFlib
cd NAFFlib/NAFFlib/
make all
cd ..
pip install -e .
cd ..

git clone https://github.com/giadarol/sixtracklib
cd sixtracklib
mkdir build
cd build/
cmake ..
make
cmake .. # temporary workaround
cd ..
cd python
pip install -e .
cd ../../

```

The python scripts that generate the testdata are in ```sixtracklib/tests/testdata/generators```.

