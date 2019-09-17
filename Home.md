![Takelab logo](https://user-images.githubusercontent.com/7013497/59593633-95218c80-90f2-11e9-8150-34ec11b8b565.png)
Welcome to TakeLab Podium - Python machine learning library that helps users to accelerate use of natural language processing models.

This wiki is the main source of documentation for developers working with (or contributing to) the [TakeLab Podium](https://github.com/FilipBolt/takepod) project.

Podium goal is described in next figure.  

![Podium goal](https://user-images.githubusercontent.com/7013497/59594490-36f5a900-90f4-11e9-8179-811020da571f.png)

# Data
Data part of podium starts with [Dataset](https://github.com/FilipBolt/takepod/wiki/Dataset) definition which is composed by using Examples and [Fields](https://github.com/FilipBolt/takepod/wiki/Field).

Every Field can have it's own vocabulary about which you can find more [here](https://github.com/FilipBolt/takepod/wiki/Vocabulary).

Iteration through dataset is defined by [Iterators](https://github.com/FilipBolt/takepod/wiki/Iterator).

# Preprocessing

Preprocessing utilities are defined as part of the [preproc](https://github.com/FilipBolt/takepod/tree/master/takepod/preproc) submodule. Here, one can find some typical natural language processing utilities:
* tokenizers -- divide a single string into a list of tokens, 
* stop words lists -- words that are typically omitted when building NLP models
* [lemmatizers](https://github.com/FilipBolt/takepod/tree/master/takepod/preproc/lemmatizer) -- procedures to determine canonical form of word
* [stemmers](https://github.com/FilipBolt/takepod/tree/master/takepod/preproc/stemmer) -- procedures to determine the root of a word

Typically, preprocessing is defined as hooks, which are executed when data is loaded, either as pretokenize and posttokenize steps. Hooks are attached to [Fields](https://github.com/FilipBolt/takepod/wiki/Field). 

# Models

Models simply output from input. Thus far, we have focused on Supervised models, which are defined through two methods: ```fit``` and ```predict```, similarly to [scikit-learn](https://github.com/scikit-learn/scikit-learn). Models implementing the `AbstractFrameworkModel` should define how to save and load (weights and parameters), so they can be fine-tuning with additional training or simply used out of the box.  

# Hyperparameter optimization

# Validation and statistical tests

# Utilities
* [Large resource](https://github.com/FilipBolt/takepod/wiki/Large-resources) - if you need to use or make a class that downloads a large resource from a server to takepod resources folder 
* [Logging](https://github.com/FilipBolt/takepod/wiki/Logging) - if you need good logging from podium modules