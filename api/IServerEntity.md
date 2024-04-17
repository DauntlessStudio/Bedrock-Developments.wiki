# Interface: IServerEntity

## Implemented by

- [`ServerEntity`](../wiki/api/ServerEntity.md)

## Table of contents

### Properties

- [format\_version](../wiki/api/IServerEntity.md#format_version)
- [minecraft:entity](../wiki/api/IServerEntity.md#minecraft:entity)

## Properties

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Defined in

[ts/app/types/server/entity.ts:14](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/entity.ts#L14)

___

### minecraft:entity

• **minecraft:entity**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `component_groups?` | [`IServerEntityComponentGroups`](../wiki/api/IServerEntityComponentGroups.md) |
| `components` | [`IServerEntityComponents`](../wiki/api/IServerEntityComponents.md) |
| `description` | [`IServerEntityDescription`](../wiki/api/IServerEntityDescription.md) |
| `events` | [`IServerEntityEvents`](../wiki/api/IServerEntityEvents.md) |

#### Defined in

[ts/app/types/server/entity.ts:15](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/entity.ts#L15)
