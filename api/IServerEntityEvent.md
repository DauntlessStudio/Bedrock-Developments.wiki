# Interface: IServerEntityEvent

## Table of contents

### Properties

- [add](../wiki/IServerEntityEvent#add)
- [emit\_vibration](../wiki/IServerEntityEvent#emit_vibration)
- [filters](../wiki/IServerEntityEvent#filters)
- [queue\_command](../wiki/IServerEntityEvent#queue_command)
- [randomize](../wiki/IServerEntityEvent#randomize)
- [remove](../wiki/IServerEntityEvent#remove)
- [sequence](../wiki/IServerEntityEvent#sequence)
- [set\_property](../wiki/IServerEntityEvent#set_property)
- [trigger](../wiki/IServerEntityEvent#trigger)
- [wheight](../wiki/IServerEntityEvent#wheight)

## Properties

### add

• `Optional` **add**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `component_groups` | `string`[] |

#### Defined in

[ts/app/types/server/entity.ts:202](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L202)

___

### emit\_vibration

• `Optional` **emit\_vibration**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `vibration` | `string` |

#### Defined in

[ts/app/types/server/entity.ts:209](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L209)

___

### filters

• `Optional` **filters**: [`IServerEntityFilters`](../wiki/IServerEntityFilters)

#### Defined in

[ts/app/types/server/entity.ts:208](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L208)

___

### queue\_command

• `Optional` **queue\_command**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `command` | `string` \| `string`[] |

#### Defined in

[ts/app/types/server/entity.ts:212](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L212)

___

### randomize

• `Optional` **randomize**: [`IServerEntityEvent`](../wiki/IServerEntityEvent)[]

#### Defined in

[ts/app/types/server/entity.ts:219](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L219)

___

### remove

• `Optional` **remove**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `component_groups` | `string`[] |

#### Defined in

[ts/app/types/server/entity.ts:205](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L205)

___

### sequence

• `Optional` **sequence**: [`IServerEntityEvent`](../wiki/IServerEntityEvent)[]

#### Defined in

[ts/app/types/server/entity.ts:220](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L220)

___

### set\_property

• `Optional` **set\_property**: `Object`

#### Index signature

▪ [key: [`Identifier`](../wiki/API#identifier)]: `string` \| `number` \| `boolean`

#### Defined in

[ts/app/types/server/entity.ts:215](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L215)

___

### trigger

• `Optional` **trigger**: `string` \| [`IServerEntityTrigger`](../wiki/IServerEntityTrigger)

#### Defined in

[ts/app/types/server/entity.ts:218](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L218)

___

### wheight

• `Optional` **wheight**: `number`

#### Defined in

[ts/app/types/server/entity.ts:221](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L221)
