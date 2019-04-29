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
Field class is located at [takepod.storage.field][https://github.com/FilipBolt/takepod/blob/master/takepod/storage/field.py] package. Class holds the preprocessing and numericalization logic for a single field of a dataset. Datasets should provide default fields getter method. Common Field usecases can be found later in this article.

### Initialization
All fields of the dataset should be defined beafore dataset construction (dataset should accept it as one of constructor parameters). First we will define all constructor parameters and then we are going to give a concrete example on how to initialize a dataset field.

Field class constructor accepts the following arguments.

| __Argument name__    | __Argument type__ | __Description__ |
|-------------|------------|------------|
| name        | string | Field name, used for referencing data in the dataset. |
| tokenizer   | string or callable, optional | The tokenizer that is to be used when preprocessing raw data (only if 'tokenize' is True). The user can provide his own tokenizer as a callable object or specify one of the premade tokenizers by a string. The available premade tokenizers are:
                - 'split' - default str.split()
                - 'spacy' - the spacy tokenizer, using the 'en' language model by default (unless the user provides a different 'language' parameter) |
| language    | string, optional |  |
| vocab       | [Vocab][https://github.com/FilipBolt/takepod/wiki/Vocabulary], optional |  |
| tokenize    | boolean, optional  |  |
| store_as_raw | boolean, optional |  |
| store_as_tokenized | boolean, optional |  |
| eager       | boolean, optional |  |
| custom_numericalize | callable, optional |  |
| is_target   | boolean, optional |  |
| fixed_length | int, optional |  |
| allow_missing_data | boolean, optional |  |

The following example represent code for defining fields for PauzaHR dataset. 
```
rating = Field(name="Rating", vocab=Vocab(specials=()), store_as_raw=True,
               is_target=True, tokenize=False)
text = Field(name="Text", vocab=Vocab(), tokenizer='split',
             language="hr", tokenize=True, store_as_raw=False,
             fixed_length=100)
```
Rating field is a target field which describes how to store labels. In PauzaHR dataset we have rating labels from 0 to 5 with increment of 0.5. In this case vocab was used to store all different labels. 

### Processing hooks

### Numericalization

# Common Field usecases

## Text field

## Numerical values field

## Categorical field

## Binary label field

## Categorical label field

## Regression label field

## Reference field

## Multilabel field

## Already tokenized field