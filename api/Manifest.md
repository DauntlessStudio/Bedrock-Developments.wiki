# Class: Manifest

**`Remarks`**

A class for working with manifest files.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`Manifest`**

  ↳↳ [`WorldManifest`](../wiki/WorldManifest)

  ↳↳ [`SkinsManifest`](../wiki/SkinsManifest)

  ↳↳ [`BehaviorManifest`](../wiki/BehaviorManifest)

  ↳↳ [`ResourceManifest`](../wiki/ResourceManifest)

## Implements

- [`IManifest`](../wiki/IManifest)

## Table of contents

### Constructors

- [constructor](../wiki/Manifest#constructor)

### Properties

- [dependencies](../wiki/Manifest#dependencies)
- [filePath](../wiki/Manifest#filepath)
- [format\_version](../wiki/Manifest#format_version)
- [header](../wiki/Manifest#header)
- [metadata](../wiki/Manifest#metadata)
- [modules](../wiki/Manifest#modules)

### Accessors

- [DirectoryPath](../wiki/Manifest#directorypath)

### Methods

- [replacer](../wiki/Manifest#replacer)
- [serialize](../wiki/Manifest#serialize)
- [toFile](../wiki/Manifest#tofile)
- [createFilePath](../wiki/Manifest#createfilepath)
- [createFromTemplate](../wiki/Manifest#createfromtemplate)
- [deserialize](../wiki/Manifest#deserialize)
- [fromFile](../wiki/Manifest#fromfile)
- [fromPathOrTemplate](../wiki/Manifest#frompathortemplate)

## Constructors

### constructor

• **new Manifest**(`filepath`, `template`): [`Manifest`](../wiki/Manifest)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IManifest`](../wiki/IManifest) |

#### Returns

[`Manifest`](../wiki/Manifest)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/manifest.ts:61](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/manifest.ts#L61)

## Properties

### dependencies

• `Optional` **dependencies**: ([`IManifestDependencyPack`](../wiki/IManifestDependencyPack) \| [`IManifestDependencyScript`](../wiki/IManifestDependencyScript))[]

#### Implementation of

[IManifest](../wiki/IManifest).[dependencies](../wiki/IManifest#dependencies)

#### Defined in

[ts/app/types/manifest.ts:56](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/manifest.ts#L56)

___

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: `number`

#### Implementation of

[IManifest](../wiki/IManifest).[format_version](../wiki/IManifest#format_version)

#### Defined in

[ts/app/types/manifest.ts:53](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/manifest.ts#L53)

___

### header

• **header**: [`IManifestHeader`](../wiki/IManifestHeader)

#### Implementation of

[IManifest](../wiki/IManifest).[header](../wiki/IManifest#header)

#### Defined in

[ts/app/types/manifest.ts:54](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/manifest.ts#L54)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `authors` | `string`[] |

#### Implementation of

[IManifest](../wiki/IManifest).[metadata](../wiki/IManifest#metadata)

#### Defined in

[ts/app/types/manifest.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/manifest.ts#L57)

___

### modules

• **modules**: [`IManifestModule`](../wiki/IManifestModule)[]

#### Implementation of

[IManifest](../wiki/IManifest).[modules](../wiki/IManifest#modules)

#### Defined in

[ts/app/types/manifest.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/manifest.ts#L55)

## Accessors

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

**`Remarks`**

The directory where this type of file is kept.

#### Inherited from

MinecraftDataType.DirectoryPath

#### Defined in

[ts/app/types/minecraft.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L28)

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

▸ **createFromTemplate**(`nameData`): [`MinecraftDataType`](../wiki/MinecraftDataType)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`MinecraftDataType`](../wiki/MinecraftDataType)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/minecraft.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/minecraft.ts#L55)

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
