[runtypes](../README.md) / [Exports](../modules.md) / Constraint

# Interface: Constraint<A, T, K\>

## Type parameters

Name | Type | Default |
:------ | :------ | :------ |
`A` | [*Runtype*](runtype.md) | - |
`T` | [*Static*](../modules.md#static)<A\> | [*Static*](../modules.md#static)<A\> |
`K` | - | *unknown* |

## Hierarchy

* [*Runtype*](runtype.md)<T\>

  ↳ **Constraint**

## Table of contents

### Constructors

- [constructor](constraint.md#constructor)

### Properties

- [\_falseWitness](constraint.md#_falsewitness)
- [args](constraint.md#args)
- [name](constraint.md#name)
- [reflect](constraint.md#reflect)
- [tag](constraint.md#tag)
- [underlying](constraint.md#underlying)

### Methods

- [And](constraint.md#and)
- [Or](constraint.md#or)
- [assert](constraint.md#assert)
- [check](constraint.md#check)
- [constraint](constraint.md#constraint)
- [guard](constraint.md#guard)
- [validate](constraint.md#validate)
- [withBrand](constraint.md#withbrand)
- [withConstraint](constraint.md#withconstraint)
- [withGuard](constraint.md#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• **\_falseWitness**: T

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### args

• `Optional` **args**: K

Defined in: [src/types/constraint.ts:15](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/constraint.ts#L15)

___

### name

• `Optional` **name**: *string*

Defined in: [src/types/constraint.ts:14](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/constraint.ts#L14)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

___

### tag

• **tag**: *constraint*

Defined in: [src/types/constraint.ts:9](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/constraint.ts#L9)

___

### underlying

• **underlying**: A

Defined in: [src/types/constraint.ts:10](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/constraint.ts#L10)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Constraint*](../modules.md#constraint)<A, T, K\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Constraint*](../modules.md#constraint)<A, T, K\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Constraint*](../modules.md#constraint)<A, T, K\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Constraint*](../modules.md#constraint)<A, T, K\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is T

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is T

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): T

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** T

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### constraint

▸ **constraint**(`x`: [*Static*](../modules.md#static)<A\>): *string* \| *boolean*

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](../modules.md#static)<A\> |

**Returns:** *string* \| *boolean*

Defined in: [src/types/constraint.ts:13](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/constraint.ts#L13)

___

### guard

▸ **guard**(`x`: *any*): x is T

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is T

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<T\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<T\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Constraint*](../modules.md#constraint)<A, T, K\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Constraint*](../modules.md#constraint)<A, T, K\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Constraint*](../modules.md#constraint)<A, T, K\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Constraint*](../modules.md#constraint)<A, T, K\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | *unknown* | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Constraint*](../modules.md#constraint)<A, T, K\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Constraint*](../modules.md#constraint)<A, T, K\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: T) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Constraint*](../modules.md#constraint)<A, T, K\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | *unknown* | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: T) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Constraint*](../modules.md#constraint)<A, T, K\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
