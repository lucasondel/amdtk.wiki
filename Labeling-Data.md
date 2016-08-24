Once a phone-loop model has been trained, it can be used to label new data by running:
```
utils/phone_loop_label.sh setup.sh parallel_opts keys_file model_in_dir output_dir
```
For each utterance specified in `keys_file`, we compute the best path using the viterbi algorithm. The output is stored in `output_dir/key.lab` in [HTK label file format](http://www.ee.columbia.edu/ln/LabROSA/doc/HTKBook21/node82.html).