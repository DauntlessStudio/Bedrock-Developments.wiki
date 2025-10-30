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

[ts/app/types/server/entity.ts:14](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/server/entity.ts#L14)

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

[ts/app/types/server/entity.ts:15](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/server/entity.ts#L15)
