# Class: ClientBlocks

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/api/MinecraftDataType.md)

  ↳ **`ClientBlocks`**

## Implements

- [`IClientBlocks`](../wiki/api/IClientBlocks.md)

## Indexable

▪ [key: [`Identifier`](../wiki/api/Home.md#identifier)]: [`IClientBlocksEntry`](../wiki/api/IClientBlocksEntry.md)

## Table of contents

### Constructors

- [constructor](../wiki/api/ClientBlocks.md#constructor)

### Properties

- [filePath](../wiki/api/ClientBlocks.md#filepath)

### Accessors

- [DirectoryPath](../wiki/api/ClientBlocks.md#directorypath)

### Methods

- [addBlock](../wiki/api/ClientBlocks.md#addblock)
- [replacer](../wiki/api/ClientBlocks.md#replacer)
- [serialize](../wiki/api/ClientBlocks.md#serialize)
- [toFile](../wiki/api/ClientBlocks.md#tofile)
- [createFilePath](../wiki/api/ClientBlocks.md#createfilepath)
- [createFromTemplate](../wiki/api/ClientBlocks.md#createfromtemplate)
- [deserialize](../wiki/api/ClientBlocks.md#deserialize)
- [fileWithAddedBlock](../wiki/api/ClientBlocks.md#filewithaddedblock)
- [fromFile](../wiki/api/ClientBlocks.md#fromfile)
- [fromPathOrTemplate](../wiki/api/ClientBlocks.md#frompathortemplate)

## Constructors

### constructor

• **new ClientBlocks**(`filepath`, `template`): [`ClientBlocks`](../wiki/api/ClientBlocks.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientBlocks`](../wiki/api/IClientBlocks.md) |

#### Returns

[`ClientBlocks`](../wiki/api/ClientBlocks.md)

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[constructor](../wiki/api/MinecraftDataType.md#constructor)

#### Defined in

[ts/app/types/client/blocks.ts:48](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L48)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[filePath](../wiki/api/MinecraftDataType.md#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L23)

## Accessors

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

**`Remarks`**

The directory where this type of file is kept.

#### Overrides

MinecraftDataType.DirectoryPath

#### Defined in

[ts/app/types/client/blocks.ts:44](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L44)

## Methods

### addBlock

▸ **addBlock**(`name`, `block`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | \`$\{string}:$\{string}\` |
| `block` | [`IClientBlocksEntry`](../wiki/api/IClientBlocksEntry.md) |

#### Returns

`void`

#### Defined in

[ts/app/types/client/blocks.ts:73](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L73)

___

### replacer

▸ **replacer**(`key`, `value`): `any`

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `any` |

#### Returns

`any`

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[replacer](../wiki/api/MinecraftDataType.md#replacer)

#### Defined in

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L72)

___

### serialize

▸ **serialize**(): `string`

#### Returns

`string`

A string representation of this object.

**`Remarks`**

Serializes this object to a string.

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[serialize](../wiki/api/MinecraftDataType.md#serialize)

#### Defined in

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L63)

___

### toFile

▸ **toFile**(): [`File`](../wiki/api/Home.md#file)

#### Returns

[`File`](../wiki/api/Home.md#file)

A [File](../wiki/api/Home.md#file) object with this MinecraftDataType's filepath, and this object serialized as the file contents.

**`Remarks`**

Creates a [File](../wiki/api/Home.md#file) object from this MinecraftDataType.

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[toFile](../wiki/api/MinecraftDataType.md#tofile)

#### Defined in

[ts/app/types/client/blocks.ts:69](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L69)

___

### createFilePath

▸ **createFilePath**(): `string`

#### Returns

`string`

The filepath as a string.

**`Remarks`**

Creates a filepath for this object type from a [NameData](../wiki/api/NameData.md).

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[createFilePath](../wiki/api/MinecraftDataType.md#createfilepath)

#### Defined in

[ts/app/types/client/blocks.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L55)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientBlocks`](../wiki/api/ClientBlocks.md)

#### Returns

[`ClientBlocks`](../wiki/api/ClientBlocks.md)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/api/NameData.md).

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[createFromTemplate](../wiki/api/MinecraftDataType.md#createfromtemplate)

#### Defined in

[ts/app/types/client/blocks.ts:59](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L59)

___

### deserialize

▸ **deserialize**\<`T`\>(`create`, `filepath`, `json`): `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `create` | (`filePath`: `string`, `template`: `any`) => `T` | The child of MinecraftDataType to create. |
| `filepath` | `string` | The filepath the MinecraftDataType can be written to with [toFile](../wiki/api/MinecraftDataType.md#tofile). |
| `json` | `string` | The source string this should be deserialized from. |

#### Returns

`T`

An instance of the MinecraftDataType child provided.

**`Remarks`**

Creates an instace of a MinecraftDataType child from a source string, used in [fromFile](../wiki/api/MinecraftDataType.md#fromfile).

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[deserialize](../wiki/api/MinecraftDataType.md#deserialize)

#### Defined in

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L83)

___

### fileWithAddedBlock

▸ **fileWithAddedBlock**(`name`, `block`): [`File`](../wiki/api/Home.md#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | \`$\{string}:$\{string}\` |
| `block` | [`IClientBlocksEntry`](../wiki/api/IClientBlocksEntry.md) |

#### Returns

[`File`](../wiki/api/Home.md#file)

#### Defined in

[ts/app/types/client/blocks.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/blocks.ts#L63)

___

### fromFile

▸ **fromFile**\<`T`\>(`create`, `file`): `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `create` | (`filePath`: `string`, `template`: `any`) => `T` | The child of MinecraftDataType to create. |
| `file` | [`File`](../wiki/api/Home.md#file) | The [File](../wiki/api/Home.md#file) object used to deserialize into this object. |

#### Returns

`T`

An instance of the MinecraftDataType child provided.

**`Remarks`**

Crates an instance of a MinecraftDataTypeChild from a [File](../wiki/api/Home.md#file).

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[fromFile](../wiki/api/MinecraftDataType.md#fromfile)

#### Defined in

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L108)

___

### fromPathOrTemplate

▸ **fromPathOrTemplate**\<`T`\>(`create`, `path`): `T`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `create` | (`filePath`: `string`, `template`: `any`) => `T` | The child of MinecraftDataType to create. |
| `path` | `string` | The filepath to create the object from. |

#### Returns

`T`

The deserialized file as a child of MinecraftDataType, or this object's [createFromTemplate](../wiki/api/MinecraftDataType.md#createfromtemplate) default if the file doesn't exist.

**`Remarks`**

Creates a MinecraftDataType object from a filepath, or a template if that filepath doesn't exist.

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[fromPathOrTemplate](../wiki/api/MinecraftDataType.md#frompathortemplate)

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L118)
