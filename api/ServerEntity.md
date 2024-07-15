# Class: ServerEntity

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ServerEntity`**

## Implements

- [`IServerEntity`](../wiki/IServerEntity)

## Table of contents

### Constructors

- [constructor](../wiki/ServerEntity#constructor)

### Properties

- [filePath](../wiki/ServerEntity#filepath)
- [format\_version](../wiki/ServerEntity#format_version)
- [minecraft:entity](../wiki/ServerEntity#minecraft:entity)

### Accessors

- [Identifier](../wiki/ServerEntity#identifier)
- [NameData](../wiki/ServerEntity#namedata)
- [DirectoryPath](../wiki/ServerEntity#directorypath)

### Methods

- [hasFamilyTypes](../wiki/ServerEntity#hasfamilytypes)
- [replacer](../wiki/ServerEntity#replacer)
- [serialize](../wiki/ServerEntity#serialize)
- [setAnimateScripts](../wiki/ServerEntity#setanimatescripts)
- [setAnimations](../wiki/ServerEntity#setanimations)
- [setComponentGroups](../wiki/ServerEntity#setcomponentgroups)
- [setComponents](../wiki/ServerEntity#setcomponents)
- [setDamageSensor](../wiki/ServerEntity#setdamagesensor)
- [setEvents](../wiki/ServerEntity#setevents)
- [setProperties](../wiki/ServerEntity#setproperties)
- [toFile](../wiki/ServerEntity#tofile)
- [createFilePath](../wiki/ServerEntity#createfilepath)
- [createFromTemplate](../wiki/ServerEntity#createfromtemplate)
- [deserialize](../wiki/ServerEntity#deserialize)
- [fromFile](../wiki/ServerEntity#fromfile)
- [fromPathOrTemplate](../wiki/ServerEntity#frompathortemplate)

## Constructors

### constructor

• **new ServerEntity**(`filepath`, `template`): [`ServerEntity`](../wiki/ServerEntity)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IServerEntity`](../wiki/IServerEntity) |

#### Returns

[`ServerEntity`](../wiki/ServerEntity)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/server/entity.ts:262](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L262)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IServerEntity](../wiki/IServerEntity).[format_version](../wiki/IServerEntity#format_version)

#### Defined in

[ts/app/types/server/entity.ts:242](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L242)

___

### minecraft:entity

• **minecraft:entity**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `component_groups?` | [`IServerEntityComponentGroups`](../wiki/IServerEntityComponentGroups) |
| `components` | [`IServerEntityComponents`](../wiki/IServerEntityComponents) |
| `description` | [`IServerEntityDescription`](../wiki/IServerEntityDescription) |
| `events` | [`IServerEntityEvents`](../wiki/IServerEntityEvents) |

#### Implementation of

[IServerEntity](../wiki/IServerEntity).[minecraft:entity](../wiki/IServerEntity#minecraft:entity)

#### Defined in

[ts/app/types/server/entity.ts:243](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L243)

## Accessors

### Identifier

• `get` **Identifier**(): \`$\{string}:$\{string}\`

#### Returns

\`$\{string}:$\{string}\`

#### Defined in

[ts/app/types/server/entity.ts:254](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L254)

___

### NameData

• `get` **NameData**(): [`NameData`](../wiki/NameData)

#### Returns

[`NameData`](../wiki/NameData)

#### Defined in

[ts/app/types/server/entity.ts:258](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L258)

___

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

**`Remarks`**

The directory where this type of file is kept.

#### Overrides

MinecraftDataType.DirectoryPath

#### Defined in

[ts/app/types/server/entity.ts:250](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L250)

## Methods

### hasFamilyTypes

▸ **hasFamilyTypes**(`...family`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...family` | `string`[] |

#### Returns

`boolean`

#### Defined in

[ts/app/types/server/entity.ts:546](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L546)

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

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L72)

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

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L63)

___

### setAnimateScripts

▸ **setAnimateScripts**(`...animations`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...animations` | (`string` \| \{ `[key: string]`: `string`;  })[] |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:535](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L535)

___

### setAnimations

▸ **setAnimations**(`animations`, `handleExisting?`, `options?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `animations` | `Object` | `undefined` |
| `handleExisting` | ``"overwrite"`` \| ``"merge"`` \| ``"ignore"`` | `'overwrite'` |
| `options?` | [`IServerEntityAnimationOptions`](../wiki/IServerEntityAnimationOptions) | `undefined` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:507](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L507)

___

### setComponentGroups

▸ **setComponentGroups**(`groups`, `handleExisting?`, `options?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `groups` | [`IServerEntityComponentGroups`](../wiki/IServerEntityComponentGroups) | `undefined` |
| `handleExisting` | ``"overwrite"`` \| ``"merge"`` \| ``"ignore"`` | `'overwrite'` |
| `options?` | [`IServerEntityComponentGroupOptions`](../wiki/IServerEntityComponentGroupOptions) | `undefined` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:352](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L352)

___

### setComponents

▸ **setComponents**(`components`, `handleExisting?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `components` | [`IServerItemComponents`](../wiki/IServerItemComponents) | `undefined` |
| `handleExisting` | ``"overwrite"`` \| ``"merge"`` \| ``"ignore"`` | `'overwrite'` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:329](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L329)

___

### setDamageSensor

▸ **setDamageSensor**(`sensor`, `options?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `sensor` | [`IServerEntityDamageSensor`](../wiki/IServerEntityDamageSensor) |
| `options?` | [`IServerEntityDamageSensorOptions`](../wiki/IServerEntityDamageSensorOptions) |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:493](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L493)

___

### setEvents

▸ **setEvents**(`events`, `handleExisting?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `events` | [`IServerEntityEvents`](../wiki/IServerEntityEvents) | `undefined` |
| `handleExisting` | ``"overwrite"`` \| ``"merge"`` \| ``"ignore"`` | `'overwrite'` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:397](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L397)

___

### setProperties

▸ **setProperties**(`properties`, `handleExisting?`, `options?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `properties` | [`IServerEntityProperties`](../wiki/IServerEntityProperties) | `undefined` |
| `handleExisting` | ``"overwrite"`` \| ``"merge"`` \| ``"ignore"`` | `'overwrite'` |
| `options?` | [`IServerEntityPropertiesOptions`](../wiki/IServerEntityPropertiesOptions) | `undefined` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/entity.ts:420](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L420)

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

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L98)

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

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ServerEntity`](../wiki/ServerEntity)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ServerEntity`](../wiki/ServerEntity)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/server/entity.ts:268](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L268)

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

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L83)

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

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L108)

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

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/minecraft.ts#L118)
