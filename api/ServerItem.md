# Class: ServerItem

**`Remarks`**

The parent class for all Minecraft data types, i.e. MinecraftServerClient.

## Hierarchy

- [`MinecraftDataType`](../wiki/MinecraftDataType)

  ↳ **`ServerItem`**

## Implements

- [`IServerItem`](../wiki/IServerItem)

## Table of contents

### Constructors

- [constructor](../wiki/ServerItem#constructor)

### Properties

- [filePath](../wiki/ServerItem#filepath)
- [format\_version](../wiki/ServerItem#format_version)
- [minecraft:item](../wiki/ServerItem#minecraft:item)

### Accessors

- [DirectoryPath](../wiki/ServerItem#directorypath)

### Methods

- [replacer](../wiki/ServerItem#replacer)
- [serialize](../wiki/ServerItem#serialize)
- [setCooldown](../wiki/ServerItem#setcooldown)
- [setDisplayData](../wiki/ServerItem#setdisplaydata)
- [setFood](../wiki/ServerItem#setfood)
- [setInteractButton](../wiki/ServerItem#setinteractbutton)
- [setModifiers](../wiki/ServerItem#setmodifiers)
- [setStackSize](../wiki/ServerItem#setstacksize)
- [setWearable](../wiki/ServerItem#setwearable)
- [toFile](../wiki/ServerItem#tofile)
- [createFilePath](../wiki/ServerItem#createfilepath)
- [createFromTemplate](../wiki/ServerItem#createfromtemplate)
- [deserialize](../wiki/ServerItem#deserialize)
- [fromFile](../wiki/ServerItem#fromfile)
- [fromPathOrTemplate](../wiki/ServerItem#frompathortemplate)

## Constructors

### constructor

• **new ServerItem**(`filepath`, `template`): [`ServerItem`](../wiki/ServerItem)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IServerItem`](../wiki/IServerItem) |

#### Returns

[`ServerItem`](../wiki/ServerItem)

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[constructor](../wiki/MinecraftDataType#constructor)

#### Defined in

[ts/app/types/server/item.ts:100](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L100)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

[MinecraftDataType](../wiki/MinecraftDataType).[filePath](../wiki/MinecraftDataType#filepath)

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Implementation of

[IServerItem](../wiki/IServerItem).[format_version](../wiki/IServerItem#format_version)

#### Defined in

[ts/app/types/server/item.ts:93](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L93)

___

### minecraft:item

• **minecraft:item**: [`IServerItemItem`](../wiki/IServerItemItem)

#### Implementation of

[IServerItem](../wiki/IServerItem).[minecraft:item](../wiki/IServerItem#minecraft:item)

#### Defined in

[ts/app/types/server/item.ts:94](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L94)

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

[ts/app/types/server/item.ts:96](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L96)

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

[ts/app/types/minecraft.ts:72](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L72)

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

[ts/app/types/minecraft.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L63)

___

### setCooldown

▸ **setCooldown**(`duration`, `category?`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `duration` | `number` |
| `category?` | `string` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:164](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L164)

___

### setDisplayData

▸ **setDisplayData**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`NameData`](../wiki/NameData) |

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L118)

___

### setFood

▸ **setFood**(): `void`

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:156](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L156)

___

### setInteractButton

▸ **setInteractButton**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | [`NameData`](../wiki/NameData) |

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:178](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L178)

___

### setModifiers

▸ **setModifiers**(`use_duration?`, `movement_modifier?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `use_duration` | `number` | `30000` |
| `movement_modifier` | `number` | `1` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:171](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L171)

___

### setStackSize

▸ **setStackSize**(`stack`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `stack` | `number` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:128](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L128)

___

### setWearable

▸ **setWearable**(`slot`, `protectionPoints`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `slot` | [`SlotOptions`](../wiki/API#slotoptions) |
| `protectionPoints` | `number` |

#### Returns

`void`

#### Defined in

[ts/app/types/server/item.ts:134](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L134)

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

[ts/app/types/minecraft.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L98)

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

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ServerItem`](../wiki/ServerItem)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) | The namedata to use for identifiers and the filepath. |

#### Returns

[`ServerItem`](../wiki/ServerItem)

An instance of this data type.

**`Remarks`**

Creates a new instance of the data type using reasonable defaults from a [NameData](../wiki/NameData).

#### Overrides

[MinecraftDataType](../wiki/MinecraftDataType).[createFromTemplate](../wiki/MinecraftDataType#createfromtemplate)

#### Defined in

[ts/app/types/server/item.ts:106](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/item.ts#L106)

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

[ts/app/types/minecraft.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L83)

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

[ts/app/types/minecraft.ts:108](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L108)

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

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/minecraft.ts#L118)
