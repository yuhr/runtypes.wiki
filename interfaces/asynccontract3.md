[runtypes](../README.md) / [Exports](../modules.md) / AsyncContract3

# Interface: AsyncContract3<A, B, C, Z\>

## Type parameters

Name |
:------ |
`A` |
`B` |
`C` |
`Z` |

## Table of contents

### Methods

- [enforce](asynccontract3.md#enforce)

## Methods

### enforce

▸ **enforce**(`f`: (`a`: A, `b`: B, `c`: C) => *Promise*<Z\>): *function*

#### Parameters:

Name | Type |
:------ | :------ |
`f` | (`a`: A, `b`: B, `c`: C) => *Promise*<Z\> |

**Returns:** (`a`: A, `b`: B, `c`: C) => *Promise*<Z\>

Defined in: [src/asynccontract.ts:17](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/asynccontract.ts#L17)
