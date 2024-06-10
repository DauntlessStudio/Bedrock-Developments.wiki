# Interface: IClientAttachableDescription

## Hierarchy

- [`IClientEntityDescription`](../wiki/IClientEntityDescription)

  ↳ **`IClientAttachableDescription`**

## Table of contents

### Properties

- [animation\_controllers](../wiki/IClientAttachableDescription#animation_controllers)
- [animations](../wiki/IClientAttachableDescription#animations)
- [enable\_attachables](../wiki/IClientAttachableDescription#enable_attachables)
- [geometry](../wiki/IClientAttachableDescription#geometry)
- [held\_item\_ignores\_lightning](../wiki/IClientAttachableDescription#held_item_ignores_lightning)
- [hide\_armor](../wiki/IClientAttachableDescription#hide_armor)
- [identifier](../wiki/IClientAttachableDescription#identifier)
- [item](../wiki/IClientAttachableDescription#item)
- [materials](../wiki/IClientAttachableDescription#materials)
- [min\_engine\_version](../wiki/IClientAttachableDescription#min_engine_version)
- [particle\_effects](../wiki/IClientAttachableDescription#particle_effects)
- [particle\_emitters](../wiki/IClientAttachableDescription#particle_emitters)
- [render\_controllers](../wiki/IClientAttachableDescription#render_controllers)
- [scripts](../wiki/IClientAttachableDescription#scripts)
- [sound\_effects](../wiki/IClientAttachableDescription#sound_effects)
- [spawn\_egg](../wiki/IClientAttachableDescription#spawn_egg)
- [textures](../wiki/IClientAttachableDescription#textures)

## Properties

### animation\_controllers

• `Optional` **animation\_controllers**: `Record`\<`string`, `string`\>[]

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[animation_controllers](../wiki/IClientEntityDescription#animation_controllers)

#### Defined in

[ts/app/types/client/entity.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L24)

___

### animations

• `Optional` **animations**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[animations](../wiki/IClientEntityDescription#animations)

#### Defined in

[ts/app/types/client/entity.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L23)

___

### enable\_attachables

• `Optional` **enable\_attachables**: `boolean`

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[enable_attachables](../wiki/IClientEntityDescription#enable_attachables)

#### Defined in

[ts/app/types/client/entity.ts:27](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L27)

___

### geometry

• `Optional` **geometry**: `Record`\<`string`, \`geometry.$\{string}\`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[geometry](../wiki/IClientEntityDescription#geometry)

#### Defined in

[ts/app/types/client/entity.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L21)

___

### held\_item\_ignores\_lightning

• `Optional` **held\_item\_ignores\_lightning**: `boolean`

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[held_item_ignores_lightning](../wiki/IClientEntityDescription#held_item_ignores_lightning)

#### Defined in

[ts/app/types/client/entity.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L28)

___

### hide\_armor

• `Optional` **hide\_armor**: `boolean`

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[hide_armor](../wiki/IClientEntityDescription#hide_armor)

#### Defined in

[ts/app/types/client/entity.ts:29](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L29)

___

### identifier

• **identifier**: \`$\{string}:$\{string}\`

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[identifier](../wiki/IClientEntityDescription#identifier)

#### Defined in

[ts/app/types/client/entity.ts:17](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L17)

___

### item

• `Optional` **item**: `Object`

#### Index signature

▪ [key: [`Identifier`](../wiki/API#identifier)]: `string`

#### Defined in

[ts/app/types/client/attachable.ts:15](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/attachable.ts#L15)

___

### materials

• `Optional` **materials**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[materials](../wiki/IClientEntityDescription#materials)

#### Defined in

[ts/app/types/client/entity.ts:19](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L19)

___

### min\_engine\_version

• `Optional` **min\_engine\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[min_engine_version](../wiki/IClientEntityDescription#min_engine_version)

#### Defined in

[ts/app/types/client/entity.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L18)

___

### particle\_effects

• `Optional` **particle\_effects**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[particle_effects](../wiki/IClientEntityDescription#particle_effects)

#### Defined in

[ts/app/types/client/entity.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L30)

___

### particle\_emitters

• `Optional` **particle\_emitters**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[particle_emitters](../wiki/IClientEntityDescription#particle_emitters)

#### Defined in

[ts/app/types/client/entity.ts:31](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L31)

___

### render\_controllers

• `Optional` **render\_controllers**: [`MolangOption`](../wiki/API#molangoption)[]

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[render_controllers](../wiki/IClientEntityDescription#render_controllers)

#### Defined in

[ts/app/types/client/entity.ts:25](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L25)

___

### scripts

• `Optional` **scripts**: [`IClientEntityScripts`](../wiki/IClientEntityScripts)

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[scripts](../wiki/IClientEntityDescription#scripts)

#### Defined in

[ts/app/types/client/entity.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L22)

___

### sound\_effects

• `Optional` **sound\_effects**: `Record`\<`string`, `string`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[sound_effects](../wiki/IClientEntityDescription#sound_effects)

#### Defined in

[ts/app/types/client/entity.ts:32](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L32)

___

### spawn\_egg

• `Optional` **spawn\_egg**: [`IClientEntitySpawnEgg`](../wiki/IClientEntitySpawnEgg)

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[spawn_egg](../wiki/IClientEntityDescription#spawn_egg)

#### Defined in

[ts/app/types/client/entity.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L26)

___

### textures

• `Optional` **textures**: `Record`\<`string`, \`textures/$\{string}\`\>

#### Inherited from

[IClientEntityDescription](../wiki/IClientEntityDescription).[textures](../wiki/IClientEntityDescription#textures)

#### Defined in

[ts/app/types/client/entity.ts:20](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/client/entity.ts#L20)
