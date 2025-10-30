# Class: BehaviorManifest

**`Remarks`**

A class for working with manifest files.

## Hierarchy

- [`Manifest`](../wiki/Manifest)

  ↳ **`BehaviorManifest`**

## Table of contents

### Constructors

- [constructor](../wiki/BehaviorManifest#constructor)

### Properties

- [dependencies](../wiki/BehaviorManifest#dependencies)
- [filePath](../wiki/BehaviorManifest#filepath)
- [format\_version](../wiki/BehaviorManifest#format_version)
- [header](../wiki/BehaviorManifest#header)
- [metadata](../wiki/BehaviorManifest#metadata)
- [modules](../wiki/BehaviorManifest#modules)

### Accessors

- [DirectoryPath](../wiki/BehaviorManifest#directorypath)

### Methods

- [addDependencies](../wiki/BehaviorManifest#adddependencies)
- [replacer](../wiki/BehaviorManifest#replacer)
- [serialize](../wiki/BehaviorManifest#serialize)
- [toFile](../wiki/BehaviorManifest#tofile)
- [createFilePath](../wiki/BehaviorManifest#createfilepath)
- [createFromTemplate](../wiki/BehaviorManifest#createfromtemplate)
- [deserialize](../wiki/BehaviorManifest#deserialize)
- [fromFile](../wiki/BehaviorManifest#fromfile)
- [fromPathOrTemplate](../wiki/BehaviorManifest#frompathortemplate)

## Constructors

### constructor

• **new BehaviorManifest**(`filepath`, `template`): [`BehaviorManifest`](../wiki/BehaviorManifest)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IManifest`](../wiki/IManifest) |

#### Returns

[`BehaviorManifest`](../wiki/BehaviorManifest)

#### Inherited from

[Manifest](../wiki/Manifest).[constructor](../wiki/Manifest#constructor)

#### Defined in

[ts/app/types/manifest.ts:61](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L61)

## Properties

### dependencies

• `Optional` **dependencies**: ([`IManifestDependencyPack`](../wiki/IManifestDependencyPack) \| [`IManifestDependencyScript`](../wiki/IManifestDependencyScript))[]

#### Inherited from

[Manifest](../wiki/Manifest).[dependencies](../wiki/Manifest#dependencies)

#### Defined in

[ts/app/types/manifest.ts:56](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L56)

___

### filePath

• **filePath**: `string`

#### Inherited from

[Manifest](../wiki/Manifest).[filePath](../wiki/Manifest#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: `number`

#### Inherited from

[Manifest](../wiki/Manifest).[format_version](../wiki/Manifest#format_version)

#### Defined in

[ts/app/types/manifest.ts:53](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L53)

___

### header

• **header**: [`IManifestHeader`](../wiki/IManifestHeader)

#### Inherited from

[Manifest](../wiki/Manifest).[header](../wiki/Manifest#header)

#### Defined in

[ts/app/types/manifest.ts:54](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L54)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `authors` | `string`[] |

#### Inherited from

[Manifest](../wiki/Manifest).[metadata](../wiki/Manifest#metadata)

#### Defined in

[ts/app/types/manifest.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L57)

___

### modules

• **modules**: [`IManifestModule`](../wiki/IManifestModule)[]

#### Inherited from

[Manifest](../wiki/Manifest).[modules](../wiki/Manifest#modules)

#### Defined in

[ts/app/types/manifest.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L55)

## Accessors

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

**`Remarks`**

The directory where this type of file is kept.

#### Overrides

Manifest.DirectoryPath

#### Defined in

[ts/app/types/manifest.ts:131](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L131)

## Methods

### addDependencies

▸ **addDependencies**(`uuids`, `scripts`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `uuids` | `string`[] |
| `scripts` | `string`[] |

#### Returns

`void`

#### Defined in

[ts/app/types/manifest.ts:164](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L164)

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

[Manifest](../wiki/Manifest).[replacer](../wiki/Manifest#replacer)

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

[Manifest](../wiki/Manifest).[serialize](../wiki/Manifest#serialize)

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

[Manifest](../wiki/Manifest).[toFile](../wiki/Manifest#tofile)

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

#### Inherited from

[Manifest](../wiki/Manifest).[createFilePath](../wiki/Manifest#createfilepath)

#### Defined in

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(): [`BehaviorManifest`](../wiki/BehaviorManifest)

#### Returns

[`BehaviorManifest`](../wiki/BehaviorManifest)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[Manifest](../wiki/Manifest).[createFromTemplate](../wiki/Manifest#createfromtemplate)

#### Defined in

[ts/app/types/manifest.ts:135](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/manifest.ts#L135)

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

[Manifest](../wiki/Manifest).[deserialize](../wiki/Manifest#deserialize)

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

[Manifest](../wiki/Manifest).[fromFile](../wiki/Manifest#fromfile)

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

[Manifest](../wiki/Manifest).[fromPathOrTemplate](../wiki/Manifest#frompathortemplate)

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L118)
