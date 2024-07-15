# Interface: IClientACState

## Table of contents

### Properties

- [animations](../wiki/IClientACState#animations)
- [blend\_transition](../wiki/IClientACState#blend_transition)
- [blend\_via\_shortest\_path](../wiki/IClientACState#blend_via_shortest_path)
- [on\_entry](../wiki/IClientACState#on_entry)
- [on\_exit](../wiki/IClientACState#on_exit)
- [particle\_effects](../wiki/IClientACState#particle_effects)
- [sound\_effects](../wiki/IClientACState#sound_effects)
- [transitions](../wiki/IClientACState#transitions)
- [variables](../wiki/IClientACState#variables)

## Properties

### animations

• `Optional` **animations**: (`string` \| \{ `[key: string]`: `string`;  })[]

#### Defined in

[ts/app/types/client/animation_controller.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L24)

___

### blend\_transition

• `Optional` **blend\_transition**: `number`

#### Defined in

[ts/app/types/client/animation_controller.ts:27](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L27)

___

### blend\_via\_shortest\_path

• `Optional` **blend\_via\_shortest\_path**: `boolean`

#### Defined in

[ts/app/types/client/animation_controller.ts:28](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L28)

___

### on\_entry

• `Optional` **on\_entry**: `string`[]

#### Defined in

[ts/app/types/client/animation_controller.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L23)

___

### on\_exit

• `Optional` **on\_exit**: `string`[]

#### Defined in

[ts/app/types/client/animation_controller.ts:26](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L26)

___

### particle\_effects

• `Optional` **particle\_effects**: [`IClientACParticleEffects`](../wiki/IClientACParticleEffects)[]

#### Defined in

[ts/app/types/client/animation_controller.ts:29](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L29)

___

### sound\_effects

• `Optional` **sound\_effects**: [`IClientACSoundEffects`](../wiki/IClientACSoundEffects)[]

#### Defined in

[ts/app/types/client/animation_controller.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L30)

___

### transitions

• `Optional` **transitions**: \{ `[key: string]`: `string`;  }[]

#### Defined in

[ts/app/types/client/animation_controller.ts:25](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L25)

___

### variables

• `Optional` **variables**: `Object`

#### Index signature

▪ [key: `string`]: [`IClientACSoundVariable`](../wiki/IClientACSoundVariable)

#### Defined in

[ts/app/types/client/animation_controller.ts:31](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation_controller.ts#L31)
