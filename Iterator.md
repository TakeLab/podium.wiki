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

User can obtain current iterator epoch and interation by following attributes
```
train_iter.epoch  # current epoch
train_iter.iterations  # current epoch iteration
```

# SingleBatchIterator
Iterator that creates one batch per epoch containing all examples in the dataset. This iterator can be used when the model requires the whole dataset. 


Example of obtaining data from the iterator
```
X, y = next(iter(SingleBatchIterator(train_set)))
```

# BucketIterator
Iterator htat uses a look ahead heuristic to create batch of examples in a way that minimazes the amount of neccessary padding.


# HierarhicalDatasetIterator
Iterator that knows how to iterate over Hierarchical dataset.