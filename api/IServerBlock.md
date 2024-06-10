# Interface: IServerBlock

## Implemented by

- [`ServerBlock`](../wiki/ServerBlock)

## Table of contents

### Properties

- [format\_version](../wiki/IServerBlock#format_version)
- [minecraft:block](../wiki/IServerBlock#minecraft:block)

## Properties

### format\_version

• **format\_version**: \`$\{number}.$\{number}.$\{number}\`

#### Defined in

[ts/app/types/server/blocks.ts:8](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/blocks.ts#L8)

___

### minecraft:block

• **minecraft:block**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `components` | [`IServerBlockComponents`](../wiki/IServerBlockComponents) |
| `description` | [`IServerBlockDescription`](../wiki/IServerBlockDescription) |
| `permutations?` | \{ `components`: [`IServerBlockComponents`](../wiki/IServerBlockComponents) ; `condition`: `string`  }[] |

#### Defined in

[ts/app/types/server/blocks.ts:9](https://github.com/DauntlessStudio/Bedrock-Developments/blob/0f35758ef63e2d744ecee621c68b6aae7aa1b22e/ts/app/types/server/blocks.ts#L9)
