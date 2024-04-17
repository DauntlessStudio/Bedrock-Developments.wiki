# Class: ClientSoundDefinitions

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/api/MinecraftDataType.md)

  ↳ **`ClientSoundDefinitions`**

## Implements

- [`IClientSoundDefinitions`](../wiki/api/IClientSoundDefinitions.md)

## Table of contents

### Constructors

- [constructor](../wiki/api/ClientSoundDefinitions.md#constructor)

### Properties

- [filePath](../wiki/api/ClientSoundDefinitions.md#filepath)
- [format\_version](../wiki/api/ClientSoundDefinitions.md#format_version)
- [sound\_definitions](../wiki/api/ClientSoundDefinitions.md#sound_definitions)

### Accessors

- [DirectoryPath](../wiki/api/ClientSoundDefinitions.md#directorypath)

### Methods

- [addSound](../wiki/api/ClientSoundDefinitions.md#addsound)
- [convertSoundsToObjects](../wiki/api/ClientSoundDefinitions.md#convertsoundstoobjects)
- [replacer](../wiki/api/ClientSoundDefinitions.md#replacer)
- [serialize](../wiki/api/ClientSoundDefinitions.md#serialize)
- [toFile](../wiki/api/ClientSoundDefinitions.md#tofile)
- [createFilePath](../wiki/api/ClientSoundDefinitions.md#createfilepath)
- [createFromTemplate](../wiki/api/ClientSoundDefinitions.md#createfromtemplate)
- [deserialize](../wiki/api/ClientSoundDefinitions.md#deserialize)
- [fileWithAddedSound](../wiki/api/ClientSoundDefinitions.md#filewithaddedsound)
- [fromFile](../wiki/api/ClientSoundDefinitions.md#fromfile)
- [fromPathOrTemplate](../wiki/api/ClientSoundDefinitions.md#frompathortemplate)

## Constructors

### constructor

• **new ClientSoundDefinitions**(`filepath`, `template`): [`ClientSoundDefinitions`](../wiki/api/ClientSoundDefinitions.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientSoundDefinitions`](../wiki/api/IClientSoundDefinitions.md) |

#### Returns

[`ClientSoundDefinitions`](../wiki/api/ClientSoundDefinitions.md)

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[constructor](../wiki/api/MinecraftDataType.md#constructor)

#### Defined in

[ts/app/types/client/sound_definitions.ts:43](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L43)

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

[IClientSoundDefinitions](../wiki/api/IClientSoundDefinitions.md).[format_version](../wiki/api/IClientSoundDefinitions.md#format_version)

#### Defined in

[ts/app/types/client/sound_definitions.ts:34](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L34)

___

### sound\_definitions

• **sound\_definitions**: `Object`

#### Index signature

▪ [key: `string`]: [`IClientSoundDefinition`](../wiki/api/IClientSoundDefinition.md)

#### Implementation of

[IClientSoundDefinitions](../wiki/api/IClientSoundDefinitions.md).[sound_definitions](../wiki/api/IClientSoundDefinitions.md#sound_definitions)

#### Defined in

[ts/app/types/client/sound_definitions.ts:35](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L35)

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

[ts/app/types/client/sound_definitions.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L39)

## Methods

### addSound

▸ **addSound**(`name`, `sound`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `sound` | [`IClientSoundDefinition`](../wiki/api/IClientSoundDefinition.md) |

#### Returns

`void`

#### Defined in

[ts/app/types/client/sound_definitions.ts:99](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L99)

___

### convertSoundsToObjects

▸ **convertSoundsToObjects**(): `void`

#### Returns

`void`

#### Defined in

[ts/app/types/client/sound_definitions.ts:104](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L104)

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

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[replacer](../wiki/api/MinecraftDataType.md#replacer)

#### Defined in

[ts/app/types/client/sound_definitions.ts:71](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L71)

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

[ts/app/types/client/sound_definitions.ts:67](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L67)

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

[ts/app/types/client/sound_definitions.ts:49](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L49)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientSoundDefinitions`](../wiki/api/ClientSoundDefinitions.md)

#### Returns

[`ClientSoundDefinitions`](../wiki/api/ClientSoundDefinitions.md)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/api/NameData.md).

#### Overrides

[MinecraftDataType](../wiki/api/MinecraftDataType.md).[createFromTemplate](../wiki/api/MinecraftDataType.md#createfromtemplate)

#### Defined in

[ts/app/types/client/sound_definitions.ts:53](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L53)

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

### fileWithAddedSound

▸ **fileWithAddedSound**(`name`, `sound`): [`File`](../wiki/api/Home.md#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `sound` | [`IClientSoundDefinition`](../wiki/api/IClientSoundDefinition.md) |

#### Returns

[`File`](../wiki/api/Home.md#file)

#### Defined in

[ts/app/types/client/sound_definitions.ts:60](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/sound_definitions.ts#L60)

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
