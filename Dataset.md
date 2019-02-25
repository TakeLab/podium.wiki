This page is intended to help users use existing and define new dataset classes.




# Storing and loading datasets

```
with open("dataset.pkl", "wb") as f:
        pickle.dump(train_set, f)
```

```
with open("dataset.pkl", "rb") as f:
    loaded_train_set = pickle.load(f)
```