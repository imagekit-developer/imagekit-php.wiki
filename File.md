##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# ImageKit\Manage\File







## Methods

| Name | Description |
|------|-------------|
|[bulkAddTags](#filebulkaddtags)|Bulk Add Tags|
|[bulkDeleteByFileIds](#filebulkdeletebyfileids)|Delete Bulk Files by File ID API|
|[bulkRemoveAITags](#filebulkremoveaitags)|Bulk Remove AI Tags|
|[bulkRemoveTags](#filebulkremovetags)|Bulk Remove Tags|
|[copy](#filecopy)|Copy File API|
|[delete](#filedelete)|Delete File API|
|[deleteVersion](#filedeleteversion)|Delete File Version API|
|[getDetails](#filegetdetails)|Get Details Of file|
|[getFileVersions](#filegetfileversions)|Get All Versions Of file|
|[getVersionDetails](#filegetversiondetails)|Get Version Details Of file|
|[listFile](#filelistfile)|List File API|
|[move](#filemove)|Move File API|
|[rename](#filerename)|Rename File API|
|[restoreVersion](#filerestoreversion)|Restore File Version API|
|[updateDetails](#fileupdatedetails)|Update File Details|




### File::bulkAddTags

**Description**

```php
public static bulkAddTags (array $fileIds, array $tags, \GuzzleHttpWrapper $resource)
```

Bulk Add Tags



**Parameters**

* `(array) $fileIds`
* `(array) $tags`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::bulkDeleteByFileIds

**Description**

```php
public static bulkDeleteByFileIds ( $fileIds, \GuzzleHttpWrapper $resource)
```

Delete Bulk Files by File ID API



**Parameters**

* `() $fileIds`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::bulkRemoveAITags

**Description**

```php
public static bulkRemoveAITags (array $fileIds, array $AITags, \GuzzleHttpWrapper $resource)
```

Bulk Remove AI Tags



**Parameters**

* `(array) $fileIds`
* `(array) $AITags`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::bulkRemoveTags

**Description**

```php
public static bulkRemoveTags (array $fileIds, array $tags, \GuzzleHttpWrapper $resource)
```

Bulk Remove Tags



**Parameters**

* `(array) $fileIds`
* `(array) $tags`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::copy

**Description**

```php
public static copy ( $sourceFilePath,  $destinationPath,  $includeVersions, \GuzzleHttpWrapper $resource)
```

Copy File API



**Parameters**

* `() $sourceFilePath`
* `() $destinationPath`
* `() $includeVersions`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::delete

**Description**

```php
public static delete ( $fileId, \GuzzleHttpWrapper $resource)
```

Delete File API



**Parameters**

* `() $fileId`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::deleteVersion

**Description**

```php
public static deleteVersion ( $fileId,  $versionId, \GuzzleHttpWrapper $resource)
```

Delete File Version API



**Parameters**

* `() $fileId`
* `() $versionId`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::getDetails

**Description**

```php
public static getDetails (string $fileId, \GuzzleHttpWrapper $resource)
```

Get Details Of file



**Parameters**

* `(string) $fileId`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::getFileVersions

**Description**

```php
public static getFileVersions (string $fileId, \GuzzleHttpWrapper $resource)
```

Get All Versions Of file



**Parameters**

* `(string) $fileId`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::getVersionDetails

**Description**

```php
public static getVersionDetails (string $fileId, string $versionId, \GuzzleHttpWrapper $resource)
```

Get Version Details Of file



**Parameters**

* `(string) $fileId`
* `(string) $versionId`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::listFile

**Description**

```php
public static listFile (array $parameters, \GuzzleHttpWrapper $resource)
```

List File API



**Parameters**

* `(array) $parameters`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::move

**Description**

```php
public static move ( $sourceFilePath,  $destinationPath, \GuzzleHttpWrapper $resource)
```

Move File API



**Parameters**

* `() $sourceFilePath`
* `() $destinationPath`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::rename

**Description**

```php
public static rename ( $filePath,  $newFileName,  $purgeCache, \GuzzleHttpWrapper $resource)
```

Rename File API



**Parameters**

* `() $filePath`
* `() $newFileName`
* `() $purgeCache`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::restoreVersion

**Description**

```php
public static restoreVersion (\GuzzleHttpWrapper $resource)
```

Restore File Version API



**Parameters**

* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />


### File::updateDetails

**Description**

```php
public static updateDetails ( $fileId,  $updateData, \GuzzleHttpWrapper $resource)
```

Update File Details



**Parameters**

* `() $fileId`
* `() $updateData`
* `(\GuzzleHttpWrapper) $resource`

**Return Values**

`\Response`




<hr />

