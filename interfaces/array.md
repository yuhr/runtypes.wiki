[runtypes](../README.md) / [Exports](../modules.md) / Array

# Interface: Array<E, RO\>

## Type parameters

Name | Type |
:------ | :------ |
`E` | [*Runtype*](runtype.md) |
`RO` | *boolean* |

## Hierarchy

* [*Runtype*](runtype.md)<ArrayStaticType<E, RO\>\>

  ↳ **Array**

## Table of contents

### Constructors

- [constructor](array.md#constructor)

### Properties

- [\_falseWitness](array.md#_falsewitness)
- [element](array.md#element)
- [isReadonly](array.md#isreadonly)
- [reflect](array.md#reflect)
- [tag](array.md#tag)

### Methods

- [And](array.md#and)
- [Or](array.md#or)
- [asReadonly](array.md#asreadonly)
- [assert](array.md#assert)
- [check](array.md#check)
- [guard](array.md#guard)
- [validate](array.md#validate)
- [withBrand](array.md#withbrand)
- [withConstraint](array.md#withconstraint)
- [withGuard](array.md#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• **\_falseWitness**: *ArrayStaticType*<E, RO\>

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### element

• **element**: E

Defined in: [src/types/array.ts:9](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/array.ts#L9)

___

### isReadonly

• **isReadonly**: RO

Defined in: [src/types/array.ts:10](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/array.ts#L10)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

___

### tag

• **tag**: *array*

Defined in: [src/types/array.ts:8](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/array.ts#L8)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Array*](../modules.md#array)<E, RO\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Array*](../modules.md#array)<E, RO\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Array*](../modules.md#array)<E, RO\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Array*](../modules.md#array)<E, RO\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

___

### asReadonly

▸ **asReadonly**(): [*Array*](../modules.md#array)<E, *true*\>

**Returns:** [*Array*](../modules.md#array)<E, *true*\>

Defined in: [src/types/array.ts:12](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/array.ts#L12)

___

### assert

▸ **assert**(`x`: *any*): asserts x is ArrayStaticType<E, RO\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is ArrayStaticType<E, RO\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): *ArrayStaticType*<E, RO\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** *ArrayStaticType*<E, RO\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is ArrayStaticType<E, RO\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is ArrayStaticType<E, RO\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<ArrayStaticType<E, RO\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<ArrayStaticType<E, RO\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Array*](../modules.md#array)<E, RO\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Array*](../modules.md#array)<E, RO\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Array*](../modules.md#array)<E, RO\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Array*](../modules.md#array)<E, RO\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | readonly [*Static*](../modules.md#static)<E\>[] \| [*Static*](../modules.md#static)<E\>[] | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Array*](../modules.md#array)<E, RO\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Array*](../modules.md#array)<E, RO\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: *ArrayStaticType*<E, RO\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Array*](../modules.md#array)<E, RO\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | readonly [*Static*](../modules.md#static)<E\>[] \| [*Static*](../modules.md#static)<E\>[] | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: *ArrayStaticType*<E, RO\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Array*](../modules.md#array)<E, RO\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
