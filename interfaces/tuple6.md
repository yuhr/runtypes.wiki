[runtypes](../README.md) / [Exports](../modules.md) / Tuple6

# Interface: Tuple6<A, B, C, D, E, F\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype.md) |
`B` | [*Runtype*](runtype.md) |
`C` | [*Runtype*](runtype.md) |
`D` | [*Runtype*](runtype.md) |
`E` | [*Runtype*](runtype.md) |
`F` | [*Runtype*](runtype.md) |

## Hierarchy

* [*Runtype*](runtype.md)<[[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]\>

  ↳ **Tuple6**

## Table of contents

### Properties

- [\_falseWitness](tuple6.md#_falsewitness)
- [components](tuple6.md#components)
- [reflect](tuple6.md#reflect)
- [tag](tuple6.md#tag)

### Methods

- [And](tuple6.md#and)
- [Or](tuple6.md#or)
- [assert](tuple6.md#assert)
- [check](tuple6.md#check)
- [guard](tuple6.md#guard)
- [validate](tuple6.md#validate)
- [withBrand](tuple6.md#withbrand)
- [withConstraint](tuple6.md#withconstraint)
- [withGuard](tuple6.md#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### components

• **components**: [A, B, C, D, E, F]

Defined in: [src/types/tuple.ts:53](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/tuple.ts#L53)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

___

### tag

• **tag**: *tuple*

Defined in: [src/types/tuple.ts:52](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/tuple.ts#L52)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>]

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>]

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>]

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>]

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<[[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<[[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Tuple6*](tuple6.md)<A, B, C, D, E, F\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Tuple6*](tuple6.md)<A, B, C, D, E, F\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>] | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>] | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>, [*Static*](../modules.md#static)<D\>, [*Static*](../modules.md#static)<E\>, [*Static*](../modules.md#static)<F\>]) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Tuple6*](tuple6.md)<A, B, C, D, E, F\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
