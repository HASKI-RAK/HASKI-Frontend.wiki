# Class: RingBuffer<T\>

## Type parameters

| Name |
| :------ |
| `T` |

## Table of contents

### Constructors

- [constructor](../wiki/RingBuffer#constructor)

### Properties

- [buffer](../wiki/RingBuffer#buffer)
- [size](../wiki/RingBuffer#size)

### Methods

- [add](../wiki/RingBuffer#add)
- [clear](../wiki/RingBuffer#clear)
- [crop](../wiki/RingBuffer#crop)
- [fromArray](../wiki/RingBuffer#fromarray)
- [getSize](../wiki/RingBuffer#getsize)
- [toArray](../wiki/RingBuffer#toarray)

## Constructors

### constructor

• **new RingBuffer**<`T`\>(`size`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `size` | `number` |

#### Defined in

[src/shared/RingBuffer.ts:5](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L5)

## Properties

### buffer

• `Private` **buffer**: `T`[] = `[]`

#### Defined in

[src/shared/RingBuffer.ts:2](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L2)

___

### size

• `Private` `Readonly` **size**: `number`

#### Defined in

[src/shared/RingBuffer.ts:3](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L3)

## Methods

### add

▸ **add**(`...items`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...items` | `T`[] |

#### Returns

`void`

#### Defined in

[src/shared/RingBuffer.ts:13](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L13)

___

### clear

▸ **clear**(): `void`

#### Returns

`void`

#### Defined in

[src/shared/RingBuffer.ts:18](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L18)

___

### crop

▸ `Private` **crop**(): `void`

#### Returns

`void`

#### Defined in

[src/shared/RingBuffer.ts:31](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L31)

___

### fromArray

▸ **fromArray**(`value`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T`[] |

#### Returns

`void`

#### Defined in

[src/shared/RingBuffer.ts:26](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L26)

___

### getSize

▸ **getSize**(): `number`

#### Returns

`number`

#### Defined in

[src/shared/RingBuffer.ts:9](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L9)

___

### toArray

▸ **toArray**(): `T`[]

#### Returns

`T`[]

#### Defined in

[src/shared/RingBuffer.ts:22](https://github.com/HASKI-RAK/HASKI-Frontend/blob/79e996b/src/shared/RingBuffer.ts#L22)
