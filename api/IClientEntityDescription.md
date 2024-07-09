# Interface: IClientEntityDescription

## Hierarchy

- **`IClientEntityDescription`**

  ↳ [`IClientAttachableDescription`](../wiki/IClientAttachableDescription)

## Table of contents

### Properties

- [animation\_controllers](../wiki/IClientEntityDescription#animation_controllers)
- [animations](../wiki/IClientEntityDescription#animations)
- [enable\_attachables](../wiki/IClientEntityDescription#enable_attachables)
- [geometry](../wiki/IClientEntityDescription#geometry)
- [held\_item\_ignores\_lightning](../wiki/IClientEntityDescription#held_item_ignores_lightning)
- [hide\_armor](../wiki/IClientEntityDescription#hide_armor)
- [identifier](../wiki/IClientEntityDescription#identifier)
- [materials](../wiki/IClientEntityDescription#materials)
- [min\_engine\_version](../wiki/IClientEntityDescription#min_engine_version)
- [particle\_effects](../wiki/IClientEntityDescription#particle_effects)
- [particle\_emitters](../wiki/IClientEntityDescription#particle_emitters)
- [render\_controllers](../wiki/IClientEntityDescription#render_controllers)
- [scripts](../wiki/IClientEntityDescription#scripts)
- [sound\_effects](../wiki/IClientEntityDescription#sound_effects)
- [spawn\_egg](../wiki/IClientEntityDescription#spawn_egg)
- [textures](../wiki/IClientEntityDescription#textures)

## Properties

### animation\_controllers

• `Optional` **animation\_controllers**: `Record`\<`string`, `string`\>[]

#### Defined in

[ts/app/types/client/entity.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L24)

___

### animations

• `Optional` **animations**: `Record`\<`string`, `string`\>

#### Defined in

[ts/app/types/client/entity.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L23)

___

### enable\_attachables

• `Optional` **enable\_attachables**: `boolean`

#### Defined in

[ts/app/types/client/entity.ts:27](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L27)

___

### geometry

• `Optional` **geometry**: `Record`\<`string`, \`geometry.$\{string}\`\>

#### Defined in

[ts/app/types/client/entity.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L21)

___

### held\_item\_ignores\_lightning

• `Optional` **held\_item\_ignores\_lightning**: `boolean`

#### Defined in

[ts/app/types/client/entity.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L28)

___

### hide\_armor

• `Optional` **hide\_armor**: `boolean`

#### Defined in

[ts/app/types/client/entity.ts:29](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L29)

___

### identifier

• **identifier**: \`$\{string}:$\{string}\`

#### Defined in

[ts/app/types/client/entity.ts:17](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L17)

___

### materials

• `Optional` **materials**: `Record`\<`string`, `string`\>

#### Defined in

[ts/app/types/client/entity.ts:19](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L19)

___

### min\_engine\_version

• `Optional` **min\_engine\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Defined in

[ts/app/types/client/entity.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L18)

___

### particle\_effects

• `Optional` **particle\_effects**: `Record`\<`string`, `string`\>

#### Defined in

[ts/app/types/client/entity.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L30)

___

### particle\_emitters

• `Optional` **particle\_emitters**: `Record`\<`string`, `string`\>

#### Defined in

[ts/app/types/client/entity.ts:31](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L31)

___

### render\_controllers

• `Optional` **render\_controllers**: [`MolangOption`](../wiki/API#molangoption)[]

#### Defined in

[ts/app/types/client/entity.ts:25](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L25)

___

### scripts

• `Optional` **scripts**: [`IClientEntityScripts`](../wiki/IClientEntityScripts)

#### Defined in

[ts/app/types/client/entity.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L22)

___

### sound\_effects

• `Optional` **sound\_effects**: `Record`\<`string`, `string`\>

#### Defined in

[ts/app/types/client/entity.ts:32](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L32)

___

### spawn\_egg

• `Optional` **spawn\_egg**: [`IClientEntitySpawnEgg`](../wiki/IClientEntitySpawnEgg)

#### Defined in

[ts/app/types/client/entity.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L26)

___

### textures

• `Optional` **textures**: `Record`\<`string`, \`textures/$\{string}\`\>

#### Defined in

[ts/app/types/client/entity.ts:20](https://github.com/DauntlessStudio/Bedrock-Developments/blob/5d279618da99676280f68d96a67c7e469f9b2dd2/ts/app/types/client/entity.ts#L20)
