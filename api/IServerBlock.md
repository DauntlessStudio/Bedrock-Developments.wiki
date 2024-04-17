# Interface: IServerBlock

## Implemented by

- [`ServerBlock`](../wiki/api/ServerBlock.md)

## Table of contents

### Properties

- [format\_version](../wiki/api/IServerBlock.md#format_version)
- [minecraft:block](../wiki/api/IServerBlock.md#minecraft:block)

## Properties

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Defined in

[ts/app/types/server/blocks.ts:8](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L8)

___

### minecraft:block

• **minecraft:block**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `components` | [`IServerBlockComponents`](../wiki/api/IServerBlockComponents.md) |
| `description` | [`IServerBlockDescription`](../wiki/api/IServerBlockDescription.md) |
| `permutations?` | \{ `components`: [`IServerBlockComponents`](../wiki/api/IServerBlockComponents.md) ; `condition`: `string`  }[] |

#### Defined in

[ts/app/types/server/blocks.ts:9](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/server/blocks.ts#L9)
