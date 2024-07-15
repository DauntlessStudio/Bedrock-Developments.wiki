# Interface: IManifest

## Implemented by

- [`Manifest`](../wiki/Manifest)

## Table of contents

### Properties

- [dependencies](../wiki/IManifest#dependencies)
- [format\_version](../wiki/IManifest#format_version)
- [header](../wiki/IManifest#header)
- [metadata](../wiki/IManifest#metadata)
- [modules](../wiki/IManifest#modules)

## Properties

### dependencies

• `Optional` **dependencies**: ([`IManifestDependencyPack`](../wiki/IManifestDependencyPack) \| [`IManifestDependencyScript`](../wiki/IManifestDependencyScript))[]

#### Defined in

[ts/app/types/manifest.ts:13](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/manifest.ts#L13)

___

### format\_version

• **format\_version**: `number`

#### Defined in

[ts/app/types/manifest.ts:10](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/manifest.ts#L10)

___

### header

• **header**: [`IManifestHeader`](../wiki/IManifestHeader)

#### Defined in

[ts/app/types/manifest.ts:11](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/manifest.ts#L11)

___

### metadata

• `Optional` **metadata**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `authors` | `string`[] |

#### Defined in

[ts/app/types/manifest.ts:14](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/manifest.ts#L14)

___

### modules

• **modules**: [`IManifestModule`](../wiki/IManifestModule)[]

#### Defined in

[ts/app/types/manifest.ts:12](https://github.com/DauntlessStudio/Bedrock-Developments/blob/7e13824d5fd517c23f086f09a9db47e27548f276/ts/app/types/manifest.ts#L12)
