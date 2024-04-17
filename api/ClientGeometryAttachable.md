# Class: ClientGeometryAttachable

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`ClientGeometry`](../wiki/api/ClientGeometry.md)

  ↳ **`ClientGeometryAttachable`**

## Table of contents

### Constructors

- [constructor](../wiki/api/ClientGeometryAttachable.md#constructor)

### Properties

- [filePath](../wiki/api/ClientGeometryAttachable.md#filepath)
- [format\_version](../wiki/api/ClientGeometryAttachable.md#format_version)
- [minecraft:geometry](../wiki/api/ClientGeometryAttachable.md#minecraft:geometry)

### Accessors

- [DirectoryPath](../wiki/api/ClientGeometryAttachable.md#directorypath)

### Methods

- [replacer](../wiki/api/ClientGeometryAttachable.md#replacer)
- [serialize](../wiki/api/ClientGeometryAttachable.md#serialize)
- [toFile](../wiki/api/ClientGeometryAttachable.md#tofile)
- [createFilePath](../wiki/api/ClientGeometryAttachable.md#createfilepath)
- [createFromTemplate](../wiki/api/ClientGeometryAttachable.md#createfromtemplate)
- [deserialize](../wiki/api/ClientGeometryAttachable.md#deserialize)
- [fromFile](../wiki/api/ClientGeometryAttachable.md#fromfile)
- [fromPathOrTemplate](../wiki/api/ClientGeometryAttachable.md#frompathortemplate)

## Constructors

### constructor

• **new ClientGeometryAttachable**(`filepath`, `template`): [`ClientGeometryAttachable`](../wiki/api/ClientGeometryAttachable.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientGeometry`](../wiki/api/IClientGeometry.md) |

#### Returns

[`ClientGeometryAttachable`](../wiki/api/ClientGeometryAttachable.md)

#### Inherited from

[ClientGeometry](../wiki/api/ClientGeometry.md).[constructor](../wiki/api/ClientGeometry.md#constructor)

#### Defined in

[ts/app/types/client/geometry.ts:85](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L85)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[ClientGeometry](../wiki/api/ClientGeometry.md).[filePath](../wiki/api/ClientGeometry.md#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Inherited from

[ClientGeometry](../wiki/api/ClientGeometry.md).[format_version](../wiki/api/ClientGeometry.md#format_version)

#### Defined in

[ts/app/types/client/geometry.ts:77](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L77)

___

### minecraft:geometry

• `Optional` **minecraft:geometry**: [`IClientGeometryNew`](../wiki/api/IClientGeometryNew.md)[]

#### Inherited from

[ClientGeometry](../wiki/api/ClientGeometry.md).[minecraft:geometry](../wiki/api/ClientGeometry.md#minecraft:geometry)

#### Defined in

[ts/app/types/client/geometry.ts:78](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L78)

## Accessors

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

**`Remarks`**

The directory where this type of file is kept.

#### Overrides

ClientGeometry.DirectoryPath

#### Defined in

[ts/app/types/client/geometry.ts:136](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L136)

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

[ClientGeometry](../wiki/api/ClientGeometry.md).[replacer](../wiki/api/ClientGeometry.md#replacer)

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

[ClientGeometry](../wiki/api/ClientGeometry.md).[serialize](../wiki/api/ClientGeometry.md#serialize)

#### Defined in

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L63)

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

[ClientGeometry](../wiki/api/ClientGeometry.md).[toFile](../wiki/api/ClientGeometry.md#tofile)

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

#### Overrides

[ClientGeometry](../wiki/api/ClientGeometry.md).[createFilePath](../wiki/api/ClientGeometry.md#createfilepath)

#### Defined in

[ts/app/types/client/geometry.ts:255](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L255)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ClientGeometry`](../wiki/api/ClientGeometry.md)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/api/NameData.md) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ClientGeometry`](../wiki/api/ClientGeometry.md)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/api/NameData.md).

#### Overrides

[ClientGeometry](../wiki/api/ClientGeometry.md).[createFromTemplate](../wiki/api/ClientGeometry.md#createfromtemplate)

#### Defined in

[ts/app/types/client/geometry.ts:140](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L140)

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

[ClientGeometry](../wiki/api/ClientGeometry.md).[deserialize](../wiki/api/ClientGeometry.md#deserialize)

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

[ClientGeometry](../wiki/api/ClientGeometry.md).[fromFile](../wiki/api/ClientGeometry.md#fromfile)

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

[ClientGeometry](../wiki/api/ClientGeometry.md).[fromPathOrTemplate](../wiki/api/ClientGeometry.md#frompathortemplate)

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L118)
