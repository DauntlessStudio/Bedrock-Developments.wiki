# Interface: IClientAttachableDescription

## Hierarchy

- [`IClientEntityDescription`](../wiki/api/IClientEntityDescription.md)

  ↳ **`IClientAttachableDescription`**

## Table of contents

### Properties

- [animation\_controllers](../wiki/api/IClientAttachableDescription.md#animation_controllers)
- [animations](../wiki/api/IClientAttachableDescription.md#animations)
- [enable\_attachables](../wiki/api/IClientAttachableDescription.md#enable_attachables)
- [geometry](../wiki/api/IClientAttachableDescription.md#geometry)
- [held\_item\_ignores\_lightning](../wiki/api/IClientAttachableDescription.md#held_item_ignores_lightning)
- [hide\_armor](../wiki/api/IClientAttachableDescription.md#hide_armor)
- [identifier](../wiki/api/IClientAttachableDescription.md#identifier)
- [item](../wiki/api/IClientAttachableDescription.md#item)
- [materials](../wiki/api/IClientAttachableDescription.md#materials)
- [min\_engine\_version](../wiki/api/IClientAttachableDescription.md#min_engine_version)
- [particle\_effects](../wiki/api/IClientAttachableDescription.md#particle_effects)
- [particle\_emitters](../wiki/api/IClientAttachableDescription.md#particle_emitters)
- [render\_controllers](../wiki/api/IClientAttachableDescription.md#render_controllers)
- [scripts](../wiki/api/IClientAttachableDescription.md#scripts)
- [sound\_effects](../wiki/api/IClientAttachableDescription.md#sound_effects)
- [spawn\_egg](../wiki/api/IClientAttachableDescription.md#spawn_egg)
- [textures](../wiki/api/IClientAttachableDescription.md#textures)

## Properties

### animation\_controllers

• `Optional` **animation\_controllers**: `Record`\<`string`, `string`\>[]

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[animation_controllers](../wiki/api/IClientEntityDescription.md#animation_controllers)

#### Defined in

[ts/app/types/client/entity.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L24)

___

### animations

• `Optional` **animations**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[animations](../wiki/api/IClientEntityDescription.md#animations)

#### Defined in

[ts/app/types/client/entity.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L23)

___

### enable\_attachables

• `Optional` **enable\_attachables**: `boolean`

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[enable_attachables](../wiki/api/IClientEntityDescription.md#enable_attachables)

#### Defined in

[ts/app/types/client/entity.ts:27](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L27)

___

### geometry

• `Optional` **geometry**: `Record`\<`string`, \`geometry.$\{string}\`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[geometry](../wiki/api/IClientEntityDescription.md#geometry)

#### Defined in

[ts/app/types/client/entity.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L21)

___

### held\_item\_ignores\_lightning

• `Optional` **held\_item\_ignores\_lightning**: `boolean`

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[held_item_ignores_lightning](../wiki/api/IClientEntityDescription.md#held_item_ignores_lightning)

#### Defined in

[ts/app/types/client/entity.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L28)

___

### hide\_armor

• `Optional` **hide\_armor**: `boolean`

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[hide_armor](../wiki/api/IClientEntityDescription.md#hide_armor)

#### Defined in

[ts/app/types/client/entity.ts:29](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L29)

___

### identifier

• **identifier**: \`$\{string}:$\{string}\`

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[identifier](../wiki/api/IClientEntityDescription.md#identifier)

#### Defined in

[ts/app/types/client/entity.ts:17](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L17)

___

### item

• `Optional` **item**: `Object`

#### Index signature

▪ [key: [`Identifier`](../wiki/api/Home.md#identifier)]: `string`

#### Defined in

[ts/app/types/client/attachable.ts:15](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/attachable.ts#L15)

___

### materials

• `Optional` **materials**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[materials](../wiki/api/IClientEntityDescription.md#materials)

#### Defined in

[ts/app/types/client/entity.ts:19](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L19)

___

### min\_engine\_version

• `Optional` **min\_engine\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[min_engine_version](../wiki/api/IClientEntityDescription.md#min_engine_version)

#### Defined in

[ts/app/types/client/entity.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L18)

___

### particle\_effects

• `Optional` **particle\_effects**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[particle_effects](../wiki/api/IClientEntityDescription.md#particle_effects)

#### Defined in

[ts/app/types/client/entity.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L30)

___

### particle\_emitters

• `Optional` **particle\_emitters**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[particle_emitters](../wiki/api/IClientEntityDescription.md#particle_emitters)

#### Defined in

[ts/app/types/client/entity.ts:31](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L31)

___

### render\_controllers

• `Optional` **render\_controllers**: [`MolangOption`](../wiki/api/Home.md#molangoption)[]

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[render_controllers](../wiki/api/IClientEntityDescription.md#render_controllers)

#### Defined in

[ts/app/types/client/entity.ts:25](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L25)

___

### scripts

• `Optional` **scripts**: [`IClientEntityScripts`](../wiki/api/IClientEntityScripts.md)

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[scripts](../wiki/api/IClientEntityDescription.md#scripts)

#### Defined in

[ts/app/types/client/entity.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L22)

___

### sound\_effects

• `Optional` **sound\_effects**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[sound_effects](../wiki/api/IClientEntityDescription.md#sound_effects)

#### Defined in

[ts/app/types/client/entity.ts:32](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L32)

___

### spawn\_egg

• `Optional` **spawn\_egg**: [`IClientEntitySpawnEgg`](../wiki/api/IClientEntitySpawnEgg.md)

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[spawn_egg](../wiki/api/IClientEntityDescription.md#spawn_egg)

#### Defined in

[ts/app/types/client/entity.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L26)

___

### textures

• `Optional` **textures**: `Record`\<`string`, \`textures/$\{string}\`\>

#### Inherited from

[IClientEntityDescription](../wiki/api/IClientEntityDescription.md).[textures](../wiki/api/IClientEntityDescription.md#textures)

#### Defined in

[ts/app/types/client/entity.ts:20](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/entity.ts#L20)
