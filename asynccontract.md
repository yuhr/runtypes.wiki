[runtypes](Home) / [Exports](modules) / AsyncContract

# Interface: AsyncContract<A, R\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | readonly [*Runtype*](runtype)[] |
`R` | [*Runtype*](runtype) |

## Table of contents

### Constructors

- [constructor](asynccontract#constructor)

### Methods

- [enforce](asynccontract#enforce)

## Constructors

### constructor

• **constructor**: *object*

## Methods

### enforce

▸ **enforce**(`f`: (...`args`: { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? Static<any[any]\> : unknown}) => *Promise*<[*Static*](modules#static)<R\>\>): *function*

#### Parameters:

Name | Type |
:------ | :------ |
`f` | (...`args`: { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? Static<any[any]\> : unknown}) => *Promise*<[*Static*](modules#static)<R\>\> |

**Returns:** (...`args`: { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? Static<any[any]\> : unknown}) => *Promise*<[*Static*](modules#static)<R\>\>

Defined in: [src/asynccontract.ts:7](https://github.com/yuhr/runtypes/blob/3bd4e58/src/asynccontract.ts#L7)
