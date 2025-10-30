# Class: ClientGeometryAttachable

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`ClientGeometry`](../wiki/ClientGeometry)

  ↳ **`ClientGeometryAttachable`**

## Table of contents

### Constructors

- [constructor](../wiki/ClientGeometryAttachable#constructor)

### Properties

- [filePath](../wiki/ClientGeometryAttachable#filepath)
- [format\_version](../wiki/ClientGeometryAttachable#format_version)
- [minecraft:geometry](../wiki/ClientGeometryAttachable#minecraft:geometry)

### Accessors

- [DirectoryPath](../wiki/ClientGeometryAttachable#directorypath)

### Methods

- [replacer](../wiki/ClientGeometryAttachable#replacer)
- [serialize](../wiki/ClientGeometryAttachable#serialize)
- [toFile](../wiki/ClientGeometryAttachable#tofile)
- [createFilePath](../wiki/ClientGeometryAttachable#createfilepath)
- [createFromTemplate](../wiki/ClientGeometryAttachable#createfromtemplate)
- [deserialize](../wiki/ClientGeometryAttachable#deserialize)
- [fromFile](../wiki/ClientGeometryAttachable#fromfile)
- [fromPathOrTemplate](../wiki/ClientGeometryAttachable#frompathortemplate)

## Constructors

### constructor

• **new ClientGeometryAttachable**(`filepath`, `template`): [`ClientGeometryAttachable`](../wiki/ClientGeometryAttachable)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientGeometry`](../wiki/IClientGeometry) |

#### Returns

[`ClientGeometryAttachable`](../wiki/ClientGeometryAttachable)

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[constructor](../wiki/ClientGeometry#constructor)

#### Defined in

[ts/app/types/client/geometry.ts:86](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L86)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[filePath](../wiki/ClientGeometry#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[format_version](../wiki/ClientGeometry#format_version)

#### Defined in

[ts/app/types/client/geometry.ts:78](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L78)

___

### minecraft:geometry

• `Optional` **minecraft:geometry**: [`IClientGeometryNew`](../wiki/IClientGeometryNew)[]

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[minecraft:geometry](../wiki/ClientGeometry#minecraft:geometry)

#### Defined in

[ts/app/types/client/geometry.ts:79](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L79)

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

[ts/app/types/client/geometry.ts:137](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L137)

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

[ClientGeometry](../wiki/ClientGeometry).[replacer](../wiki/ClientGeometry#replacer)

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

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[serialize](../wiki/ClientGeometry#serialize)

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

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[toFile](../wiki/ClientGeometry#tofile)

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

#### Overrides

[ClientGeometry](../wiki/ClientGeometry).[createFilePath](../wiki/ClientGeometry#createfilepath)

#### Defined in

[ts/app/types/client/geometry.ts:261](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L261)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ClientGeometry`](../wiki/ClientGeometry)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ClientGeometry`](../wiki/ClientGeometry)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[ClientGeometry](../wiki/ClientGeometry).[createFromTemplate](../wiki/ClientGeometry#createfromtemplate)

#### Defined in

[ts/app/types/client/geometry.ts:141](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L141)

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

[ClientGeometry](../wiki/ClientGeometry).[deserialize](../wiki/ClientGeometry#deserialize)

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

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[fromFile](../wiki/ClientGeometry#fromfile)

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

#### Inherited from

[ClientGeometry](../wiki/ClientGeometry).[fromPathOrTemplate](../wiki/ClientGeometry#frompathortemplate)

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L118)
