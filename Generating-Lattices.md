# Generating Lattices
The phone-loop model can be used to create lattices by running:
```
utils/create_lattices_db.sh setup.sh parallel_opts keys_file model_dir output_dir
```
The lattices are created by first generating the posteriors of the GMMs of the phone-loop model and then by using this posteriors to [HVite](http://www.ee.columbia.edu/ln/LabROSA/doc/HTKBook21/node249.html#SECTION041182000000000000000). Note that since we do not give any language model to HVite the best path from HTK lattices may differs from the best path computed with AMDTK (which uses either a unigram or a bigram language model over the units). Lattice generation parameters should be define in the `setup.sh` file:
```
 beam_thresh=0.0
 penalty=-1
 gscale=1
 latt_count_order=3
 sfx="bt${beam_thresh}_p${penalty}_gs${gscale}"
 conf_latt_dir="${root}/${model_type}/conf_lattices"
```
