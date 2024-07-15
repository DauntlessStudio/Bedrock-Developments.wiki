# Interface: IClientAnimationBone

## Table of contents

### Properties

- [position](../wiki/IClientAnimationBone#position)
- [relative\_to](../wiki/IClientAnimationBone#relative_to)
- [rotation](../wiki/IClientAnimationBone#rotation)
- [scale](../wiki/IClientAnimationBone#scale)

## Properties

### position

• `Optional` **position**: [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `[key: `${number}`]`: [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `lerp_mode?`: `string` ; `post?`: [`MolangTripleArray`](../wiki/API#molangtriplearray) ; `pre?`: [`MolangTripleArray`](../wiki/API#molangtriplearray)  };  }

#### Defined in

[ts/app/types/client/animation.ts:42](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation.ts#L42)

___

### relative\_to

• `Optional` **relative\_to**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `rotation` | `string` |

#### Defined in

[ts/app/types/client/animation.ts:48](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation.ts#L48)

___

### rotation

• `Optional` **rotation**: [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `[key: `${number}`]`: [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `lerp_mode?`: `string` ; `post?`: [`MolangTripleArray`](../wiki/API#molangtriplearray) ; `pre?`: [`MolangTripleArray`](../wiki/API#molangtriplearray)  };  }

#### Defined in

[ts/app/types/client/animation.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation.ts#L39)

___

### scale

• `Optional` **scale**: [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `[key: `${number}`]`: [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `lerp_mode?`: `string` ; `post?`: [`MolangTripleArray`](../wiki/API#molangtriplearray) ; `pre?`: [`MolangTripleArray`](../wiki/API#molangtriplearray)  };  }

#### Defined in

[ts/app/types/client/animation.ts:45](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/client/animation.ts#L45)
