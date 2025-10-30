# Class: ClientAttachableArmorChestplate

## Hierarchy

- `ClientAttachableArmor`

  ↳ **`ClientAttachableArmorChestplate`**

## Table of contents

### Constructors

- [constructor](../wiki/ClientAttachableArmorChestplate#constructor)

### Properties

- [filePath](../wiki/ClientAttachableArmorChestplate#filepath)
- [format\_version](../wiki/ClientAttachableArmorChestplate#format_version)
- [minecraft:attachable](../wiki/ClientAttachableArmorChestplate#minecraft:attachable)
- [armorType](../wiki/ClientAttachableArmorChestplate#armortype)

### Accessors

- [DirectoryPath](../wiki/ClientAttachableArmorChestplate#directorypath)

### Methods

- [addAnimateScript](../wiki/ClientAttachableArmorChestplate#addanimatescript)
- [addAnimation](../wiki/ClientAttachableArmorChestplate#addanimation)
- [addGeometry](../wiki/ClientAttachableArmorChestplate#addgeometry)
- [addInitializeVariable](../wiki/ClientAttachableArmorChestplate#addinitializevariable)
- [addMaterials](../wiki/ClientAttachableArmorChestplate#addmaterials)
- [addOwnerFilter](../wiki/ClientAttachableArmorChestplate#addownerfilter)
- [addPreAnimationVariable](../wiki/ClientAttachableArmorChestplate#addpreanimationvariable)
- [addRenderController](../wiki/ClientAttachableArmorChestplate#addrendercontroller)
- [replacer](../wiki/ClientAttachableArmorChestplate#replacer)
- [serialize](../wiki/ClientAttachableArmorChestplate#serialize)
- [toFile](../wiki/ClientAttachableArmorChestplate#tofile)
- [createFilePath](../wiki/ClientAttachableArmorChestplate#createfilepath)
- [createFromTemplate](../wiki/ClientAttachableArmorChestplate#createfromtemplate)
- [deserialize](../wiki/ClientAttachableArmorChestplate#deserialize)
- [fromFile](../wiki/ClientAttachableArmorChestplate#fromfile)
- [fromPathOrTemplate](../wiki/ClientAttachableArmorChestplate#frompathortemplate)

## Constructors

### constructor

• **new ClientAttachableArmorChestplate**(`filepath`, `template`): [`ClientAttachableArmorChestplate`](../wiki/ClientAttachableArmorChestplate)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |
| `template` | [`IClientAttachable`](../wiki/IClientAttachable) |

#### Returns

[`ClientAttachableArmorChestplate`](../wiki/ClientAttachableArmorChestplate)

#### Inherited from

ClientAttachableArmor.constructor

#### Defined in

[ts/app/types/client/attachable.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L30)

## Properties

### filePath

• **filePath**: `string`

#### Inherited from

ClientAttachableArmor.filePath

#### Defined in

[ts/app/types/minecraft.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L23)

___

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Inherited from

ClientAttachableArmor.format\_version

#### Defined in

[ts/app/types/client/attachable.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L21)

___

### minecraft:attachable

• **minecraft:attachable**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `description` | [`IClientAttachableDescription`](../wiki/IClientAttachableDescription) |

#### Inherited from

ClientAttachableArmor.minecraft:attachable

#### Defined in

[ts/app/types/client/attachable.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L22)

___

### armorType

▪ `Static` `Protected` `Readonly` **armorType**: `string` = `"chestplate"`

#### Overrides

ClientAttachableArmor.armorType

#### Defined in

[ts/app/types/client/attachable.ts:186](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L186)

## Accessors

### DirectoryPath

• `get` **DirectoryPath**(): `string`

#### Returns

`string`

#### Inherited from

ClientAttachableArmor.DirectoryPath

#### Defined in

[ts/app/types/client/attachable.ts:133](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L133)

## Methods

### addAnimateScript

▸ **addAnimateScript**(`...animations`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...animations` | (`string` \| \{ `[key: string]`: `string`;  })[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addAnimateScript

#### Defined in

[ts/app/types/client/attachable.ts:119](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L119)

___

### addAnimation

▸ **addAnimation**(`...animations`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...animations` | \{ `name`: `string` ; `reference`: `string`  }[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addAnimation

#### Defined in

[ts/app/types/client/attachable.ts:112](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L112)

___

### addGeometry

▸ **addGeometry**(`...geometry`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...geometry` | \{ `name`: `string` ; `reference`: \`geometry.$\{string}\`  }[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addGeometry

#### Defined in

[ts/app/types/client/attachable.ts:95](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L95)

___

### addInitializeVariable

▸ **addInitializeVariable**(`...variables`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...variables` | `string`[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addInitializeVariable

#### Defined in

[ts/app/types/client/attachable.ts:66](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L66)

___

### addMaterials

▸ **addMaterials**(`...materials`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...materials` | \{ `name`: `string` ; `reference`: `string`  }[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addMaterials

#### Defined in

[ts/app/types/client/attachable.ts:88](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L88)

___

### addOwnerFilter

▸ **addOwnerFilter**(`shortname`, `owner`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `shortname` | `string` |
| `owner` | \`$\{string}:$\{string}\` |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addOwnerFilter

#### Defined in

[ts/app/types/client/attachable.ts:172](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L172)

___

### addPreAnimationVariable

▸ **addPreAnimationVariable**(`...variables`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...variables` | `string`[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addPreAnimationVariable

#### Defined in

[ts/app/types/client/attachable.ts:77](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L77)

___

### addRenderController

▸ **addRenderController**(`...render_controllers`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...render_controllers` | [`MolangOption`](../wiki/API#molangoption)[] |

#### Returns

`void`

#### Inherited from

ClientAttachableArmor.addRenderController

#### Defined in

[ts/app/types/client/attachable.ts:102](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L102)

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

ClientAttachableArmor.replacer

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

ClientAttachableArmor.serialize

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

ClientAttachableArmor.toFile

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

ClientAttachableArmor.createFilePath

#### Defined in

[ts/app/types/minecraft.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L46)

___

### createFromTemplate

▸ **createFromTemplate**(`nameData`): [`ClientAttachable`](../wiki/ClientAttachable)

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameData` | [`NameData`](../wiki/NameData) |

#### Returns

[`ClientAttachable`](../wiki/ClientAttachable)

#### Inherited from

ClientAttachableArmor.createFromTemplate

#### Defined in

[ts/app/types/client/attachable.ts:137](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/attachable.ts#L137)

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

ClientAttachableArmor.deserialize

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

ClientAttachableArmor.fromFile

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

ClientAttachableArmor.fromPathOrTemplate

#### Defined in

[ts/app/types/minecraft.ts:118](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/minecraft.ts#L118)
