# Interface: IClientAnimationAnim

## Table of contents

### Properties

- [anim\_time\_update](../wiki/api/IClientAnimationAnim.md#anim_time_update)
- [animation\_length](../wiki/api/IClientAnimationAnim.md#animation_length)
- [blend\_weight](../wiki/api/IClientAnimationAnim.md#blend_weight)
- [bones](../wiki/api/IClientAnimationAnim.md#bones)
- [loop](../wiki/api/IClientAnimationAnim.md#loop)
- [loop\_delay](../wiki/api/IClientAnimationAnim.md#loop_delay)
- [override\_previous\_animation](../wiki/api/IClientAnimationAnim.md#override_previous_animation)
- [particle\_effects](../wiki/api/IClientAnimationAnim.md#particle_effects)
- [sound\_effects](../wiki/api/IClientAnimationAnim.md#sound_effects)
- [start\_delay](../wiki/api/IClientAnimationAnim.md#start_delay)
- [timeline](../wiki/api/IClientAnimationAnim.md#timeline)

## Properties

### anim\_time\_update

• `Optional` **anim\_time\_update**: `string`

#### Defined in

[ts/app/types/client/animation.ts:18](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L18)

___

### animation\_length

• `Optional` **animation\_length**: `number`

#### Defined in

[ts/app/types/client/animation.ts:17](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L17)

___

### blend\_weight

• `Optional` **blend\_weight**: `string`

#### Defined in

[ts/app/types/client/animation.ts:19](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L19)

___

### bones

• `Optional` **bones**: `Object`

#### Index signature

▪ [key: `string`]: [`IClientAnimationBone`](../wiki/api/IClientAnimationBone.md)

#### Defined in

[ts/app/types/client/animation.ts:33](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L33)

___

### loop

• `Optional` **loop**: `boolean` \| ``"hold_on_last_frame"``

#### Defined in

[ts/app/types/client/animation.ts:20](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L20)

___

### loop\_delay

• `Optional` **loop\_delay**: `string`

#### Defined in

[ts/app/types/client/animation.ts:21](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L21)

___

### override\_previous\_animation

• `Optional` **override\_previous\_animation**: `boolean`

#### Defined in

[ts/app/types/client/animation.ts:23](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L23)

___

### particle\_effects

• `Optional` **particle\_effects**: `Object`

#### Index signature

▪ [key: \`$\{number}\`]: [`IClientACParticleEffects`](../wiki/api/IClientACParticleEffects.md)

#### Defined in

[ts/app/types/client/animation.ts:27](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L27)

___

### sound\_effects

• `Optional` **sound\_effects**: `Object`

#### Index signature

▪ [key: \`$\{number}\`]: [`IClientACSoundEffects`](../wiki/api/IClientACSoundEffects.md)

#### Defined in

[ts/app/types/client/animation.ts:30](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L30)

___

### start\_delay

• `Optional` **start\_delay**: `string`

#### Defined in

[ts/app/types/client/animation.ts:22](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L22)

___

### timeline

• `Optional` **timeline**: `Object`

#### Index signature

▪ [key: \`$\{number}\`]: `string`[]

#### Defined in

[ts/app/types/client/animation.ts:24](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/animation.ts#L24)
