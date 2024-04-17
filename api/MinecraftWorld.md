# Class: MinecraftWorld

## Table of contents

### Constructors

- [constructor](../wiki/api/MinecraftWorld.md#constructor)

### Properties

- [filePath](../wiki/api/MinecraftWorld.md#filepath)

### Accessors

- [BehaviorPacks](../wiki/api/MinecraftWorld.md#behaviorpacks)
- [LevelDat](../wiki/api/MinecraftWorld.md#leveldat)
- [Name](../wiki/api/MinecraftWorld.md#name)
- [ResourcePacks](../wiki/api/MinecraftWorld.md#resourcepacks)

### Methods

- [addManifest](../wiki/api/MinecraftWorld.md#addmanifest)
- [addPack](../wiki/api/MinecraftWorld.md#addpack)
- [exportWorld](../wiki/api/MinecraftWorld.md#exportworld)
- [getPacks](../wiki/api/MinecraftWorld.md#getpacks)
- [setLevelDat](../wiki/api/MinecraftWorld.md#setleveldat)
- [create](../wiki/api/MinecraftWorld.md#create)
- [getAllWorlds](../wiki/api/MinecraftWorld.md#getallworlds)
- [getPackFromManifest](../wiki/api/MinecraftWorld.md#getpackfrommanifest)

## Constructors

### constructor

• **new MinecraftWorld**(`filePath`): [`MinecraftWorld`](../wiki/api/MinecraftWorld.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filePath` | `string` |

#### Returns

[`MinecraftWorld`](../wiki/api/MinecraftWorld.md)

#### Defined in

[ts/app/types/world.ts:80](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L80)

## Properties

### filePath

• **filePath**: `string`

#### Defined in

[ts/app/types/world.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L57)

## Accessors

### BehaviorPacks

• `get` **BehaviorPacks**(): [`IBehaviorPack`](../wiki/api/IBehaviorPack.md)[]

#### Returns

[`IBehaviorPack`](../wiki/api/IBehaviorPack.md)[]

#### Defined in

[ts/app/types/world.ts:60](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L60)

___

### LevelDat

• `get` **LevelDat**(): `NbtFile`

#### Returns

`NbtFile`

#### Defined in

[ts/app/types/world.ts:74](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L74)

___

### Name

• `get` **Name**(): `string`

#### Returns

`string`

#### Defined in

[ts/app/types/world.ts:70](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L70)

___

### ResourcePacks

• `get` **ResourcePacks**(): [`IResourcePack`](../wiki/api/IResourcePack.md)[]

#### Returns

[`IResourcePack`](../wiki/api/IResourcePack.md)[]

#### Defined in

[ts/app/types/world.ts:65](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L65)

## Methods

### addManifest

▸ **addManifest**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

[ts/app/types/world.ts:240](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L240)

___

### addPack

▸ **addPack**(`pack`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `pack` | [`IBehaviorPack`](../wiki/api/IBehaviorPack.md) \| [`IResourcePack`](../wiki/api/IResourcePack.md) |

#### Returns

`void`

#### Defined in

[ts/app/types/world.ts:214](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L214)

___

### exportWorld

▸ **exportWorld**(`include_packs`, `type`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `include_packs` | `boolean` |
| `type` | ``"template"`` \| ``"world"`` |

#### Returns

`Promise`\<`void`\>

#### Defined in

[ts/app/types/world.ts:143](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L143)

___

### getPacks

▸ **getPacks**\<`T`\>(`type`): `T`[]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `IMinecraftPack` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | ``"behavior"`` \| ``"resource"`` |

#### Returns

`T`[]

#### Defined in

[ts/app/types/world.ts:180](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L180)

___

### setLevelDat

▸ **setLevelDat**(`v`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `v` | `Uint8Array` |

#### Returns

`void`

#### Defined in

[ts/app/types/world.ts:274](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L274)

___

### create

▸ **create**(`worldName`, `options`): `Promise`\<[`MinecraftWorld`](../wiki/api/MinecraftWorld.md)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `worldName` | `string` |
| `options` | [`INewWorldOptions`](../wiki/api/INewWorldOptions.md) |

#### Returns

`Promise`\<[`MinecraftWorld`](../wiki/api/MinecraftWorld.md)\>

#### Defined in

[ts/app/types/world.ts:84](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L84)

___

### getAllWorlds

▸ **getAllWorlds**(): [`MinecraftWorld`](../wiki/api/MinecraftWorld.md)[]

#### Returns

[`MinecraftWorld`](../wiki/api/MinecraftWorld.md)[]

#### Defined in

[ts/app/types/world.ts:132](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L132)

___

### getPackFromManifest

▸ **getPackFromManifest**(`filepath`): [`IBehaviorPack`](../wiki/api/IBehaviorPack.md) \| [`IResourcePack`](../wiki/api/IResourcePack.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |

#### Returns

[`IBehaviorPack`](../wiki/api/IBehaviorPack.md) \| [`IResourcePack`](../wiki/api/IResourcePack.md)

#### Defined in

[ts/app/types/world.ts:197](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/world.ts#L197)
