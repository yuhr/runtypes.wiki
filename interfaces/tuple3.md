[runtypes](../README.md) / [Exports](../modules.md) / Tuple3

# Interface: Tuple3<A, B, C\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype.md) |
`B` | [*Runtype*](runtype.md) |
`C` | [*Runtype*](runtype.md) |

## Hierarchy

* [*Runtype*](runtype.md)<[[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]\>

  ↳ **Tuple3**

## Table of contents

### Properties

- [\_falseWitness](tuple3.md#_falsewitness)
- [components](tuple3.md#components)
- [reflect](tuple3.md#reflect)
- [tag](tuple3.md#tag)

### Methods

- [And](tuple3.md#and)
- [Or](tuple3.md#or)
- [assert](tuple3.md#assert)
- [check](tuple3.md#check)
- [guard](tuple3.md#guard)
- [validate](tuple3.md#validate)
- [withBrand](tuple3.md#withbrand)
- [withConstraint](tuple3.md#withconstraint)
- [withGuard](tuple3.md#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### components

• **components**: [A, B, C]

Defined in: [src/types/tuple.ts:24](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/tuple.ts#L24)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

___

### tag

• **tag**: *tuple*

Defined in: [src/types/tuple.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/tuple.ts#L23)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Tuple3*](tuple3.md)<A, B, C\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Tuple3*](tuple3.md)<A, B, C\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Tuple3*](tuple3.md)<A, B, C\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Tuple3*](tuple3.md)<A, B, C\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is [Static<A\>, Static<B\>, Static<C\>]

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is [Static<A\>, Static<B\>, Static<C\>]

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is [Static<A\>, Static<B\>, Static<C\>]

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is [Static<A\>, Static<B\>, Static<C\>]

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<[[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<[[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Tuple3*](tuple3.md)<A, B, C\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Tuple3*](tuple3.md)<A, B, C\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Tuple3*](tuple3.md)<A, B, C\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Tuple3*](tuple3.md)<A, B, C\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>] | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Tuple3*](tuple3.md)<A, B, C\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Tuple3*](tuple3.md)<A, B, C\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Tuple3*](tuple3.md)<A, B, C\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>] | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: [[*Static*](../modules.md#static)<A\>, [*Static*](../modules.md#static)<B\>, [*Static*](../modules.md#static)<C\>]) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Tuple3*](tuple3.md)<A, B, C\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
