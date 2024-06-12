# Class: ServerAnimation

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ServerAnimation`**

## Implements

- [`IServerAnimation`](../wiki/IServerAnimation)

## Table of contents

### Constructors

- [constructor](../wiki/ServerAnimation#constructor)

### Properties

- [animations](../wiki/ServerAnimation#animations)
- [filePath](../wiki/ServerAnimation#filepath)
- [format\_version](../wiki/ServerAnimation#format_version)

### Accessors

- [DirectoryPath](../wiki/ServerAnimation#directorypath)

### Methods

- [addAnimation](../wiki/ServerAnimation#addanimation)
- [replacer](../wiki/ServerAnimation#replacer)
- [serialize](../wiki/ServerAnimation#serialize)
- [toFile](../wiki/ServerAnimation#tofile)
- [createFilePath](../wiki/ServerAnimation#createfilepath)
- [createFromTemplate](../wiki/ServerAnimation#createfromtemplate)
- [deserialize](../wiki/ServerAnimation#deserialize)
- [fromFile](../wiki/ServerAnimation#fromfile)
- [fromPathOrTemplate](../wiki/ServerAnimation#frompathortemplate)

## Constructors

### constructor

• **new ServerAnimation**(`filepath`, `template`): [`ServerAnimation`](../wiki/ServerAnimation)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IServerAnimation`](../wiki/IServerAnimation) |

#### Returns

[`ServerAnimation`](../wiki/ServerAnimation)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/server/animation.ts:34](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/animation.ts#L34)

## Properties

### animations

• **animations**: `Object`

#### Index signature

▪ [key: [`ServerAnimationName`](../wiki/API#serveranimationname)]: [`IServerAnimationAnim`](../wiki/IServerAnimationAnim)

#### Implementation of

[IServerAnimation](../wiki/IServerAnimation).[animations](../wiki/IServerAnimation#animations)

#### Defined in

[ts/app/types/server/animation.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/animation.ts#L26)

___

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IServerAnimation](../wiki/IServerAnimation).[format_version](../wiki/IServerAnimation#format_version)

#### Defined in

[ts/app/types/server/animation.ts:25](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/animation.ts#L25)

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

[ts/app/types/server/animation.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/animation.ts#L30)

## Methods

### addAnimation

▸ **addAnimation**(`key`, `animation?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `key` | \`animation.$\{string}\` |
| `animation?` | [`IServerAnimationAnim`](../wiki/IServerAnimationAnim) |

#### Returns

`void`

#### Defined in

[ts/app/types/server/animation.ts:52](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/animation.ts#L52)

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

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L72)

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

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L63)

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

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L98)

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

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ServerAnimation`](../wiki/ServerAnimation)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ServerAnimation`](../wiki/ServerAnimation)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/server/animation.ts:40](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/animation.ts#L40)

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

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L83)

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

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L108)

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

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/minecraft.ts#L118)
