# What is Field?
Each dataset can be imagined as a standardized matrix-based format where every row represents data instance and every column represents modality of data.
Example of one dataset is given below. 

| __Text__    | __Rating__ |
|-------------|------------|
| Although Lang’s version is more famous, Borzage’s work is not devoid... | 7 |
| There is indeed much to complain about this movie version of Molnar's mystical... | 8 |
| It helps immensely if one is familiar with the culture and time period in which this... | 9 |

Columns __Text__ and __Rating__ represent dataset fields. Dataset field represent __one modality__ of the __input data__.   When creating dataset we need to know how many different columns does each instance of the dataset have. We define each dataset by list of Fields. Each Field is also responsible for (pre, post)-__processing__ that one modality.

## Field class
Field class is located at [takepod.storage.field](https://github.com/FilipBolt/takepod/blob/master/takepod/storage/field.py) package. Class holds the preprocessing and numericalization logic for a single field of a dataset. Datasets should provide default fields getter method. Common Field usecases can be found later in this article.

### Initialization
All fields of the dataset should be defined beafore dataset construction (dataset should accept it as one of constructor parameters). First we will define all constructor parameters and then we are going to give a concrete example on how to initialize a dataset field.

Field class constructor accepts the following arguments.

| __Argument name__    | __Argument type__ | __Description__ |
|-------------|------------|------------|
| name        | string | Field name, used for referencing data in the dataset. |
| tokenizer   | string or callable, optional | The tokenizer that is to be used when preprocessing raw data (only if 'tokenize' is True). The user can provide his own tokenizer as a callable object or specify one of the premade tokenizers by a string. The available premade tokenizers are: __'split'__ default str.split(), __'spacy'__ the spacy tokenizer, using the 'en' language model by default (unless the user provides a different 'language' parameter) |
| language    | string, optional | The language argument for the tokenizer (if necessary, e. g. for spacy). Default is 'en'. |
| vocab       | [Vocab](https://github.com/FilipBolt/takepod/wiki/Vocabulary), optional | A vocab that this field will update after preprocessing and use to numericalize data. If None, the field won't use a vocab, in which case a custom numericalization function has to be given. Default is None. |
| tokenize    | boolean, optional  | Whether the data should be tokenized when being preprocessed. If True, the raw data will be run through the pretokenize hooks, tokenized using the tokenizer, run through the posttokenize hooks and then stored in the 'tokenized' part of the example tuple. If True, 'store_as_tokenized' must be False. |
| store_as_raw | boolean, optional | Whether to store untokenized preprocessed data. If True, the raw data will be run trough the provided pretokenize hooks and stored in the 'raw' part of the example tuple. If True, 'store_as_tokenized' must be False. |
| store_as_tokenized | boolean, optional | Whether to store the data as tokenized. If True, the raw data will be run through the provided posttokenize hooks and stored in the 'tokenized' part of the example tuple. If True, store_raw and tokenize must be False. |
| eager       | boolean, optional |  Whether to build the vocabulary online, each time the field preprocesses raw data. |
| custom_numericalize | callable, optional | The numericalization function that needs to be called to transform data to integers which can be vectorized, or in case of labels to transofrm to class label. If the field doesn't use a vocabulary this arguments needs to be provided. |
| is_target   | boolean, optional | Whether this field is a target variable. Affects iteration over batches. Default: False. |
| fixed_length | int, optional | To which length should the field be fixed. If it is not None every example in the field will be truncated or padded to given length. Default: None. |
| allow_missing_data | boolean, optional | Whether the field allows missing data. In the case 'allow_missing_data' is false and None is sent to be preprocessed, an ValueError will be raised. If 'allow_missing_data' is True, if a None is sent to be preprocessed, it will be stored and later numericalized properly. If the field is sequential the numericalization of a missing data field will be an empty numpy Array, else the numericalization will be a numpy Array containing a single np.Nan ([np.Nan]) Default: False |

The following example represent code for defining fields for PauzaHR dataset. 
```
rating = Field(name="Rating", vocab=Vocab(specials=()), store_as_raw=True,
               is_target=True, tokenize=False)
text = Field(name="Text", vocab=Vocab(), tokenizer='split',
             language="hr", tokenize=True, store_as_raw=False,
             fixed_length=100)
```
Rating field is a target field which describes how to store labels. In PauzaHR dataset we have rating labels from 0 to 5 with increment of 0.5. In this case vocab was used to store all different labels. Labels where then numericalized using vocab to values from 0 to 10. You can find more about numericalization in [numericalizaion](https://github.com/FilipBolt/takepod/wiki/Field#numericalization) paragraph.
Text field is used to store comments text, raw text is not stored and simple python split tokenizer is used to split comments into words. Field length is fixed to 100 tokens and for padding we use vocab default symbols.

Dataset classes should provide ``` get_default_fields ``` static methods for obtaining default fields. It is recommended when using datasets to use such methods and to change returned fields if neccessary.

### Processing hooks

### Numericalization

# Multioutput Field
Field that does pretokenization and tokenization once and passes it to its output fields. Output fields are any type of field. The output fields are used only for posttokenization processing (posttokenization hooks and vocab updating). Its main advantage is that it improves performance compared to copying data in multiple fields before preprocessing and tokenization. 
Typical usecase is when the user wants text and part-of-speech tagging. The preprocessing and tokenization are the same but the post tokenization processing is different. For text field it will be identity mapping and for PoS it would be result of some model tag prediction.
Second usecase is when the user wants word and character level tokenization in which case pretokenization and word level tokenization are shared but character level has a post processing hook that includes character level tokenizer.

Note: if you want some data source but different preprocessing and/or tokenization you shouldn't use multioutput field but rather give multiple fields to field factory to copy the data from source to given fields. 

![Multioutput field data processing](https://user-images.githubusercontent.com/7013497/59592748-f0eb1600-90f0-11e9-8132-c3201b7af4c7.png)

# Common Field usecases

## Text field

## Numerical values field

## Categorical field

## Binary label field

## Categorical label field

## Regression label field

## Reference field

## Multilabel field
User should use MultilabelField class that holds the logic for numericalization of multiple fields to multihot encoding. 

## Already tokenized field
User should use TokenizedField class that initializes field in a way that it stores the data in tokenized part and ignores raw part.