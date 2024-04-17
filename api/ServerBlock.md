# Class: ServerBlock

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/api/MinecraftDataType.md)

  ↳ **`ServerBlock`**

## Implements

- [`IServerBlock`](../wiki/api/IServerBlock.md)

## Table of contents

### Constructors

- [constructor](../wiki/api/ServerBlock.md#constructor)

### Properties

- [filePath](../wiki/api/ServerBlock.md#filepath)
- [format\_version](../wiki/api/ServerBlock.md#format_version)
- [minecraft:block](../wiki/api/ServerBlock.md#minecraft:block)

### Accessors

- [DirectoryPath](../wiki/api/ServerBlock.md#directorypath)

### Methods

- [replacer](../wiki/api/ServerBlock.md#replacer)
- [serialize](../wiki/api/ServerBlock.md#serialize)
- [setDisplayData](../wiki/api/ServerBlock.md#setdisplaydata)
- [setExplosionResistance](../wiki/api/ServerBlock.md#setexplosionresistance)
- [setFriction](../wiki/api/ServerBlock.md#setfriction)
- [setLightEmission](../wiki/api/ServerBlock.md#setlightemission)
- [setLootTable](../wiki/api/ServerBlock.md#setloottable)
- [toFile](../wiki/api/ServerBlock.md#tofile)
- [createFilePath](../wiki/api/ServerBlock.md#createfilepath)
- [createFromTemplate](../wiki/api/ServerBlock.md#createfromtemplate)
- [deserialize](../wiki/api/ServerBlock.md#deserialize)
- [fromFile](../wiki/api/ServerBlock.md#fromfile)
- [fromPathOrTemplate](../wiki/api/ServerBlock.md#frompathortemplate)

## Constructors

### constructor

• **new ServerBlock**(`filepath`, `template`): [`ServerBlock`](../wiki/api/ServerBlock.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IServerBlock`](../wiki/api/IServerBlock.md) |

#### Returns

[`ServerBlock`](../wiki/api/ServerBlock.md)

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[constructor](../wiki/api/MinecraftDataType.md#constructor)

#### Defined in

[ts/app/types/server/blocks.ts:114](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L114)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[filePath](../wiki/api/MinecraftDataType.md#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IServerBlock](../wiki/api/IServerBlock.md).[format_version](../wiki/api/IServerBlock.md#format_version)

#### Defined in

[ts/app/types/server/blocks.ts:100](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L100)

___

### minecraft:block

• **minecraft:block**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `components` | [`IServerBlockComponents`](../wiki/api/IServerBlockComponents.md) |
| `description` | [`IServerBlockDescription`](../wiki/api/IServerBlockDescription.md) |
| `permutations?` | \{ `components`: [`IServerBlockComponents`](../wiki/api/IServerBlockComponents.md) ; `condition`: `string`  }[] |

#### Implementation of

[IServerBlock](../wiki/api/IServerBlock.md).[minecraft:block](../wiki/api/IServerBlock.md#minecraft:block)

#### Defined in

[ts/app/types/server/blocks.ts:101](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L101)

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

[ts/app/types/server/blocks.ts:110](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L110)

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

### setDisplayData

▸ **setDisplayData**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`NameData`](../wiki/api/NameData.md) |

#### Returns

`void`

#### Defined in

[ts/app/types/server/blocks.ts:132](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L132)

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

[ts/app/types/server/blocks.ts:142](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L142)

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

[ts/app/types/server/blocks.ts:152](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L152)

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

[ts/app/types/server/blocks.ts:156](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L156)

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

[ts/app/types/server/blocks.ts:160](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L160)

___

### toFile

▸ **toFile**(`handleExisting?`): [`File`](../wiki/api/Home.md#file)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `handleExisting?` | ``"overwrite"`` \| ``"overwrite_silent"`` | How to handle existing files. Undefined will not overwrite, 'overwite' replaces the file with this object, 'overwrite_silent' does the same with no terminal log. |

#### Returns

[`File`](../wiki/api/Home.md#file)

A [File](../wiki/api/Home.md#file) object with this MinecraftDataType's filepath, and this object serialized as the file contents.

**`Remarks`**

Creates a [File](../wiki/api/Home.md#file) object from this MinecraftDataType.

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[toFile](../wiki/api/MinecraftDataType.md#tofile)

#### Defined in

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L98)

___

### createFilePath

▸ **createFilePath**(`nameData`): `string`

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/api/NameData.md) | The namedata to use when creating the filepath. |

#### Returns

`string`

The filepath as a string.

**`Remarks`**

Creates a filepath for this object type from a [NameData](../wiki/api/NameData.md).

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[createFilePath](../wiki/api/MinecraftDataType.md#createfilepath)

#### Defined in

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ServerBlock`](../wiki/api/ServerBlock.md)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/api/NameData.md) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ServerBlock`](../wiki/api/ServerBlock.md)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/api/NameData.md).

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[createFromTemplate](../wiki/api/MinecraftDataType.md#createfromtemplate)

#### Defined in

[ts/app/types/server/blocks.ts:120](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L120)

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
