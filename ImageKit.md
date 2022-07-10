##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# ImageKit\ImageKit

Imagekit Class





## Methods

| Name | Description |
|------|-------------|
|[__construct](#imagekit__construct)|ImageKit Client Constructor|
|[bulkAddTags](#imagekitbulkaddtags)|Add tags to multiple files in a single request. The method accepts an array of fileIDs of the files and an
array of tags that have to be added to those files.|
|[bulkDeleteFiles](#imagekitbulkdeletefiles)|Delete multiple files. The method accepts an array of file IDs of the files that have to be deleted.|
|[bulkFileDeleteByIds](#imagekitbulkfiledeletebyids)|Delete multiple files. The method accepts an array of file IDs of the files that have to be deleted.|
|[bulkRemoveAITags](#imagekitbulkremoveaitags)|Remove AI tags from multiple files in a single request. The method accepts an array of fileIDs of the files and an array of tags that have to be removed to those files.|
|[bulkRemoveTags](#imagekitbulkremovetags)|Remove tags to multiple files in a single request. The method accepts an array of fileIDs of the files and an
array of tags that have to be removed to those files.|
|[copy](#imagekitcopy)|This will copy a file from one location to another. This method accepts an array of source file's path, destination path and boolean to include versions or not
folder path.|
|[copyFile](#imagekitcopyfile)|This will copy a file from one location to another. This method accepts an array of source file's path, destination path and boolean to include versions or not
folder path.|
|[copyFolder](#imagekitcopyfolder)|This will copy a folder from one location to another. This method accepts an array of source folder's path, destination path and boolean to include versions or not.|
|[createCustomMetadataField](#imagekitcreatecustommetadatafield)|Create custom metadata field using this API.|
|[createFolder](#imagekitcreatefolder)|This will create a new folder. This method accepts folder name and parent folder path in an array.|
|[deleteCustomMetadataField](#imagekitdeletecustommetadatafield)|Delete custom metadata field using this API.|
|[deleteFile](#imagekitdeletefile)|You can programmatically delete uploaded files in media library using delete file API.|
|[deleteFileVersion](#imagekitdeletefileversion)|You can programmatically delete uploaded file version in media library using delete file version API.|
|[deleteFolder](#imagekitdeletefolder)|This will delete the specified folder and all nested files & folders.|
|[getAuthenticationParameters](#imagekitgetauthenticationparameters)||
|[getBulkJobStatus](#imagekitgetbulkjobstatus)|This endpoint allows you to get the status of a bulk operation e.g. copy or move folder API.|
|[getCustomMetadataFields](#imagekitgetcustommetadatafields)|Get custom metadata field using this API.|
|[getDetails](#imagekitgetdetails)|Get the file details such as tags, customCoordinates, and isPrivate properties using get file detail API.|
|[getFileDetails](#imagekitgetfiledetails)|Get the file details such as tags, customCoordinates, and isPrivate properties using get file detail API.|
|[getFileMetaData](#imagekitgetfilemetadata)|Get image exif, pHash and other metadata for uploaded files in ImageKit.io media library using this API.|
|[getFileMetadataFromRemoteURL](#imagekitgetfilemetadatafromremoteurl)|Get image exif, pHash and other metadata for uploaded files in ImageKit.io powered remote URL using this API.|
|[getFileVersionDetails](#imagekitgetfileversiondetails)|Get the file version details such as tags, customCoordinates, and isPrivate properties using get file version details API.|
|[getFileVersions](#imagekitgetfileversions)|Get all the versions of a file using get file versions API.|
|[getMetaData](#imagekitgetmetadata)|Get image exif, pHash and other metadata for uploaded files in ImageKit.io media library using this API.|
|[getPurgeCacheStatus](#imagekitgetpurgecachestatus)|Get the status of submitted purge request.|
|[listFiles](#imagekitlistfiles)|This API can list all the uploaded files in your ImageKit.io media library.|
|[move](#imagekitmove)|This will move a file from one location to another. This method accepts an array containing source file's path and destination path
folder path.|
|[moveFile](#imagekitmovefile)|This will move a file from one location to another. This method accepts an array containing source file's path and destination path
folder path.|
|[moveFolder](#imagekitmovefolder)|This will move a folder from one location to another. This method accepts the source folder's path
and destination folder path in an array.|
|[pHashDistance](#imagekitphashdistance)|Using pHash to find similar or duplicate images
The hamming distance between two pHash values determines how similar or different the images are.|
|[purgeCache](#imagekitpurgecache)|This will purge CDN and ImageKit.io internal cache.|
|[purgeCacheApi](#imagekitpurgecacheapi)|This will purge CDN and ImageKit.io internal cache.|
|[purgeCacheStatus](#imagekitpurgecachestatus)|Get the status of submitted purge request.|
|[purgeFileCacheApi](#imagekitpurgefilecacheapi)|This will purge CDN and ImageKit.io internal cache.|
|[purgeFileCacheApiStatus](#imagekitpurgefilecacheapistatus)|Get the status of submitted purge request.|
|[rename](#imagekitrename)|This will rename a file. This method accepts the source file's path, new file name and an optional parameter
boolean to purge cache|
|[renameFile](#imagekitrenamefile)|This will rename a file. This method accepts the source file's path, new file name and an optional parameter
boolean to purge cache|
|[restoreFileVersion](#imagekitrestorefileversion)|This will Restore file version to a different version of a file. This method accepts the fileId and versionId|
|[updateCustomMetadataField](#imagekitupdatecustommetadatafield)|Update custom metadata field using this API.|
|[updateDetails](#imagekitupdatedetails)|Update file details such as tags and customCoordinates attribute using update file detail API.|
|[updateFileDetails](#imagekitupdatefiledetails)|Update file details such as tags and customCoordinates attribute using update file detail API.|
|[upload](#imagekitupload)|You can upload files to ImageKit.io media library from your server-side using private API key authentication.|
|[uploadFile](#imagekituploadfile)|You can upload files to ImageKit.io media library from your server-side using private API key authentication.|
|[uploadFiles](#imagekituploadfiles)|You can upload files to ImageKit.io media library from your server-side using private API key authentication.|
|[url](#imagekiturl)|You can add multiple origins in the same ImageKit.io account.|




### ImageKit::__construct

**Description**

```php
public __construct (string $publicKey, string $privateKey, string $urlEndpoint, string $transformationPosition)
```

ImageKit Client Constructor



**Parameters**

* `(string) $publicKey`
: The Public Key as obtained from the imagekit developer dashboard
* `(string) $privateKey`
: The Private Key as obtained from the imagekit developer dashboard
* `(string) $urlEndpoint`
: The URL Endpoint as obtained from the imagekit developer dashboard
* `(string) $transformationPosition`
: Default value is path that places the transformation string as a path
parameter in the URL. Can also be specified as query which adds the transformation string as the query parameter
tr in the URL. If you use src parameter to create the URL, then the transformation string is always added as
a query parameter.

**Return Values**

`void`




<hr />


### ImageKit::bulkAddTags

**Description**

```php
public bulkAddTags (array<int,string> $fileIds, array<int,string> $tags)
```

Add tags to multiple files in a single request. The method accepts an array of fileIDs of the files and an
array of tags that have to be added to those files.



**Parameters**

* `(array<int,string>) $fileIds`
* `(array<int,string>) $tags`

**Return Values**

`\Response`




<hr />


### ImageKit::bulkDeleteFiles

**Description**

```php
public bulkDeleteFiles ( $fileIds)
```

Delete multiple files. The method accepts an array of file IDs of the files that have to be deleted.



**Parameters**

* `() $fileIds`

**Return Values**

`\Response`




<hr />


### ImageKit::bulkFileDeleteByIds

**Description**

```php
public bulkFileDeleteByIds ( $options)
```

Delete multiple files. The method accepts an array of file IDs of the files that have to be deleted.



**Parameters**

* `() $options`

**Return Values**

`\Response`




<hr />


### ImageKit::bulkRemoveAITags

**Description**

```php
public bulkRemoveAITags (array<int,string> $fileIds, array<int,string> $AITags)
```

Remove AI tags from multiple files in a single request. The method accepts an array of fileIDs of the files and an array of tags that have to be removed to those files.



**Parameters**

* `(array<int,string>) $fileIds`
* `(array<int,string>) $AITags`

**Return Values**

`\Response`




<hr />


### ImageKit::bulkRemoveTags

**Description**

```php
public bulkRemoveTags (array<int,string> $fileIds, array<int,string> $tags)
```

Remove tags to multiple files in a single request. The method accepts an array of fileIDs of the files and an
array of tags that have to be removed to those files.



**Parameters**

* `(array<int,string>) $fileIds`
* `(array<int,string>) $tags`

**Return Values**

`\Response`




<hr />


### ImageKit::copy

**Description**

```php
public copy ( $parameter['sourceFilePath','destinationPath','includeFileVersions'])
```

This will copy a file from one location to another. This method accepts an array of source file's path, destination path and boolean to include versions or not
folder path.



**Parameters**

* `() $parameter['sourceFilePath','destinationPath','includeFileVersions']`

**Return Values**

`\Response`




<hr />


### ImageKit::copyFile

**Description**

```php
public copyFile ( $sourceFilePath,  $destinationPath,  $includeFileVersions)
```

This will copy a file from one location to another. This method accepts an array of source file's path, destination path and boolean to include versions or not
folder path.



**Parameters**

* `() $sourceFilePath`
* `() $destinationPath`
* `() $includeFileVersions`

**Return Values**

`\Response`




<hr />


### ImageKit::copyFolder

**Description**

```php
public copyFolder ( $parameter[$sourceFolderPath, $destinationPath, includeFileVersions])
```

This will copy a folder from one location to another. This method accepts an array of source folder's path, destination path and boolean to include versions or not.



**Parameters**

* `() $parameter[$sourceFolderPath, $destinationPath, includeFileVersions]`

**Return Values**

`\Response`




<hr />


### ImageKit::createCustomMetadataField

**Description**

```php
public createCustomMetadataField ( $parameter[$name,$label,$schema])
```

Create custom metadata field using this API.



**Parameters**

* `() $parameter[$name,$label,$schema]`

**Return Values**

`\Response`




<hr />


### ImageKit::createFolder

**Description**

```php
public createFolder ( $parameter[$folderName, $parentFolderPath])
```

This will create a new folder. This method accepts folder name and parent folder path in an array.



**Parameters**

* `() $parameter[$folderName, $parentFolderPath]`

**Return Values**

`\Response`




<hr />


### ImageKit::deleteCustomMetadataField

**Description**

```php
public deleteCustomMetadataField ( $id)
```

Delete custom metadata field using this API.



**Parameters**

* `() $id`

**Return Values**

`\Response`




<hr />


### ImageKit::deleteFile

**Description**

```php
public deleteFile ( $fileId)
```

You can programmatically delete uploaded files in media library using delete file API.



**Parameters**

* `() $fileId`

**Return Values**

`\Response`




<hr />


### ImageKit::deleteFileVersion

**Description**

```php
public deleteFileVersion ( $fileId,  $versionId)
```

You can programmatically delete uploaded file version in media library using delete file version API.



**Parameters**

* `() $fileId`
* `() $versionId`

**Return Values**

`\Response`




<hr />


### ImageKit::deleteFolder

**Description**

```php
public deleteFolder ( $folderPath)
```

This will delete the specified folder and all nested files & folders.

This method accepts the full path of the folder that is to be deleted.

**Parameters**

* `() $folderPath`

**Return Values**

`\Response`




<hr />


### ImageKit::getAuthenticationParameters

**Description**

```php
 getAuthenticationParameters (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### ImageKit::getBulkJobStatus

**Description**

```php
public getBulkJobStatus ( $jobId)
```

This endpoint allows you to get the status of a bulk operation e.g. copy or move folder API.



**Parameters**

* `() $jobId`

**Return Values**

`\Response`




<hr />


### ImageKit::getCustomMetadataFields

**Description**

```php
public getCustomMetadataFields ( $includeDeleted)
```

Get custom metadata field using this API.



**Parameters**

* `() $includeDeleted`

**Return Values**

`\Response`




<hr />


### ImageKit::getDetails

**Description**

```php
public getDetails (string $fileId)
```

Get the file details such as tags, customCoordinates, and isPrivate properties using get file detail API.



**Parameters**

* `(string) $fileId`

**Return Values**

`\Response`




<hr />


### ImageKit::getFileDetails

**Description**

```php
public getFileDetails (string $fileId)
```

Get the file details such as tags, customCoordinates, and isPrivate properties using get file detail API.



**Parameters**

* `(string) $fileId`

**Return Values**

`\Response`




<hr />


### ImageKit::getFileMetaData

**Description**

```php
public getFileMetaData (string $fileId)
```

Get image exif, pHash and other metadata for uploaded files in ImageKit.io media library using this API.



**Parameters**

* `(string) $fileId`
: The unique fileId of the uploaded file. fileId is returned in list files API and upload API

**Return Values**

`\Response`




<hr />


### ImageKit::getFileMetadataFromRemoteURL

**Description**

```php
public getFileMetadataFromRemoteURL ( $url)
```

Get image exif, pHash and other metadata for uploaded files in ImageKit.io powered remote URL using this API.



**Parameters**

* `() $url`

**Return Values**

`\Response`




<hr />


### ImageKit::getFileVersionDetails

**Description**

```php
public getFileVersionDetails (string $fileId, string $versionId)
```

Get the file version details such as tags, customCoordinates, and isPrivate properties using get file version details API.



**Parameters**

* `(string) $fileId`
* `(string) $versionId`

**Return Values**

`\Response`




<hr />


### ImageKit::getFileVersions

**Description**

```php
public getFileVersions (string $fileId)
```

Get all the versions of a file using get file versions API.



**Parameters**

* `(string) $fileId`

**Return Values**

`\Response`




<hr />


### ImageKit::getMetaData

**Description**

```php
public getMetaData (string $fileId)
```

Get image exif, pHash and other metadata for uploaded files in ImageKit.io media library using this API.



**Parameters**

* `(string) $fileId`
: The unique fileId of the uploaded file. fileId is returned in list files API and upload API

**Return Values**

`\Response`




<hr />


### ImageKit::getPurgeCacheStatus

**Description**

```php
public getPurgeCacheStatus ( $requestId)
```

Get the status of submitted purge request.



**Parameters**

* `() $requestId`

**Return Values**

`\Response`




<hr />


### ImageKit::listFiles

**Description**

```php
public listFiles (array $parameters)
```

This API can list all the uploaded files in your ImageKit.io media library.

For searching and filtering, you can use query parameters as described below.

**Parameters**

* `(array) $parameters`

**Return Values**

`\Response`




<hr />


### ImageKit::move

**Description**

```php
public move ( $parameter['sourceFilePath','destinationPath'])
```

This will move a file from one location to another. This method accepts an array containing source file's path and destination path
folder path.



**Parameters**

* `() $parameter['sourceFilePath','destinationPath']`

**Return Values**

`\Response`




<hr />


### ImageKit::moveFile

**Description**

```php
public moveFile ( $sourceFilePath,  $destinationPath,  $includeVersions)
```

This will move a file from one location to another. This method accepts an array containing source file's path and destination path
folder path.



**Parameters**

* `() $sourceFilePath`
* `() $destinationPath`
* `() $includeVersions`

**Return Values**

`\Response`




<hr />


### ImageKit::moveFolder

**Description**

```php
public moveFolder ( $parameter[$sourceFolderPath, $destinationPath])
```

This will move a folder from one location to another. This method accepts the source folder's path
and destination folder path in an array.



**Parameters**

* `() $parameter[$sourceFolderPath, $destinationPath]`

**Return Values**

`\Response`




<hr />


### ImageKit::pHashDistance

**Description**

```php
public pHashDistance (string $firstPHash, string $secondPHash)
```

Using pHash to find similar or duplicate images
The hamming distance between two pHash values determines how similar or different the images are.

The pHash value returned by ImageKit.io metadata API is a hexadecimal string of 64bit pHash. The distance
between two hash can be between 0 and 64. A lower distance means similar images. If the distance is 0,
that means two images are identical.

**Parameters**

* `(string) $firstPHash`
* `(string) $secondPHash`

**Return Values**

`int`




<hr />


### ImageKit::purgeCache

**Description**

```php
public purgeCache ( $options)
```

This will purge CDN and ImageKit.io internal cache.



**Parameters**

* `() $options`

**Return Values**

`\Response`




<hr />


### ImageKit::purgeCacheApi

**Description**

```php
public purgeCacheApi ( $options)
```

This will purge CDN and ImageKit.io internal cache.



**Parameters**

* `() $options`

**Return Values**

`\Response`




<hr />


### ImageKit::purgeCacheStatus

**Description**

```php
public purgeCacheStatus ( $requestId)
```

Get the status of submitted purge request.



**Parameters**

* `() $requestId`

**Return Values**

`\Response`




<hr />


### ImageKit::purgeFileCacheApi

**Description**

```php
public purgeFileCacheApi ( $options)
```

This will purge CDN and ImageKit.io internal cache.



**Parameters**

* `() $options`

**Return Values**

`\Response`




<hr />


### ImageKit::purgeFileCacheApiStatus

**Description**

```php
public purgeFileCacheApiStatus ( $requestId)
```

Get the status of submitted purge request.



**Parameters**

* `() $requestId`

**Return Values**

`\Response`




<hr />


### ImageKit::rename

**Description**

```php
public rename ( $parameter[$filePath, $newFileNamem, $purgeCache])
```

This will rename a file. This method accepts the source file's path, new file name and an optional parameter
boolean to purge cache



**Parameters**

* `() $parameter[$filePath, $newFileNamem, $purgeCache]`

**Return Values**

`\Response`




<hr />


### ImageKit::renameFile

**Description**

```php
public renameFile ( $filePath,  $newFileName,  $purgeCache)
```

This will rename a file. This method accepts the source file's path, new file name and an optional parameter
boolean to purge cache



**Parameters**

* `() $filePath`
* `() $newFileName`
* `() $purgeCache`

**Return Values**

`\Response`




<hr />


### ImageKit::restoreFileVersion

**Description**

```php
public restoreFileVersion ( $parameter[$fileId, $versionId])
```

This will Restore file version to a different version of a file. This method accepts the fileId and versionId



**Parameters**

* `() $parameter[$fileId, $versionId]`

**Return Values**

`\Response`




<hr />


### ImageKit::updateCustomMetadataField

**Description**

```php
public updateCustomMetadataField ( $id,  $parameter[$name,$label,$schema])
```

Update custom metadata field using this API.



**Parameters**

* `() $id`
* `() $parameter[$name,$label,$schema]`

**Return Values**

`\Response`




<hr />


### ImageKit::updateDetails

**Description**

```php
public updateDetails (string $fileId, array $updateData)
```

Update file details such as tags and customCoordinates attribute using update file detail API.



**Parameters**

* `(string) $fileId`
: The unique fileId of the uploaded file. fileId is returned in list files API and upload API
* `(array) $updateData`

**Return Values**

`\Response`




<hr />


### ImageKit::updateFileDetails

**Description**

```php
public updateFileDetails (string $fileId, array $updateData)
```

Update file details such as tags and customCoordinates attribute using update file detail API.



**Parameters**

* `(string) $fileId`
: The unique fileId of the uploaded file. fileId is returned in list files API and upload API
* `(array) $updateData`

**Return Values**

`\Response`




<hr />


### ImageKit::upload

**Description**

```php
public upload (array $options)
```

You can upload files to ImageKit.io media library from your server-side using private API key authentication.



**Parameters**

* `(array) $options`

**Return Values**

`object`




<hr />


### ImageKit::uploadFile

**Description**

```php
public uploadFile (array $options)
```

You can upload files to ImageKit.io media library from your server-side using private API key authentication.



**Parameters**

* `(array) $options`

**Return Values**

`\Response`




<hr />


### ImageKit::uploadFiles

**Description**

```php
public uploadFiles (array $options)
```

You can upload files to ImageKit.io media library from your server-side using private API key authentication.



**Parameters**

* `(array) $options`

**Return Values**

`\Response`




<hr />


### ImageKit::url

**Description**

```php
public url (array $options)
```

You can add multiple origins in the same ImageKit.io account.

URL endpoints allow you to configure which origins are accessible through your account and set their preference
order as well.

**Parameters**

* `(array) $options`

**Return Values**

`string`




<hr />

