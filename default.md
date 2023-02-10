# Class: default

## Table of contents

### Constructors

- [constructor](../wiki/default#constructor)

### Properties

- [classic](../wiki/default#classic)
- [clientPath](../wiki/default#clientpath)
- [configEncoding](../wiki/default#configencoding)
- [configLineBreak](../wiki/default#configlinebreak)
- [configPath](../wiki/default#configpath)
- [delay](../wiki/default#delay)
- [portable](../wiki/default#portable)

### Methods

- [create](../wiki/default#create)
- [createMany](../wiki/default#createmany)
- [pids](../wiki/default#pids)
- [reload](../wiki/default#reload)
- [remove](../wiki/default#remove)
- [removeAll](../wiki/default#removeall)
- [sandboxes](../wiki/default#sandboxes)
- [start](../wiki/default#start)
- [startMany](../wiki/default#startmany)
- [stop](../wiki/default#stop)
- [stopAll](../wiki/default#stopall)

## Constructors

### constructor

• **new default**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | ``null`` \| [`SandboxieOptions`](../wiki/SandboxieOptions) |

#### Defined in

[Sandboxie.ts:18](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L18)

## Properties

### classic

• `Readonly` **classic**: `boolean`

#### Defined in

[Sandboxie.ts:11](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L11)

___

### clientPath

• `Readonly` **clientPath**: `string`

#### Defined in

[Sandboxie.ts:13](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L13)

___

### configEncoding

• `Readonly` **configEncoding**: ``"utf16le"``

#### Defined in

[Sandboxie.ts:15](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L15)

___

### configLineBreak

• `Readonly` **configLineBreak**: ``"\r\n"``

#### Defined in

[Sandboxie.ts:16](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L16)

___

### configPath

• `Readonly` **configPath**: `string`

#### Defined in

[Sandboxie.ts:14](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L14)

___

### delay

• `Readonly` **delay**: `number`

#### Defined in

[Sandboxie.ts:10](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L10)

___

### portable

• `Readonly` **portable**: `boolean`

#### Defined in

[Sandboxie.ts:12](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L12)

## Methods

### create

▸ **create**(`name`, `settings`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `settings` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:28](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L28)

___

### createMany

▸ **createMany**(`sandboxes`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `sandboxes` | [`Sandbox`](../wiki/Sandbox)[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:42](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L42)

___

### pids

▸ **pids**(`name`): `Promise`<`number`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`number`[]\>

#### Defined in

[Sandboxie.ts:165](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L165)

___

### reload

▸ **reload**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:173](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L173)

___

### remove

▸ **remove**(`name`, `options?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `options?` | ``null`` \| [`RemoveOptions`](../wiki/RemoveOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:60](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L60)

___

### removeAll

▸ **removeAll**(`options?`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | ``null`` \| [`RemoveOptions`](../wiki/RemoveOptions) |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:81](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L81)

___

### sandboxes

▸ **sandboxes**(): `Promise`<[`Sandbox`](../wiki/Sandbox)[]\>

#### Returns

`Promise`<[`Sandbox`](../wiki/Sandbox)[]\>

#### Defined in

[Sandboxie.ts:127](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L127)

___

### start

▸ **start**(`name`, `program`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `program` | `string`[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:108](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L108)

___

### startMany

▸ **startMany**(`starts`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `starts` | [`Start`](../wiki/Start)[] |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:112](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L112)

___

### stop

▸ **stop**(`name`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:117](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L117)

___

### stopAll

▸ **stopAll**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[Sandboxie.ts:122](https://github.com/vladislav-puzyrev/sandboxie-js/blob/30c664b/src/Sandboxie.ts#L122)
