# Class: ClientAttachable

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ClientAttachable`**

## Implements

- [`IClientAttachable`](../wiki/IClientAttachable)

## Table of contents

### Constructors

- [constructor](../wiki/ClientAttachable#constructor)

### Properties

- [filePath](../wiki/ClientAttachable#filepath)
- [format\_version](../wiki/ClientAttachable#format_version)
- [minecraft:attachable](../wiki/ClientAttachable#minecraft:attachable)

### Accessors

- [DirectoryPath](../wiki/ClientAttachable#directorypath)

### Methods

- [addAnimateScript](../wiki/ClientAttachable#addanimatescript)
- [addAnimation](../wiki/ClientAttachable#addanimation)
- [addGeometry](../wiki/ClientAttachable#addgeometry)
- [addInitializeVariable](../wiki/ClientAttachable#addinitializevariable)
- [addMaterials](../wiki/ClientAttachable#addmaterials)
- [addPreAnimationVariable](../wiki/ClientAttachable#addpreanimationvariable)
- [addRenderController](../wiki/ClientAttachable#addrendercontroller)
- [replacer](../wiki/ClientAttachable#replacer)
- [serialize](../wiki/ClientAttachable#serialize)
- [toFile](../wiki/ClientAttachable#tofile)
- [createFilePath](../wiki/ClientAttachable#createfilepath)
- [createFromTemplate](../wiki/ClientAttachable#createfromtemplate)
- [deserialize](../wiki/ClientAttachable#deserialize)
- [fromFile](../wiki/ClientAttachable#fromfile)
- [fromPathOrTemplate](../wiki/ClientAttachable#frompathortemplate)

## Constructors

### constructor

• **new ClientAttachable**(`filepath`, `template`): [`ClientAttachable`](../wiki/ClientAttachable)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientAttachable`](../wiki/IClientAttachable) |

#### Returns

[`ClientAttachable`](../wiki/ClientAttachable)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/client/attachable.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L30)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IClientAttachable](../wiki/IClientAttachable).[format_version](../wiki/IClientAttachable#format_version)

#### Defined in

[ts/app/types/client/attachable.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L21)

___

### minecraft:attachable

• **minecraft:attachable**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `description` | [`IClientAttachableDescription`](../wiki/IClientAttachableDescription) |

#### Implementation of

[IClientAttachable](../wiki/IClientAttachable).[minecraft:attachable](../wiki/IClientAttachable#minecraft:attachable)

#### Defined in

[ts/app/types/client/attachable.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L22)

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

[ts/app/types/client/attachable.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L26)

## Methods

### addAnimateScript

▸ **addAnimateScript**(`...animations`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...animations` | (`string` \| \{ `[key: string]`: `string`;  })[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:119](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L119)

___

### addAnimation

▸ **addAnimation**(`...animations`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...animations` | \{ `name`: `string` ; `reference`: `string`  }[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:112](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L112)

___

### addGeometry

▸ **addGeometry**(`...geometry`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...geometry` | \{ `name`: `string` ; `reference`: \`geometry.$\{string}\`  }[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:95](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L95)

___

### addInitializeVariable

▸ **addInitializeVariable**(`...variables`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...variables` | `string`[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:66](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L66)

___

### addMaterials

▸ **addMaterials**(`...materials`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...materials` | \{ `name`: `string` ; `reference`: `string`  }[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:88](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L88)

___

### addPreAnimationVariable

▸ **addPreAnimationVariable**(`...variables`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...variables` | `string`[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:77](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L77)

___

### addRenderController

▸ **addRenderController**(`...render_controllers`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...render_controllers` | [`MolangOption`](../wiki/API#molangoption)[] |

#### Returns

`void`

#### Defined in

[ts/app/types/client/attachable.ts:102](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L102)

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

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L98)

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

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ClientAttachable`](../wiki/ClientAttachable)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ClientAttachable`](../wiki/ClientAttachable)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/client/attachable.ts:36](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/client/attachable.ts#L36)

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
