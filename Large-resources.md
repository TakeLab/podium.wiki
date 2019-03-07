This page is intended to help users use classes that are inheriting or using LargeResource and SCPLargeResource class. Examples of such classes are concrete datasets and CroatianLemmatizer.

# Large Resource

## Why LargeResource? 
Large Resource class is used for downloading large resources across Podium library. Idea is that a resource should be downloaded when user tries to use the class that has a remote large resource and that it is downloaded only if it doesn't exists on local computer.
Location where resources are expected is defined by LargeResource.BASE_RESOURCE_DIR location. 

## Example of setting up large resources location
User is expected to define his large resource location before he starts using large resource classes. Recommended location is at the beggining of the program main. Default location for large resources is project root location, but we recommend for user to use one location on a system so that resources are downloaded one time for multiple projects or a directory inside the project so that it doesn't contaminate project structure. 

Example of setting up large resource dir:  
``` 
LargeResource.BASE_RESOURCE_DIR = "downloaded_datasets" 
```  
Note:  don't forget to import LargeResource class.

## Creating class that uses or inherits LargeResource
//TODO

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
