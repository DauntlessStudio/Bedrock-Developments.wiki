# Class: MinecraftDataType

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- **`MinecraftDataType`**

  ↳ [`ClientAnimation`](../wiki/ClientAnimation)

  ↳ [`ClientAnimationController`](../wiki/ClientAnimationController)

  ↳ [`ClientAttachable`](../wiki/ClientAttachable)

  ↳ [`ClientEntity`](../wiki/ClientEntity)

  ↳ [`ClientGeometry`](../wiki/ClientGeometry)

  ↳ [`ClientItem`](../wiki/ClientItem)

  ↳ [`ClientRenderController`](../wiki/ClientRenderController)

  ↳ [`ClientSoundDefinitions`](../wiki/ClientSoundDefinitions)

  ↳ [`ClientItemTexture`](../wiki/ClientItemTexture)

  ↳ [`ClientTerrainTexture`](../wiki/ClientTerrainTexture)

  ↳ [`ClientBlocks`](../wiki/ClientBlocks)

  ↳ [`ServerAnimation`](../wiki/ServerAnimation)

  ↳ [`ServerAnimationController`](../wiki/ServerAnimationController)

  ↳ [`ServerBlock`](../wiki/ServerBlock)

  ↳ [`ServerDialogue`](../wiki/ServerDialogue)

  ↳ [`ServerEntity`](../wiki/ServerEntity)

  ↳ [`ServerItem`](../wiki/ServerItem)

  ↳ [`ServerLootTable`](../wiki/ServerLootTable)

  ↳ [`Manifest`](../wiki/Manifest)

## Table of contents

### Constructors

- [constructor](../wiki/MinecraftDataType#constructor)

### Properties

- [filePath](../wiki/MinecraftDataType#filepath)

### Accessors

- [DirectoryPath](../wiki/MinecraftDataType#directorypath)

### Methods

- [replacer](../wiki/MinecraftDataType#replacer)
- [serialize](../wiki/MinecraftDataType#serialize)
- [toFile](../wiki/MinecraftDataType#tofile)
- [createFilePath](../wiki/MinecraftDataType#createfilepath)
- [createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)
- [deserialize](../wiki/MinecraftDataType#deserialize)
- [fromFile](../wiki/MinecraftDataType#fromfile)
- [fromPathOrTemplate](../wiki/MinecraftDataType#frompathortemplate)

## Constructors

### constructor

• **new MinecraftDataType**(`filePath`, `template`): [`MinecraftDataType`](../wiki/MinecraftDataType)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `filePath` | `string` | The filepath to where this object should be written to. |
| `template` | `any` | The object it should be created from. |

#### Returns

[`MinecraftDataType`](../wiki/MinecraftDataType)

**`Remarks`**

Creates a new MinecraftDataType from a file path and object.

#### Defined in

[ts/app/types/minecraft.ts:37](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L37)

## Properties

### filePath

• **filePath**: `string`

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L23)

## Accessors

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

**`Remarks`**

The directory where this type of file is kept.

#### Defined in

[ts/app/types/minecraft.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L28)

## Methods

### replacer

▸ **replacer**(`key`, `value`): `any`

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | `string` |
| `value` | `any` |

#### Returns

`any`

#### Defined in

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L72)

___

### serialize

▸ **serialize**(): `string`

#### Returns

`string`

A string representation of this object.

**`Remarks`**

Serializes this object to a string.

#### Defined in

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L63)

___

### toFile

▸ **toFile**(`handleExisting?`): [`File`](../wiki/API#file)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `handleExisting?` | ``"overwrite"`` \| ``"overwrite_silent"`` | How to handle existing files. Undefined will not overwrite, 'overwite' replaces the file with this object, 'overwrite_silent' does the same with no terminal log. |

#### Returns

[`File`](../wiki/API#file)

A [File](../wiki/API#file) object with this MinecraftDataType's filepath, and this object serialized as the file contents.

**`Remarks`**

Creates a [File](../wiki/API#file) object from this MinecraftDataType.

#### Defined in

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L98)

___

### createFilePath

▸ **createFilePath**(`nameData`): `string`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use when creating the filepath. |

#### Returns

`string`

The filepath as a string.

**`Remarks`**

Creates a filepath for this object type from a [NameData](../wiki/NameData).

#### Defined in

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`MinecraftDataType`](../wiki/MinecraftDataType)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`MinecraftDataType`](../wiki/MinecraftDataType)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Defined in

[ts/app/types/minecraft.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L55)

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

#### Defined in

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L83)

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

#### Defined in

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L108)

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

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L118)
