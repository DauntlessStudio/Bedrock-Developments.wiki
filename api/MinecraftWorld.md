# Class: MinecraftWorld

## Table of contents

### Constructors

- [constructor](../wiki/MinecraftWorld#constructor)

### Properties

- [filePath](../wiki/MinecraftWorld#filepath)

### Accessors

- [BehaviorPacks](../wiki/MinecraftWorld#behaviorpacks)
- [LevelDat](../wiki/MinecraftWorld#leveldat)
- [Name](../wiki/MinecraftWorld#name)
- [ResourcePacks](../wiki/MinecraftWorld#resourcepacks)

### Methods

- [addManifest](../wiki/MinecraftWorld#addmanifest)
- [addPack](../wiki/MinecraftWorld#addpack)
- [exportWorld](../wiki/MinecraftWorld#exportworld)
- [getPacks](../wiki/MinecraftWorld#getpacks)
- [setLevelDat](../wiki/MinecraftWorld#setleveldat)
- [create](../wiki/MinecraftWorld#create)
- [getAllWorlds](../wiki/MinecraftWorld#getallworlds)
- [getPackFromManifest](../wiki/MinecraftWorld#getpackfrommanifest)

## Constructors

### constructor

• **new MinecraftWorld**(`filePath`): [`MinecraftWorld`](../wiki/MinecraftWorld)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filePath` | `string` |

#### Returns

[`MinecraftWorld`](../wiki/MinecraftWorld)

#### Defined in

[ts/app/types/world.ts:80](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L80)

## Properties

### filePath

• **filePath**: `string`

#### Defined in

[ts/app/types/world.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L57)

## Accessors

### BehaviorPacks

• `get` **BehaviorPacks**(): [`IBehaviorPack`](../wiki/IBehaviorPack)[]

#### Returns

[`IBehaviorPack`](../wiki/IBehaviorPack)[]

#### Defined in

[ts/app/types/world.ts:60](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L60)

___

### LevelDat

• `get` **LevelDat**(): `NbtFile`

#### Returns

`NbtFile`

#### Defined in

[ts/app/types/world.ts:74](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L74)

___

### Name

• `get` **Name**(): `string`

#### Returns

`string`

#### Defined in

[ts/app/types/world.ts:70](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L70)

___

### ResourcePacks

• `get` **ResourcePacks**(): [`IResourcePack`](../wiki/IResourcePack)[]

#### Returns

[`IResourcePack`](../wiki/IResourcePack)[]

#### Defined in

[ts/app/types/world.ts:65](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L65)

## Methods

### addManifest

▸ **addManifest**(): `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

#### Defined in

[ts/app/types/world.ts:240](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L240)

___

### addPack

▸ **addPack**(`pack`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `pack` | [`IBehaviorPack`](../wiki/IBehaviorPack) \| [`IResourcePack`](../wiki/IResourcePack) |

#### Returns

`void`

#### Defined in

[ts/app/types/world.ts:214](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L214)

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

[ts/app/types/world.ts:143](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L143)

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

[ts/app/types/world.ts:180](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L180)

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

[ts/app/types/world.ts:274](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L274)

___

### create

▸ **create**(`worldName`, `options`): `Promise`\<[`MinecraftWorld`](../wiki/MinecraftWorld)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `worldName` | `string` |
| `options` | [`INewWorldOptions`](../wiki/INewWorldOptions) |

#### Returns

`Promise`\<[`MinecraftWorld`](../wiki/MinecraftWorld)\>

#### Defined in

[ts/app/types/world.ts:84](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L84)

___

### getAllWorlds

▸ **getAllWorlds**(): [`MinecraftWorld`](../wiki/MinecraftWorld)[]

#### Returns

[`MinecraftWorld`](../wiki/MinecraftWorld)[]

#### Defined in

[ts/app/types/world.ts:132](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L132)

___

### getPackFromManifest

▸ **getPackFromManifest**(`filepath`): [`IBehaviorPack`](../wiki/IBehaviorPack) \| [`IResourcePack`](../wiki/IResourcePack)

#### Parameters

| Name | Type |
| :------ | :------ |
| `filepath` | `string` |

#### Returns

[`IBehaviorPack`](../wiki/IBehaviorPack) \| [`IResourcePack`](../wiki/IResourcePack)

#### Defined in

[ts/app/types/world.ts:197](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/world.ts#L197)
