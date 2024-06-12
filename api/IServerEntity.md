# Interface: IServerEntity

## Implemented by

- [`ServerEntity`](../wiki/ServerEntity)

## Table of contents

### Properties

- [format\_version](../wiki/IServerEntity#format_version)
- [minecraft:entity](../wiki/IServerEntity#minecraft:entity)

## Properties

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Defined in

[ts/app/types/server/entity.ts:14](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/entity.ts#L14)

___

### minecraft:entity

• **minecraft:entity**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `component_groups?` | [`IServerEntityComponentGroups`](../wiki/IServerEntityComponentGroups) |
| `components` | [`IServerEntityComponents`](../wiki/IServerEntityComponents) |
| `description` | [`IServerEntityDescription`](../wiki/IServerEntityDescription) |
| `events` | [`IServerEntityEvents`](../wiki/IServerEntityEvents) |

#### Defined in

[ts/app/types/server/entity.ts:15](https://github.com/DauntlessStudio/Bedrock-Developments/blob/a3ca0937a7624854a18d39318f2bed6538047d6d/ts/app/types/server/entity.ts#L15)
