This page is intended to help users use existing and define new dataset classes.

# Dataset class
Dataset class is a container of examples and fields. 

# Tabular dataset

# Hierarhical dataset

# Storing and loading datasets
We are using python [pickle](https://docs.python.org/3/library/pickle.html) module for storing and loading dataset.

Example of storing the dataset.
```
with open("dataset.pkl", "wb") as dataset_file:
        pickle.dump(dataset, dataset_file)
```

Example of loading the dataset.
```
with open("dataset.pkl", "rb") as dataset_file:
    loaded_dataset = pickle.load(dataset_file)
```

# Dataset examples
## Pauza_hr dataset