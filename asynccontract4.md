[runtypes](Home) / [Exports](modules) / AsyncContract4

# Interface: AsyncContract4<A, B, C, D, Z\>

## Type parameters

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`Z` |

## Table of contents

### Methods

- [enforce](asynccontract4#enforce)

## Methods

### enforce

▸ **enforce**(`f`: (`a`: A, `b`: B, `c`: C, `d`: D) => *Promise*<Z\>): *function*

#### Parameters:

Name | Type |
:------ | :------ |
`f` | (`a`: A, `b`: B, `c`: C, `d`: D) => *Promise*<Z\> |

**Returns:** (`a`: A, `b`: B, `c`: C, `d`: D) => *Promise*<Z\>

Defined in: [src/asynccontract.ts:21](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L21)
