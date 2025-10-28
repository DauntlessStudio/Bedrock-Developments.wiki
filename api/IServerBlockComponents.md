# Interface: IServerBlockComponents

## Indexable

▪ [key: `string`]: `any`

## Table of contents

### Properties

- [minecraft:collision\_box](../wiki/IServerBlockComponents#minecraft:collision_box)
- [minecraft:crafting\_table](../wiki/IServerBlockComponents#minecraft:crafting_table)
- [minecraft:destructible\_by\_explosion](../wiki/IServerBlockComponents#minecraft:destructible_by_explosion)
- [minecraft:destructible\_by\_mining](../wiki/IServerBlockComponents#minecraft:destructible_by_mining)
- [minecraft:display\_name](../wiki/IServerBlockComponents#minecraft:display_name)
- [minecraft:flammable](../wiki/IServerBlockComponents#minecraft:flammable)
- [minecraft:friction](../wiki/IServerBlockComponents#minecraft:friction)
- [minecraft:geometry](../wiki/IServerBlockComponents#minecraft:geometry)
- [minecraft:light\_dampening](../wiki/IServerBlockComponents#minecraft:light_dampening)
- [minecraft:light\_emission](../wiki/IServerBlockComponents#minecraft:light_emission)
- [minecraft:loot](../wiki/IServerBlockComponents#minecraft:loot)
- [minecraft:map\_color](../wiki/IServerBlockComponents#minecraft:map_color)
- [minecraft:material\_instances](../wiki/IServerBlockComponents#minecraft:material_instances)
- [minecraft:placement\_filter](../wiki/IServerBlockComponents#minecraft:placement_filter)
- [minecraft:selection\_box](../wiki/IServerBlockComponents#minecraft:selection_box)
- [minecraft:transformation](../wiki/IServerBlockComponents#minecraft:transformation)

## Properties

### minecraft:collision\_box

• `Optional` **minecraft:collision\_box**: `boolean` \| \{ `origin`: [`MolangTripleArray`](../wiki/API#molangtriplearray) ; `size`: [`MolangTripleArray`](../wiki/API#molangtriplearray)  }

#### Defined in

[ts/app/types/server/blocks.ts:37](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L37)

___

### minecraft:crafting\_table

• `Optional` **minecraft:crafting\_table**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `crafting_tags` | `string`[] |
| `table_name` | `string` |

#### Defined in

[ts/app/types/server/blocks.ts:41](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L41)

___

### minecraft:destructible\_by\_explosion

• `Optional` **minecraft:destructible\_by\_explosion**: `boolean` \| \{ `explosion_resistance`: `number`  }

#### Defined in

[ts/app/types/server/blocks.ts:45](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L45)

___

### minecraft:destructible\_by\_mining

• `Optional` **minecraft:destructible\_by\_mining**: `boolean` \| \{ `seconds_to_destroy`: `number`  }

#### Defined in

[ts/app/types/server/blocks.ts:48](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L48)

___

### minecraft:display\_name

• `Optional` **minecraft:display\_name**: `string`

#### Defined in

[ts/app/types/server/blocks.ts:55](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L55)

___

### minecraft:flammable

• `Optional` **minecraft:flammable**: `boolean` \| \{ `catch_chance_multiplier`: `number` ; `destroy_chance_multiplier`: `number`  }

#### Defined in

[ts/app/types/server/blocks.ts:51](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L51)

___

### minecraft:friction

• `Optional` **minecraft:friction**: `number`

#### Defined in

[ts/app/types/server/blocks.ts:56](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L56)

___

### minecraft:geometry

• `Optional` **minecraft:geometry**: \`geometry.$\{string}\` \| \{ `bone_visibility?`: \{ `[key: string]`: `boolean` \| `string`;  } ; `identifier`: \`geometry.$\{string}\`  }

#### Defined in

[ts/app/types/server/blocks.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L57)

___

### minecraft:light\_dampening

• `Optional` **minecraft:light\_dampening**: `number`

#### Defined in

[ts/app/types/server/blocks.ts:63](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L63)

___

### minecraft:light\_emission

• `Optional` **minecraft:light\_emission**: `number`

#### Defined in

[ts/app/types/server/blocks.ts:64](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L64)

___

### minecraft:loot

• `Optional` **minecraft:loot**: `string`

#### Defined in

[ts/app/types/server/blocks.ts:65](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L65)

___

### minecraft:map\_color

• `Optional` **minecraft:map\_color**: `string` \| [`MolangTripleArray`](../wiki/API#molangtriplearray)

#### Defined in

[ts/app/types/server/blocks.ts:66](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L66)

___

### minecraft:material\_instances

• `Optional` **minecraft:material\_instances**: `Object`

#### Index signature

▪ [key: `string`]: [`IServerBlockMaterialInstance`](../wiki/IServerBlockMaterialInstance)

#### Type declaration

| Name | Type |
| :------ | :------ |
| `*` | [`IServerBlockMaterialInstance`](../wiki/IServerBlockMaterialInstance) |

#### Defined in

[ts/app/types/server/blocks.ts:67](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L67)

___

### minecraft:placement\_filter

• `Optional` **minecraft:placement\_filter**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `conditions` | \{ `allowed_faces?`: ``"up"`` \| ``"down"`` \| ``"north"`` \| ``"east"`` \| ``"south"`` \| ``"west"`` \| ``"side"``[] ; `block_filter?`: \`$\{string}:$\{string}\` \| \{ `tags`: `string`  }[]  }[] |

#### Defined in

[ts/app/types/server/blocks.ts:71](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L71)

___

### minecraft:selection\_box

• `Optional` **minecraft:selection\_box**: `boolean` \| \{ `origin`: [`MolangTripleArray`](../wiki/API#molangtriplearray) ; `size`: [`MolangTripleArray`](../wiki/API#molangtriplearray)  }

#### Defined in

[ts/app/types/server/blocks.ts:79](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L79)

___

### minecraft:transformation

• `Optional` **minecraft:transformation**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `rotation?` | [`MolangTripleArray`](../wiki/API#molangtriplearray) |
| `scale?` | [`MolangTripleArray`](../wiki/API#molangtriplearray) |
| `translation?` | [`MolangTripleArray`](../wiki/API#molangtriplearray) |

#### Defined in

[ts/app/types/server/blocks.ts:83](https://github.com/DauntlessStudio/Bedrock-Developments/blob/c505d75462736a143fbf91d5640eccbb27f2008f/ts/app/types/server/blocks.ts#L83)
