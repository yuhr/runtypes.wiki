[runtypes](../README.md) / [Exports](../modules.md) / NumberDictionary

# Interface: NumberDictionary<V\>

## Type parameters

Name | Type |
:------ | :------ |
`V` | [*Runtype*](runtype.md) |

## Hierarchy

* [*Runtype*](runtype.md)<{ [_: number]: [*Static*](../modules.md#static)<V\>;  }\>

  ↳ **NumberDictionary**

## Table of contents

### Properties

- [\_falseWitness](numberdictionary.md#_falsewitness)
- [key](numberdictionary.md#key)
- [reflect](numberdictionary.md#reflect)
- [tag](numberdictionary.md#tag)
- [value](numberdictionary.md#value)

### Methods

- [And](numberdictionary.md#and)
- [Or](numberdictionary.md#or)
- [assert](numberdictionary.md#assert)
- [check](numberdictionary.md#check)
- [guard](numberdictionary.md#guard)
- [validate](numberdictionary.md#validate)
- [withBrand](numberdictionary.md#withbrand)
- [withConstraint](numberdictionary.md#withconstraint)
- [withGuard](numberdictionary.md#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: *object*

#### Type declaration:

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L100)

___

### key

• **key**: *number*

Defined in: [src/types/dictionary.ts:33](https://github.com/yuhr/runtypes/blob/4601c03/src/types/dictionary.ts#L33)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L98)

___

### tag

• **tag**: *dictionary*

Defined in: [src/types/dictionary.ts:32](https://github.com/yuhr/runtypes/blob/4601c03/src/types/dictionary.ts#L32)

___

### value

• **value**: V

Defined in: [src/types/dictionary.ts:34](https://github.com/yuhr/runtypes/blob/4601c03/src/types/dictionary.ts#L34)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*NumberDictionary*](numberdictionary.md)<V\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*NumberDictionary*](numberdictionary.md)<V\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*NumberDictionary*](numberdictionary.md)<V\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*NumberDictionary*](numberdictionary.md)<V\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is object

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is object

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): *object*

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** *object*

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is object

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is object

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<{ [_: number]: [*Static*](../modules.md#static)<V\>;  }\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<{ [_: number]: [*Static*](../modules.md#static)<V\>;  }\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*NumberDictionary*](numberdictionary.md)<V\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*NumberDictionary*](numberdictionary.md)<V\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*NumberDictionary*](numberdictionary.md)<V\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*NumberDictionary*](numberdictionary.md)<V\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | *object* | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*NumberDictionary*](numberdictionary.md)<V\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*NumberDictionary*](numberdictionary.md)<V\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: { [_: number]: [*Static*](../modules.md#static)<V\>;  }) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*NumberDictionary*](numberdictionary.md)<V\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | *object* | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: { [_: number]: [*Static*](../modules.md#static)<V\>;  }) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*NumberDictionary*](numberdictionary.md)<V\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L85)
