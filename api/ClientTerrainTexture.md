# Class: ClientTerrainTexture

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ClientTerrainTexture`**

## Implements

- [`IClientTerrainTexture`](../wiki/IClientTerrainTexture)

## Table of contents

### Constructors

- [constructor](../wiki/ClientTerrainTexture#constructor)

### Properties

- [filePath](../wiki/ClientTerrainTexture#filepath)
- [num\_mip\_levels](../wiki/ClientTerrainTexture#num_mip_levels)
- [padding](../wiki/ClientTerrainTexture#padding)
- [resource\_pack\_name](../wiki/ClientTerrainTexture#resource_pack_name)
- [texture\_data](../wiki/ClientTerrainTexture#texture_data)
- [texture\_name](../wiki/ClientTerrainTexture#texture_name)

### Accessors

- [DirectoryPath](../wiki/ClientTerrainTexture#directorypath)

### Methods

- [addTexture](../wiki/ClientTerrainTexture#addtexture)
- [replacer](../wiki/ClientTerrainTexture#replacer)
- [serialize](../wiki/ClientTerrainTexture#serialize)
- [toFile](../wiki/ClientTerrainTexture#tofile)
- [createFilePath](../wiki/ClientTerrainTexture#createfilepath)
- [createFromTemplate](../wiki/ClientTerrainTexture#createfromtemplate)
- [deserialize](../wiki/ClientTerrainTexture#deserialize)
- [fileWithAddedTexture](../wiki/ClientTerrainTexture#filewithaddedtexture)
- [fromFile](../wiki/ClientTerrainTexture#fromfile)
- [fromPathOrTemplate](../wiki/ClientTerrainTexture#frompathortemplate)

## Constructors

### constructor

• **new ClientTerrainTexture**(`filepath`, `template`): [`ClientTerrainTexture`](../wiki/ClientTerrainTexture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientTerrainTexture`](../wiki/IClientTerrainTexture) |

#### Returns

[`ClientTerrainTexture`](../wiki/ClientTerrainTexture)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/client/terrain_texture.ts:32](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L32)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/minecraft.ts#L23)

___

### num\_mip\_levels

• **num\_mip\_levels**: `number`

#### Implementation of

[IClientTerrainTexture](../wiki/IClientTerrainTexture).[num_mip_levels](../wiki/IClientTerrainTexture#num_mip_levels)

#### Defined in

[ts/app/types/client/terrain_texture.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L18)

___

### padding

• **padding**: `number`

#### Implementation of

[IClientTerrainTexture](../wiki/IClientTerrainTexture).[padding](../wiki/IClientTerrainTexture#padding)

#### Defined in

[ts/app/types/client/terrain_texture.ts:19](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L19)

___

### resource\_pack\_name

• **resource\_pack\_name**: ``"vanilla"``

#### Implementation of

[IClientTerrainTexture](../wiki/IClientTerrainTexture).[resource_pack_name](../wiki/IClientTerrainTexture#resource_pack_name)

#### Defined in

[ts/app/types/client/terrain_texture.ts:20](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L20)

___

### texture\_data

• **texture\_data**: `Object`

#### Index signature

▪ [key: `string`]: \{ `textures`: `string`  }

#### Implementation of

[IClientTerrainTexture](../wiki/IClientTerrainTexture).[texture_data](../wiki/IClientTerrainTexture#texture_data)

#### Defined in

[ts/app/types/client/terrain_texture.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L22)

___

### texture\_name

• **texture\_name**: ``"atlas.items"``

#### Implementation of

[IClientTerrainTexture](../wiki/IClientTerrainTexture).[texture_name](../wiki/IClientTerrainTexture#texture_name)

#### Defined in

[ts/app/types/client/terrain_texture.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L21)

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

[ts/app/types/client/terrain_texture.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L28)

## Methods

### addTexture

▸ **addTexture**(`name`, `textures`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `textures` | `string` |

#### Returns

`void`

#### Defined in

[ts/app/types/client/terrain_texture.ts:65](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L65)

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

[ts/app/types/client/terrain_texture.ts:61](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L61)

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

[ts/app/types/client/terrain_texture.ts:41](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L41)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientTerrainTexture`](../wiki/ClientTerrainTexture)

#### Returns

[`ClientTerrainTexture`](../wiki/ClientTerrainTexture)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/client/terrain_texture.ts:45](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L45)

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

### fileWithAddedTexture

▸ **fileWithAddedTexture**(`name`, `textures`): [`File`](../wiki/API#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `textures` | `string` |

#### Returns

[`File`](../wiki/API#file)

#### Defined in

[ts/app/types/client/terrain_texture.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/terrain_texture.ts#L55)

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
