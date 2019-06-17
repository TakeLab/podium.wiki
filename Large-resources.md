This page is intended to help users use classes that are inheriting or using LargeResource and SCPLargeResource class. Examples of such classes are concrete datasets and CroatianLemmatizer.

# Large Resource

## Why LargeResource? 
Large Resource class is used for downloading large resources across Podium library. Idea is that a resource should be downloaded when user tries to use the class that has a remote large resource and that it is downloaded only if it doesn't exists on local computer.
Location where resources are expected is defined by LargeResource.BASE_RESOURCE_DIR location. 

![LargeResource](https://user-images.githubusercontent.com/7013497/59599215-45e15900-90fe-11e9-9a82-f260a5242bc9.png)

## Example of setting up large resources location
User is expected to define his large resource location before he starts using large resource classes. Recommended location is at the beggining of the program main. Default location for large resources is project root location, but we recommend for user to use one location on a system so that resources are downloaded one time for multiple projects or a directory inside the project so that it doesn't contaminate project structure. 

Example of setting up large resource dir:  
``` 
LargeResource.BASE_RESOURCE_DIR = "downloaded_datasets" 
```  
Note:  don't forget to import LargeResource class.

## Creating class that uses or inherits LargeResource
There are two ways of creating classes that use LargeResource. First way is to inherit LargeResource and to give all parameters with call to super class, for example with following command ``` super(CroatianLemmatizer, self).__init__(**kwargs)```. Note that kwargs variable in previous command needs to have all parameters that LargeResource needs to download resource. 

In some cases we cannot inherit large resource. Example of such situation is when constructing a concrete dataset class. Base Dataset class expects fields and examples that can be given to the class only when we have data on local machine and therefore LargeResource needs to be called before Dataset constructor and before calling functions to extract examples. In simple words, requirements in concrete dataset classes are that call to the LargeResource constructor is at the beginning of the constructor and the call to Dataset constructor is at the end of class constructor.
Solution is to just call large resource (we don't need to keep it in instance variable).
Code example:
 
```
LargeResource(**{
            LargeResource.RESOURCE_NAME: PauzaHRDataset.NAME,
            LargeResource.ARCHIVE: PauzaHRDataset.ARCHIVE_TYPE,
            LargeResource.URI: PauzaHRDataset.URL})    
```

Additional note: as large resource classes have defined large resource parameters when adding class to podium it is preffered to define such values as class constants. 

# SCP Large Resource

## Why SCPLargeResource?
SCPLargeResource class is used to download resources by using sftp which may require for user to authenticate on download server. Resources are downloaded if the user t Example of SCPLargeResource classes is CroatianLemmatizer whose files are located on TakeLab djurdja server.

## Example of configuring SCPLargeResource class
Classes that use SCPLargeResource accept keyword arguments that are defined in attributes of SCPLargeResource class.

Explanation of all SCPLargeResource specific keyword arguments (other keyword arguments are inherited from LargeResource class):
* SCP_USER_KEY - username on download server
* SCP_PASS_KEY - remote host password or passphrase if used in private key
* SCP_PRIVATE_KEY - defines location for private key, on linux OS it can be optional if the key is in default location

Example of initializing CroatianLemmatizer hook: 
```
get_croatian_lemmatizer_hook(**{
                SCPDownloader.PASSWORD_KEY: "passphrase",
                SCPDownloader.PRIVATE_KEY_FILE_KEY: "ssh_file_location",
                SCPDownloader.USER_NAME_KEY: "username"})
```
Note: don't forget to import SCPDownloader, it is necessary for using keyword constants.
