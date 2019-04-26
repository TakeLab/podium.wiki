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

### Initialization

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