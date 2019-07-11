This page is intended to help users use existing and define new dataset classes.

# Dataset class
Dataset class is a container for examples and fields. Each base Dataset class is defined as a list of Examples (instances, data rows) and Fields (modalities of data, columns). Every datastorage needs to be mapped to an instance stream.

# Tabular dataset
Tabular dataset is predefined Dataset subclass that is able to load most of standard single file datasets (csv, tsv, json). 

# Dataset indexing
The dataset can be indexed in multiple ways.

* **Indexing by integer** will return the example at that index.
```
example = dataset[1]
```

* **Indexing by slice** will return a copy of the dataset containing only examples indexed by the slice.
```
new_dataset = dataset[1:20:3]
```

* **Indexing by iterable** will return a copy of the dataset containing only examples indexed by indices in the iterable
```
indices_list = [1, 2, 10, 100]
new_dataset_1 = dataset[indices_list]

indices_array = numpy.array([1, 2, 3, 10])
new_dataset_2 = dataset[indices_array]

indices_iterable = range(1,10,2)
new_dataset_3 = dataset[indices_iterable]
```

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

# Dataset splits

# Iterating over data
To iterate over dataset user should use one of Iterator classes. Detail description on itertating over dataset is avaliable at [Wiki/Iterator](https://github.com/FilipBolt/takepod/wiki/Iterator).

# Adding new dataset
This chapter will give guidelines on how to add new dataset using podium library.
1. (optional) If the Dataset is in the unusual format and cannot be easly fitted to use defined basic datasets we recommend creating Dataloader class that would transform your dataset to nicer one, for example into a JSON file containing dataset examples.
2. Create your dataset class and inherit appropriate dataset from podium (Dataset, TabularDataset, HierarhicalDataset) 
In case of one file dataset which are in standard format (csv, tsv, json) user can use TabularDataset. If that is not the case or user has a multi-file dataset then the user needs to define his own dataset subclass which maps the data from disk into Examples.
3. Define fields, vocabs and default processing hooks and add them to method for obtaining default dataset fields.
4. If there exist default train/test or train/valid/test split add static method for obtaining splits in one tuple. 
We recommend studying dataset examples before defining new datasets.

# Dataset examples
## Pauza_hr dataset