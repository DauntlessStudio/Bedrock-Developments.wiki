# Class: ClientBlocks

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ClientBlocks`**

## Implements

- [`IClientBlocks`](../wiki/IClientBlocks)

## Indexable

▪ [key: [`Identifier`](../wiki/API#identifier)]: [`IClientBlocksEntry`](../wiki/IClientBlocksEntry)

## Table of contents

### Constructors

- [constructor](../wiki/ClientBlocks#constructor)

### Properties

- [filePath](../wiki/ClientBlocks#filepath)

### Accessors

- [DirectoryPath](../wiki/ClientBlocks#directorypath)

### Methods

- [addBlock](../wiki/ClientBlocks#addblock)
- [replacer](../wiki/ClientBlocks#replacer)
- [serialize](../wiki/ClientBlocks#serialize)
- [toFile](../wiki/ClientBlocks#tofile)
- [createFilePath](../wiki/ClientBlocks#createfilepath)
- [createFromTemplate](../wiki/ClientBlocks#createfromtemplate)
- [deserialize](../wiki/ClientBlocks#deserialize)
- [fileWithAddedBlock](../wiki/ClientBlocks#filewithaddedblock)
- [fromFile](../wiki/ClientBlocks#fromfile)
- [fromPathOrTemplate](../wiki/ClientBlocks#frompathortemplate)

## Constructors

### constructor

• **new ClientBlocks**(`filepath`, `template`): [`ClientBlocks`](../wiki/ClientBlocks)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientBlocks`](../wiki/IClientBlocks) |

#### Returns

[`ClientBlocks`](../wiki/ClientBlocks)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/client/blocks.ts:48](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L48)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L23)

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

[ts/app/types/client/blocks.ts:44](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L44)

## Methods

### addBlock

▸ **addBlock**(`name`, `block`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | \`$\{string}:$\{string}\` |
| `block` | [`IClientBlocksEntry`](../wiki/IClientBlocksEntry) |

#### Returns

`void`

#### Defined in

[ts/app/types/client/blocks.ts:73](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L73)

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

[MinecraftDataType](../wiki/MinecraftDataType).[replacer](../wiki/MinecraftDataType#replacer)

#### Defined in

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L72)

___

### serialize

▸ **serialize**(): `string`

#### Returns

`string`

A string representation of this object.

**`Remarks`**

Serializes this object to a string.

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[serialize](../wiki/MinecraftDataType#serialize)

#### Defined in

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L63)

___

### toFile

▸ **toFile**(): [`File`](../wiki/API#file)

#### Returns

[`File`](../wiki/API#file)

A [File](../wiki/API#file) object with this MinecraftDataType's filepath, and this object serialized as the file contents.

**`Remarks`**

Creates a [File](../wiki/API#file) object from this MinecraftDataType.

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[toFile](../wiki/MinecraftDataType#tofile)

#### Defined in

[ts/app/types/client/blocks.ts:69](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L69)

___

### createFilePath

▸ **createFilePath**(): `string`

#### Returns

`string`

The filepath as a string.

**`Remarks`**

Creates a filepath for this object type from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFilePath](../wiki/MinecraftDataType#createfilepath)

#### Defined in

[ts/app/types/client/blocks.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L55)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientBlocks`](../wiki/ClientBlocks)

#### Returns

[`ClientBlocks`](../wiki/ClientBlocks)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/client/blocks.ts:59](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L59)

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
| `filepath` | `string` | The filepath the MinecraftDataType can be written to with [toFile](../wiki/MinecraftDataType#tofile). |
| `json` | `string` | The source string this should be deserialized from. |

#### Returns

`T`

An instance of the MinecraftDataType child provided.

**`Remarks`**

Creates an instace of a MinecraftDataType child from a source string, used in [fromFile](../wiki/MinecraftDataType#fromfile).

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[deserialize](../wiki/MinecraftDataType#deserialize)

#### Defined in

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L83)

___

### fileWithAddedBlock

▸ **fileWithAddedBlock**(`name`, `block`): [`File`](../wiki/API#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | \`$\{string}:$\{string}\` |
| `block` | [`IClientBlocksEntry`](../wiki/IClientBlocksEntry) |

#### Returns

[`File`](../wiki/API#file)

#### Defined in

[ts/app/types/client/blocks.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/blocks.ts#L63)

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
| `file` | [`File`](../wiki/API#file) | The [File](../wiki/API#file) object used to deserialize into this object. |

#### Returns

`T`

An instance of the MinecraftDataType child provided.

**`Remarks`**

Crates an instance of a MinecraftDataTypeChild from a [File](../wiki/API#file).

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[fromFile](../wiki/MinecraftDataType#fromfile)

#### Defined in

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L108)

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

The deserialized file as a child of MinecraftDataType, or this object's [createFromTemplate](../wiki/MinecraftDataType#createfromtemplate) default if the file doesn't exist.

**`Remarks`**

Creates a MinecraftDataType object from a filepath, or a template if that filepath doesn't exist.

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[fromPathOrTemplate](../wiki/MinecraftDataType#frompathortemplate)

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L118)
