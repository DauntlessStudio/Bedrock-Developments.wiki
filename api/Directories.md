# Class: Directories

**`Remarks`**

A global class for getting and setting workspace paths.

## Table of contents

### Constructors

- [constructor](../wiki/Directories#constructor)

### Properties

- [addon\_path](../wiki/Directories#addon_path)
- [behavior\_path](../wiki/Directories#behavior_path)
- [package\_path](../wiki/Directories#package_path)
- [resource\_path](../wiki/Directories#resource_path)
- [source\_path](../wiki/Directories#source_path)

### Accessors

- [ADDON\_PATH](../wiki/Directories#addon_path-1)
- [BEHAVIOR\_PATH](../wiki/Directories#behavior_path-1)
- [PACKAGE\_PATH](../wiki/Directories#package_path-1)
- [RESOURCE\_PATH](../wiki/Directories#resource_path-1)
- [SOURCE\_PATH](../wiki/Directories#source_path-1)
- [VANILLA\_BEHAVIOR\_PATH](../wiki/Directories#vanilla_behavior_path)
- [VANILLA\_RESOURCE\_PATH](../wiki/Directories#vanilla_resource_path)

## Constructors

### constructor

• **new Directories**(): [`Directories`](../wiki/Directories)

#### Returns

[`Directories`](../wiki/Directories)

## Properties

### addon\_path

▪ `Static` `Private` **addon\_path**: `string` = `''`

#### Defined in

[ts/app/file_manager.ts:20](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L20)

___

### behavior\_path

▪ `Static` `Private` **behavior\_path**: `string` = `'**/behavior_packs/*bp/'`

#### Defined in

[ts/app/file_manager.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L18)

___

### package\_path

▪ `Static` `Private` **package\_path**: `string`

#### Defined in

[ts/app/file_manager.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L22)

___

### resource\_path

▪ `Static` `Private` **resource\_path**: `string` = `'**/resource_packs/*rp/'`

#### Defined in

[ts/app/file_manager.ts:19](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L19)

___

### source\_path

▪ `Static` `Private` **source\_path**: `string`

#### Defined in

[ts/app/file_manager.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L21)

## Accessors

### ADDON\_PATH

• `get` **ADDON_PATH**(): `string`

#### Returns

`string`

**`Remarks`**

The addon subpath <team>/<project> or an empty string if unspecified.

#### Defined in

[ts/app/file_manager.ts:74](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L74)

• `set` **ADDON_PATH**(`v`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `string` |

#### Returns

`void`

#### Defined in

[ts/app/file_manager.ts:98](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L98)

___

### BEHAVIOR\_PATH

• `get` **BEHAVIOR_PATH**(): `string`

#### Returns

`string`

**`Remarks`**

The behavior pack in the workspace.

#### Defined in

[ts/app/file_manager.ts:52](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L52)

• `set` **BEHAVIOR_PATH**(`v`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `string` |

#### Returns

`void`

#### Defined in

[ts/app/file_manager.ts:78](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L78)

___

### PACKAGE\_PATH

• `get` **PACKAGE_PATH**(): `string`

#### Returns

`string`

#### Defined in

[ts/app/file_manager.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L24)

___

### RESOURCE\_PATH

• `get` **RESOURCE_PATH**(): `string`

#### Returns

`string`

**`Remarks`**

The resource pack in the workspace.

#### Defined in

[ts/app/file_manager.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L63)

• `set` **RESOURCE_PATH**(`v`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `string` |

#### Returns

`void`

#### Defined in

[ts/app/file_manager.ts:88](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L88)

___

### SOURCE\_PATH

• `get` **SOURCE_PATH**(): `string`

#### Returns

`string`

**`Remarks`**

The path to the module's /src

#### Defined in

[ts/app/file_manager.ts:31](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L31)

___

### VANILLA\_BEHAVIOR\_PATH

• `get` **VANILLA_BEHAVIOR_PATH**(): `string`

#### Returns

`string`

**`Remarks`**

The path to the vanilla behavior pack samples packaged with the module.

#### Defined in

[ts/app/file_manager.ts:38](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L38)

___

### VANILLA\_RESOURCE\_PATH

• `get` **VANILLA_RESOURCE_PATH**(): `string`

#### Returns

`string`

**`Remarks`**

The path to the vanilla resource pack samples packaged with the module.

#### Defined in

[ts/app/file_manager.ts:45](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/file_manager.ts#L45)
