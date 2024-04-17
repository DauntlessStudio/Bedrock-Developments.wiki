# Interface: IClientGeometryBone

## Table of contents

### Properties

- [binding](../wiki/api/IClientGeometryBone.md#binding)
- [cubes](../wiki/api/IClientGeometryBone.md#cubes)
- [inflate](../wiki/api/IClientGeometryBone.md#inflate)
- [locators](../wiki/api/IClientGeometryBone.md#locators)
- [mirror](../wiki/api/IClientGeometryBone.md#mirror)
- [name](../wiki/api/IClientGeometryBone.md#name)
- [origin](../wiki/api/IClientGeometryBone.md#origin)
- [parent](../wiki/api/IClientGeometryBone.md#parent)
- [pivot](../wiki/api/IClientGeometryBone.md#pivot)
- [reset](../wiki/api/IClientGeometryBone.md#reset)
- [rotation](../wiki/api/IClientGeometryBone.md#rotation)
- [size](../wiki/api/IClientGeometryBone.md#size)
- [uv](../wiki/api/IClientGeometryBone.md#uv)

## Properties

### binding

• `Optional` **binding**: `string`

#### Defined in

[ts/app/types/client/geometry.ts:41](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L41)

___

### cubes

• `Optional` **cubes**: [`IClientGeometryCube`](../wiki/api/IClientGeometryCube.md)[]

#### Defined in

[ts/app/types/client/geometry.ts:56](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L56)

___

### inflate

• `Optional` **inflate**: `number`

#### Defined in

[ts/app/types/client/geometry.ts:42](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L42)

___

### locators

• `Optional` **locators**: `Record`\<`string`, [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray) \| \{ `ignore_inherited_scale`: `boolean` ; `offset`: [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray) ; `rotation`: [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray)  }\>

#### Defined in

[ts/app/types/client/geometry.ts:40](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L40)

___

### mirror

• `Optional` **mirror**: `boolean`

#### Defined in

[ts/app/types/client/geometry.ts:43](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L43)

___

### name

• `Optional` **name**: `string`

#### Defined in

[ts/app/types/client/geometry.ts:37](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L37)

___

### origin

• `Optional` **origin**: [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:44](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L44)

___

### parent

• `Optional` **parent**: `string`

#### Defined in

[ts/app/types/client/geometry.ts:39](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L39)

___

### pivot

• `Optional` **pivot**: [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:38](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L38)

___

### reset

• `Optional` **reset**: `boolean`

#### Defined in

[ts/app/types/client/geometry.ts:45](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L45)

___

### rotation

• `Optional` **rotation**: [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:46](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L46)

___

### size

• `Optional` **size**: [`MolangTripleArray`](../wiki/api/Home.md#molangtriplearray)

#### Defined in

[ts/app/types/client/geometry.ts:47](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L47)

___

### uv

• `Optional` **uv**: [`MolangDoubleArray`](../wiki/api/Home.md#molangdoublearray) \| \{ `down`: [`IClientGeometryPerFaceUV`](../wiki/api/IClientGeometryPerFaceUV.md) ; `east`: [`IClientGeometryPerFaceUV`](../wiki/api/IClientGeometryPerFaceUV.md) ; `north`: [`IClientGeometryPerFaceUV`](../wiki/api/IClientGeometryPerFaceUV.md) ; `south`: [`IClientGeometryPerFaceUV`](../wiki/api/IClientGeometryPerFaceUV.md) ; `up`: [`IClientGeometryPerFaceUV`](../wiki/api/IClientGeometryPerFaceUV.md) ; `west`: [`IClientGeometryPerFaceUV`](../wiki/api/IClientGeometryPerFaceUV.md)  }

#### Defined in

[ts/app/types/client/geometry.ts:48](https://github.com/DauntlessStudio/Bedrock-Developments/blob/46ada88/ts/app/types/client/geometry.ts#L48)
