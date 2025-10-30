# Class: ClientSoundDefinitions

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ClientSoundDefinitions`**

## Implements

- [`IClientSoundDefinitions`](../wiki/IClientSoundDefinitions)

## Table of contents

### Constructors

- [constructor](../wiki/ClientSoundDefinitions#constructor)

### Properties

- [filePath](../wiki/ClientSoundDefinitions#filepath)
- [format\_version](../wiki/ClientSoundDefinitions#format_version)
- [sound\_definitions](../wiki/ClientSoundDefinitions#sound_definitions)

### Accessors

- [DirectoryPath](../wiki/ClientSoundDefinitions#directorypath)

### Methods

- [addSound](../wiki/ClientSoundDefinitions#addsound)
- [convertSoundsToObjects](../wiki/ClientSoundDefinitions#convertsoundstoobjects)
- [replacer](../wiki/ClientSoundDefinitions#replacer)
- [serialize](../wiki/ClientSoundDefinitions#serialize)
- [toFile](../wiki/ClientSoundDefinitions#tofile)
- [createFilePath](../wiki/ClientSoundDefinitions#createfilepath)
- [createFromTemplate](../wiki/ClientSoundDefinitions#createfromtemplate)
- [deserialize](../wiki/ClientSoundDefinitions#deserialize)
- [fileWithAddedSound](../wiki/ClientSoundDefinitions#filewithaddedsound)
- [fromFile](../wiki/ClientSoundDefinitions#fromfile)
- [fromPathOrTemplate](../wiki/ClientSoundDefinitions#frompathortemplate)

## Constructors

### constructor

• **new ClientSoundDefinitions**(`filepath`, `template`): [`ClientSoundDefinitions`](../wiki/ClientSoundDefinitions)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientSoundDefinitions`](../wiki/IClientSoundDefinitions) |

#### Returns

[`ClientSoundDefinitions`](../wiki/ClientSoundDefinitions)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/client/sound_definitions.ts:43](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L43)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IClientSoundDefinitions](../wiki/IClientSoundDefinitions).[format_version](../wiki/IClientSoundDefinitions#format_version)

#### Defined in

[ts/app/types/client/sound_definitions.ts:34](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L34)

___

### sound\_definitions

• **sound\_definitions**: `Object`

#### Index signature

▪ [key: `string`]: [`IClientSoundDefinition`](../wiki/IClientSoundDefinition)

#### Implementation of

[IClientSoundDefinitions](../wiki/IClientSoundDefinitions).[sound_definitions](../wiki/IClientSoundDefinitions#sound_definitions)

#### Defined in

[ts/app/types/client/sound_definitions.ts:35](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L35)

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

[ts/app/types/client/sound_definitions.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L39)

## Methods

### addSound

▸ **addSound**(`name`, `sound`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `sound` | [`IClientSoundDefinition`](../wiki/IClientSoundDefinition) |

#### Returns

`void`

#### Defined in

[ts/app/types/client/sound_definitions.ts:99](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L99)

___

### convertSoundsToObjects

▸ **convertSoundsToObjects**(): `void`

#### Returns

`void`

#### Defined in

[ts/app/types/client/sound_definitions.ts:104](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L104)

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

[MinecraftDataType](../wiki/MinecraftDataType).[replacer](../wiki/MinecraftDataType#replacer)

#### Defined in

[ts/app/types/client/sound_definitions.ts:71](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L71)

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

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L63)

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

[ts/app/types/client/sound_definitions.ts:67](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L67)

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

[ts/app/types/client/sound_definitions.ts:49](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L49)

___

### createFromTemplate

▸ **createFromTemplate**(): [`ClientSoundDefinitions`](../wiki/ClientSoundDefinitions)

#### Returns

[`ClientSoundDefinitions`](../wiki/ClientSoundDefinitions)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/client/sound_definitions.ts:53](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L53)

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

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L83)

___

### fileWithAddedSound

▸ **fileWithAddedSound**(`name`, `sound`): [`File`](../wiki/API#file)

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `sound` | [`IClientSoundDefinition`](../wiki/IClientSoundDefinition) |

#### Returns

[`File`](../wiki/API#file)

#### Defined in

[ts/app/types/client/sound_definitions.ts:60](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/sound_definitions.ts#L60)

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

[MinecraftDataType](../wiki/MinecraftDataType).[fromPathOrTemplate](../wiki/MinecraftDataType#frompathortemplate)

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L118)
