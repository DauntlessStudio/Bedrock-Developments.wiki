# Interface: IServerEntityDescription

## Table of contents

### Properties

- [animations](../wiki/IServerEntityDescription#animations)
- [identifier](../wiki/IServerEntityDescription#identifier)
- [is\_experimental](../wiki/IServerEntityDescription#is_experimental)
- [is\_spawnable](../wiki/IServerEntityDescription#is_spawnable)
- [is\_summonable](../wiki/IServerEntityDescription#is_summonable)
- [properties](../wiki/IServerEntityDescription#properties)
- [runtime\_identifier](../wiki/IServerEntityDescription#runtime_identifier)
- [scripts](../wiki/IServerEntityDescription#scripts)

## Properties

### animations

• `Optional` **animations**: `Object`

#### Index signature

▪ [key: `string`]: [`ServerAnimationName`](../wiki/API#serveranimationname) \| [`ServerACName`](../wiki/API#serveracname)

#### Defined in

[ts/app/types/server/entity.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L30)

___

### identifier

• **identifier**: \`$\{string}:$\{string}\`

#### Defined in

[ts/app/types/server/entity.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L24)

___

### is\_experimental

• **is\_experimental**: `boolean`

#### Defined in

[ts/app/types/server/entity.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L28)

___

### is\_spawnable

• **is\_spawnable**: `boolean`

#### Defined in

[ts/app/types/server/entity.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L26)

___

### is\_summonable

• **is\_summonable**: `boolean`

#### Defined in

[ts/app/types/server/entity.ts:27](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L27)

___

### properties

• `Optional` **properties**: [`IServerEntityProperties`](../wiki/IServerEntityProperties)

#### Defined in

[ts/app/types/server/entity.ts:29](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L29)

___

### runtime\_identifier

• `Optional` **runtime\_identifier**: \`$\{string}:$\{string}\`

#### Defined in

[ts/app/types/server/entity.ts:25](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L25)

___

### scripts

• `Optional` **scripts**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `animate?` | (`string` \| \{ `[key: string]`: `string`;  })[] |

#### Defined in

[ts/app/types/server/entity.ts:33](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/server/entity.ts#L33)
