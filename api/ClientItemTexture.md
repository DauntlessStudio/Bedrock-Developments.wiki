# Class: ClientItemTexture

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/api/MinecraftDataType.md)

  ↳ **`ClientItemTexture`**

## Implements

- [`IClientItemTexture`](../wiki/api/IClientItemTexture.md)

## Table of contents

### Constructors

- [constructor](../wiki/api/ClientItemTexture.md#constructor)

### Properties

- [filePath](../wiki/api/ClientItemTexture.md#filepath)
- [resource\_pack\_name](../wiki/api/ClientItemTexture.md#resource_pack_name)
- [texture\_data](../wiki/api/ClientItemTexture.md#texture_data)
- [texture\_name](../wiki/api/ClientItemTexture.md#texture_name)

### Accessors

- [DirectoryPath](../wiki/api/ClientItemTexture.md#directorypath)

### Methods

- [addTexture](../wiki/api/ClientItemTexture.md#addtexture)
- [replacer](../wiki/api/ClientItemTexture.md#replacer)
- [serialize](../wiki/api/ClientItemTexture.md#serialize)
- [toFile](../wiki/api/ClientItemTexture.md#tofile)
- [createFilePath](../wiki/api/ClientItemTexture.md#createfilepath)
- [createFromTemplate](../wiki/api/ClientItemTexture.md#createfromtemplate)
- [deserialize](../wiki/api/ClientItemTexture.md#deserialize)
- [fileWithAddedTexture](../wiki/api/ClientItemTexture.md#filewithaddedtexture)
- [fromFile](../wiki/api/ClientItemTexture.md#fromfile)
- [fromPathOrTemplate](../wiki/api/ClientItemTexture.md#frompathortemplate)

## Constructors

### constructor

• **new ClientItemTexture**(`filepath`, `template`): [`ClientItemTexture`](../wiki/api/ClientItemTexture.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientItemTexture`](../wiki/api/IClientItemTexture.md) |

#### Returns

[`ClientItemTexture`](../wiki/api/ClientItemTexture.md)

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[constructor](../wiki/api/MinecraftDataType.md#constructor)

#### Defined in

[ts/app/types/client/item_texture.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L28)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[filePath](../wiki/api/MinecraftDataType.md#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/minecraft.ts#L23)

___

### resource\_pack\_name

• **resource\_pack\_name**: ``"vanilla"``

#### Implementation of

[IClientItemTexture](../wiki/api/IClientItemTexture.md).[resource_pack_name](../wiki/api/IClientItemTexture.md#resource_pack_name)

#### Defined in

[ts/app/types/client/item_texture.ts:16](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L16)

___

### texture\_data

• **texture\_data**: `Object`

#### Index signature

▪ [key: `string`]: \{ `textures`: `string`  }

#### Implementation of

[IClientItemTexture](../wiki/api/IClientItemTexture.md).[texture_data](../wiki/api/IClientItemTexture.md#texture_data)

#### Defined in

[ts/app/types/client/item_texture.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L18)

___

### texture\_name

• **texture\_name**: ``"atlas.items"``

#### Implementation of

[IClientItemTexture](../wiki/api/IClientItemTexture.md).[texture_name](../wiki/api/IClientItemTexture.md#texture_name)

#### Defined in

[ts/app/types/client/item_texture.ts:17](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L17)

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

[ts/app/types/client/item_texture.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L24)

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

[ts/app/types/client/item_texture.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L57)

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

[ts/app/types/client/item_texture.ts:53](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L53)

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

[ts/app/types/client/item_texture.ts:35](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L35)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientItemTexture`](../wiki/api/ClientItemTexture.md)

#### Returns

[`ClientItemTexture`](../wiki/api/ClientItemTexture.md)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/api/NameData.md).

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[createFromTemplate](../wiki/api/MinecraftDataType.md#createfromtemplate)

#### Defined in

[ts/app/types/client/item_texture.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L39)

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

### fileWithAddedTexture

▸ **fileWithAddedTexture**(`name`, `textures`): [`File`](../wiki/api/Home.md#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `textures` | `string` |

#### Returns

[`File`](../wiki/api/Home.md#file)

#### Defined in

[ts/app/types/client/item_texture.ts:47](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/item_texture.ts#L47)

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
