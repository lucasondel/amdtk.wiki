# Content
* [Creating a Standard Unit-Loop Model](https://github.com/iondel/amdtk/wiki/How-To-Use#creating-a-standard-unit-loop-model)

## Standard Phone-Loop Model

The standard model used by AMDTK for discovering acoustic unit is a Bayesian phone-loop model. We abuse the notation and refer to phone as "unit" though there is no guarantee that the model will learn an exact mapping unit to phone. Each unit is represented by a left-to-right HMM and is embedded into a loop structure. The phone-loop model represent a truncated Dirichlet Process (DP) where the atoms are the priors over the HMM representing the units. Each Gaussian component has a normal Gamma-Prior, mixture weights have a Dirichlet prior. The weights of the mixture of unit, sampled from the DP, can be seen as a unigram language model over the unit. Henceforth, we should refer to this standard unit-loop model as the **unigram AUD model** where AUD stands for Acoustic Unit Discovery. For more details about this model please see: <http://www.sciencedirect.com/science/article/pii/S1877050916300473>. Please note that differing from the paper, the model has no prior over the unit-HMM transition probabilities as we found experimentally that learning the transitions is time consuming and does not improve the accuracy of the model.

### Creating the model

To create a unigram AUD model you can run for instance:
```
utils/phone_loop_create.sh setup.sh keys_file output_directory 
```
