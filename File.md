##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!
# ImageKit\Manage\File







## Methods

| Name | Description |
|------|-------------|
|[bulkAddTags](#filebulkaddtags)|Bulk Add Tags|
|[bulkDeleteByFileIds](#filebulkdeletebyfileids)|Delete Bulk Files by File ID API|
|[bulkRemoveTags](#filebulkremovetags)|Bulk Remove Tags|
|[copy](#filecopy)|Copy File API|
|[delete](#filedelete)|Delete File API|
|[getDetails](#filegetdetails)|Get Details Of file|
|[listFile](#filelistfile)|List File API|
|[move](#filemove)|Move File API|
|[rename](#filerename)|Rename File API|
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
public static copy ( $sourceFilePath,  $destinationPath, \GuzzleHttpWrapper $resource)
```

Copy File API



**Parameters**

* `() $sourceFilePath`
* `() $destinationPath`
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

