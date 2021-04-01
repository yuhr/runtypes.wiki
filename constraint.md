[runtypes](Home) / [Exports](modules) / Constraint

# Interface: Constraint<A, T, K\>

## Type parameters

Name | Type | Default |
:------ | :------ | :------ |
`A` | [*Runtype*](runtype) | - |
`T` | [*Static*](modules#static)<A\> | [*Static*](modules#static)<A\> |
`K` | - | *unknown* |

## Hierarchy

* [*Runtype*](runtype)<T\>

  ↳ **Constraint**

## Table of contents

### Constructors

- [constructor](constraint#constructor)

### Properties

- [\_falseWitness](constraint#_falsewitness)
- [args](constraint#args)
- [name](constraint#name)
- [reflect](constraint#reflect)
- [tag](constraint#tag)
- [underlying](constraint#underlying)

### Methods

- [And](constraint#and)
- [Or](constraint#or)
- [assert](constraint#assert)
- [check](constraint#check)
- [constraint](constraint#constraint)
- [guard](constraint#guard)
- [optional](constraint#optional)
- [validate](constraint#validate)
- [withBrand](constraint#withbrand)
- [withConstraint](constraint#withconstraint)
- [withGuard](constraint#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: T

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### args

• `Optional` **args**: K

Defined in: [src/types/constraint.ts:16](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L16)

___

### name

• `Optional` **name**: *string*

Defined in: [src/types/constraint.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L15)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *constraint*

Defined in: [src/types/constraint.ts:10](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L10)

___

### underlying

• **underlying**: A

Defined in: [src/types/constraint.ts:11](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L11)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*Constraint*](modules#constraint)<A, T, K\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*Constraint*](modules#constraint)<A, T, K\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*Constraint*](modules#constraint)<A, T, K\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*Constraint*](modules#constraint)<A, T, K\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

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

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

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

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### constraint

▸ **constraint**(`x`: [*Static*](modules#static)<A\>): *string* \| *boolean*

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> |

**Returns:** *string* \| *boolean*

Defined in: [src/types/constraint.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L14)

___

### guard

▸ **guard**(`x`: *any*): x is T

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is T

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*Constraint*](modules#constraint)<A, T, K\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*Constraint*](modules#constraint)<A, T, K\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<T\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<T\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*Constraint*](modules#constraint)<A, T, K\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*Constraint*](modules#constraint)<A, T, K\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Constraint*](modules#constraint)<A, T, K\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Constraint*](modules#constraint)<A, T, K\>, T, K\>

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
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*Constraint*](modules#constraint)<A, T, K\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Constraint*](modules#constraint)<A, T, K\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: T) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Constraint*](modules#constraint)<A, T, K\>, T, K\>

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

**Returns:** [*Constraint*](modules#constraint)<[*Constraint*](modules#constraint)<A, T, K\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
