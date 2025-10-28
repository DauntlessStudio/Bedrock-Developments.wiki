# Class: ClientItemTexture

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ClientItemTexture`**

## Implements

- [`IClientItemTexture`](../wiki/IClientItemTexture)

## Table of contents

### Constructors

- [constructor](../wiki/ClientItemTexture#constructor)

### Properties

- [filePath](../wiki/ClientItemTexture#filepath)
- [resource\_pack\_name](../wiki/ClientItemTexture#resource_pack_name)
- [texture\_data](../wiki/ClientItemTexture#texture_data)
- [texture\_name](../wiki/ClientItemTexture#texture_name)

### Accessors

- [DirectoryPath](../wiki/ClientItemTexture#directorypath)

### Methods

- [addTexture](../wiki/ClientItemTexture#addtexture)
- [replacer](../wiki/ClientItemTexture#replacer)
- [serialize](../wiki/ClientItemTexture#serialize)
- [toFile](../wiki/ClientItemTexture#tofile)
- [createFilePath](../wiki/ClientItemTexture#createfilepath)
- [createFromTemplate](../wiki/ClientItemTexture#createfromtemplate)
- [deserialize](../wiki/ClientItemTexture#deserialize)
- [fileWithAddedTextures](../wiki/ClientItemTexture#filewithaddedtextures)
- [fromFile](../wiki/ClientItemTexture#fromfile)
- [fromPathOrTemplate](../wiki/ClientItemTexture#frompathortemplate)

## Constructors

### constructor

• **new ClientItemTexture**(`filepath`, `template`): [`ClientItemTexture`](../wiki/ClientItemTexture)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientItemTexture`](../wiki/IClientItemTexture) |

#### Returns

[`ClientItemTexture`](../wiki/ClientItemTexture)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/client/item_texture.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L28)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L23)

___

### resource\_pack\_name

• **resource\_pack\_name**: ``"vanilla"``

#### Implementation of

[IClientItemTexture](../wiki/IClientItemTexture).[resource_pack_name](../wiki/IClientItemTexture#resource_pack_name)

#### Defined in

[ts/app/types/client/item_texture.ts:16](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L16)

___

### texture\_data

• **texture\_data**: `Object`

#### Index signature

▪ [key: `string`]: \{ `textures`: `string`  }

#### Implementation of

[IClientItemTexture](../wiki/IClientItemTexture).[texture_data](../wiki/IClientItemTexture#texture_data)

#### Defined in

[ts/app/types/client/item_texture.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L18)

___

### texture\_name

• **texture\_name**: ``"atlas.items"``

#### Implementation of

[IClientItemTexture](../wiki/IClientItemTexture).[texture_name](../wiki/IClientItemTexture#texture_name)

#### Defined in

[ts/app/types/client/item_texture.ts:17](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L17)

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

[ts/app/types/client/item_texture.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L24)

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

[ts/app/types/client/item_texture.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L57)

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

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L72)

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

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L63)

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

[ts/app/types/client/item_texture.ts:53](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L53)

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

[ts/app/types/client/item_texture.ts:35](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L35)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientItemTexture`](../wiki/ClientItemTexture)

#### Returns

[`ClientItemTexture`](../wiki/ClientItemTexture)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/client/item_texture.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L39)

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

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L83)

___

### fileWithAddedTextures

▸ **fileWithAddedTextures**(`...data`): [`File`](../wiki/API#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...data` | \{ `name`: `string` ; `texture`: `string`  }[] |

#### Returns

[`File`](../wiki/API#file)

#### Defined in

[ts/app/types/client/item_texture.ts:47](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/item_texture.ts#L47)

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

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L108)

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

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L118)
