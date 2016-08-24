# Generating lattices
The phone-loop model can be used to create lattices by running:
```
utils/create_lattices_db.sh setup.sh parallel_opts keys_file model_dir output_dir
```
The lattices are created by first generating the posteriors of the GMMs of the phone-loop model and then by using this posteriors to [HVite](http://www.ee.columbia.edu/ln/LabROSA/doc/HTKBook21/node249.html#SECTION041182000000000000000). Note that since we do not give any language model to HVite the best path from HTK lattices may differs from the best path computed with AMDTK (which uses either a unigram or a bigram language model over the units).