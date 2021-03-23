[runtypes](../Home) / [Exports](../modules) / Tuple7

# Interface: Tuple7<A, B, C, D, E, F, G\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`D` | [*Runtype*](runtype) |
`E` | [*Runtype*](runtype) |
`F` | [*Runtype*](runtype) |
`G` | [*Runtype*](runtype) |

## Hierarchy

* [*Runtype*](runtype)<[[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]\>

  ↳ **Tuple7**

## Table of contents

### Properties

- [\_falseWitness](tuple7#_falsewitness)
- [components](tuple7#components)
- [reflect](tuple7#reflect)
- [tag](tuple7#tag)

### Methods

- [And](tuple7#and)
- [Or](tuple7#or)
- [assert](tuple7#assert)
- [check](tuple7#check)
- [guard](tuple7#guard)
- [validate](tuple7#validate)
- [withBrand](tuple7#withbrand)
- [withConstraint](tuple7#withconstraint)
- [withGuard](tuple7#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L100)

___

### components

• **components**: [A, B, C, D, E, F, G]

Defined in: [src/types/tuple.ts:66](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/tuple.ts#L66)

___

### reflect

• **reflect**: [*Reflect*](../modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L98)

___

### tag

• **tag**: *tuple*

Defined in: [src/types/tuple.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/tuple.ts#L65)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>, Static<G\>]

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>, Static<G\>]

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>, Static<G\>]

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is [Static<A\>, Static<B\>, Static<C\>, Static<D\>, Static<E\>, Static<F\>, Static<G\>]

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules#result)<[[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules#result)<[[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules#brand)<B, [*Tuple7*](tuple7)<A, B, C, D, E, F, G\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules#brand)<B, [*Tuple7*](tuple7)<A, B, C, D, E, F, G\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules#constraintcheck)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>] | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules#constraintcheck)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>] | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: [[*Static*](../modules#static)<A\>, [*Static*](../modules#static)<B\>, [*Static*](../modules#static)<C\>, [*Static*](../modules#static)<D\>, [*Static*](../modules#static)<E\>, [*Static*](../modules#static)<F\>, [*Static*](../modules#static)<G\>]) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Tuple7*](tuple7)<A, B, C, D, E, F, G\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L85)
