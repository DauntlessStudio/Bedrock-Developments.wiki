# Interface: IClientGeometryBone

## Table of contents

### Properties

- [binding](../wiki/IClientGeometryBone#binding)
- [cubes](../wiki/IClientGeometryBone#cubes)
- [inflate](../wiki/IClientGeometryBone#inflate)
- [locators](../wiki/IClientGeometryBone#locators)
- [mirror](../wiki/IClientGeometryBone#mirror)
- [name](../wiki/IClientGeometryBone#name)
- [neverRender](../wiki/IClientGeometryBone#neverrender)
- [origin](../wiki/IClientGeometryBone#origin)
- [parent](../wiki/IClientGeometryBone#parent)
- [pivot](../wiki/IClientGeometryBone#pivot)
- [reset](../wiki/IClientGeometryBone#reset)
- [rotation](../wiki/IClientGeometryBone#rotation)
- [size](../wiki/IClientGeometryBone#size)
- [uv](../wiki/IClientGeometryBone#uv)

## Properties

### binding

• `Optional` **binding**: `string`

#### Defined in

[ts/app/types/client/geometry.ts:41](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L41)

___

### cubes

• `Optional` **cubes**: [`IClientGeometryCube`](../wiki/IClientGeometryCube)[]

#### Defined in

[ts/app/types/client/geometry.ts:57](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L57)

___

### inflate

• `Optional` **inflate**: `number`

#### Defined in

[ts/app/types/client/geometry.ts:42](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L42)

___

### locators

• `Optional` **locators**: `Record`\<`string`, [`MolangTripleArray`](../wiki/API#molangtriplearray) \| \{ `ignore_inherited_scale`: `boolean` ; `offset`: [`MolangTripleArray`](../wiki/API#molangtriplearray) ; `rotation`: [`MolangTripleArray`](../wiki/API#molangtriplearray)  }\>

#### Defined in

[ts/app/types/client/geometry.ts:40](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L40)

___

### mirror

• `Optional` **mirror**: `boolean`

#### Defined in

[ts/app/types/client/geometry.ts:43](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L43)

___

### name

• `Optional` **name**: `string`

#### Defined in

[ts/app/types/client/geometry.ts:37](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L37)

___

### neverRender

• `Optional` **neverRender**: `boolean`

#### Defined in

[ts/app/types/client/geometry.ts:48](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L48)

___

### origin

• `Optional` **origin**: [`MolangTripleArray`](../wiki/API#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:44](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L44)

___

### parent

• `Optional` **parent**: `string`

#### Defined in

[ts/app/types/client/geometry.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L39)

___

### pivot

• `Optional` **pivot**: [`MolangTripleArray`](../wiki/API#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:38](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L38)

___

### reset

• `Optional` **reset**: `boolean`

#### Defined in

[ts/app/types/client/geometry.ts:45](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L45)

___

### rotation

• `Optional` **rotation**: [`MolangTripleArray`](../wiki/API#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L46)

___

### size

• `Optional` **size**: [`MolangTripleArray`](../wiki/API#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:47](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L47)

___

### uv

• `Optional` **uv**: [`MolangDoubleArray`](../wiki/API#molangdoublearray) \| \{ `down`: [`IClientGeometryPerFaceUV`](../wiki/IClientGeometryPerFaceUV) ; `east`: [`IClientGeometryPerFaceUV`](../wiki/IClientGeometryPerFaceUV) ; `north`: [`IClientGeometryPerFaceUV`](../wiki/IClientGeometryPerFaceUV) ; `south`: [`IClientGeometryPerFaceUV`](../wiki/IClientGeometryPerFaceUV) ; `up`: [`IClientGeometryPerFaceUV`](../wiki/IClientGeometryPerFaceUV) ; `west`: [`IClientGeometryPerFaceUV`](../wiki/IClientGeometryPerFaceUV)  }

#### Defined in

[ts/app/types/client/geometry.ts:49](https://github.com/DauntlessStudio/Bedrock-Developments/blob/cb45097ff84a44d522c78529972e976f8bea037b/ts/app/types/client/geometry.ts#L49)
