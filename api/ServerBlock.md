# Class: ServerBlock

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ServerBlock`**

## Implements

- [`IServerBlock`](../wiki/IServerBlock)

## Table of contents

### Constructors

- [constructor](../wiki/ServerBlock#constructor)

### Properties

- [filePath](../wiki/ServerBlock#filepath)
- [format\_version](../wiki/ServerBlock#format_version)
- [minecraft:block](../wiki/ServerBlock#minecraft:block)

### Accessors

- [DirectoryPath](../wiki/ServerBlock#directorypath)

### Methods

- [replacer](../wiki/ServerBlock#replacer)
- [serialize](../wiki/ServerBlock#serialize)
- [setDisplayData](../wiki/ServerBlock#setdisplaydata)
- [setExplosionResistance](../wiki/ServerBlock#setexplosionresistance)
- [setFriction](../wiki/ServerBlock#setfriction)
- [setLightEmission](../wiki/ServerBlock#setlightemission)
- [setLootTable](../wiki/ServerBlock#setloottable)
- [toFile](../wiki/ServerBlock#tofile)
- [createFilePath](../wiki/ServerBlock#createfilepath)
- [createFromTemplate](../wiki/ServerBlock#createfromtemplate)
- [deserialize](../wiki/ServerBlock#deserialize)
- [fromFile](../wiki/ServerBlock#fromfile)
- [fromPathOrTemplate](../wiki/ServerBlock#frompathortemplate)

## Constructors

### constructor

• **new ServerBlock**(`filepath`, `template`): [`ServerBlock`](../wiki/ServerBlock)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IServerBlock`](../wiki/IServerBlock) |

#### Returns

[`ServerBlock`](../wiki/ServerBlock)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/server/blocks.ts:114](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L114)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IServerBlock](../wiki/IServerBlock).[format_version](../wiki/IServerBlock#format_version)

#### Defined in

[ts/app/types/server/blocks.ts:100](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L100)

___

### minecraft:block

• **minecraft:block**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `components` | [`IServerBlockComponents`](../wiki/IServerBlockComponents) |
| `description` | [`IServerBlockDescription`](../wiki/IServerBlockDescription) |
| `permutations?` | \{ `components`: [`IServerBlockComponents`](../wiki/IServerBlockComponents) ; `condition`: `string`  }[] |

#### Implementation of

[IServerBlock](../wiki/IServerBlock).[minecraft:block](../wiki/IServerBlock#minecraft:block)

#### Defined in

[ts/app/types/server/blocks.ts:101](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L101)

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

[ts/app/types/server/blocks.ts:110](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L110)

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

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[replacer](../wiki/MinecraftDataType#replacer)

#### Defined in

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L72)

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

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L63)

___

### setDisplayData

▸ **setDisplayData**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`NameData`](../wiki/NameData) |

#### Returns

`void`

#### Defined in

[ts/app/types/server/blocks.ts:132](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L132)

___

### setExplosionResistance

▸ **setExplosionResistance**(`resistance`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `resistance` | `number` \| `boolean` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/blocks.ts:142](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L142)

___

### setFriction

▸ **setFriction**(`friction?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `friction` | `number` | `0.4` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/blocks.ts:152](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L152)

___

### setLightEmission

▸ **setLightEmission**(`emission`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `emission` | `number` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/blocks.ts:156](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L156)

___

### setLootTable

▸ **setLootTable**(`table?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `table` | `string` | `"loot_tables/blocks/empty.json"` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/blocks.ts:160](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L160)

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

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[toFile](../wiki/MinecraftDataType#tofile)

#### Defined in

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L98)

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

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[createFilePath](../wiki/MinecraftDataType#createfilepath)

#### Defined in

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ServerBlock`](../wiki/ServerBlock)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ServerBlock`](../wiki/ServerBlock)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/server/blocks.ts:120](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/server/blocks.ts#L120)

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

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L83)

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

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L108)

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

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L118)
