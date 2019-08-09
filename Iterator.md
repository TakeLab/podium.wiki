This page is intended to help users use iterator classes for iterating over dataset.

# Iterator
Class for iterating over the dataset in batches. In every iteration it returns tuple containing two elements - input and target data. Input data and target data are encoded into named tuples that maps field name to field values for every example in the batch.

Following code shows example of using an iterator for iterating over one epoch.
```
train_set, test_set = BasicSupervisedImdbDataset.get_train_test_dataset()
train_iter = Iterator(dataset=train_set, batch_size=100)

for x_batch, y_batch in iterator:
    print(x_batch, y_batch)
```

# BucketIterator

# HierarhicalDatasetIterator