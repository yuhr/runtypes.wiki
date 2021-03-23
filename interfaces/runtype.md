[runtypes](../README.md) / [Exports](../modules.md) / Runtype

# Interface: Runtype<A\>

A runtype determines at runtime whether a value conforms to a type specification.

## Type parameters

Name | Default |
:------ | :------ |
`A` | *unknown* |

## Hierarchy

* **Runtype**

  ↳ [*Literal*](literal.md)

  ↳ [*InstanceOf*](instanceof.md)

  ↳ [*Unknown*](unknown.md)

  ↳ [*Never*](never.md)

  ↳ [*Boolean*](boolean.md)

  ↳ [*Number*](number.md)

  ↳ [*BigInt*](bigint.md)

  ↳ [*String*](string.md)

  ↳ [*Symbol*](symbol.md)

  ↳ [*Array*](array.md)

  ↳ [*Tuple0*](tuple0.md)

  ↳ [*Tuple1*](tuple1.md)

  ↳ [*Tuple2*](tuple2.md)

  ↳ [*Tuple3*](tuple3.md)

  ↳ [*Tuple4*](tuple4.md)

  ↳ [*Tuple5*](tuple5.md)

  ↳ [*Tuple6*](tuple6.md)

  ↳ [*Tuple7*](tuple7.md)

  ↳ [*Tuple8*](tuple8.md)

  ↳ [*Tuple9*](tuple9.md)

  ↳ [*Tuple10*](tuple10.md)

  ↳ [*InternalRecord*](internalrecord.md)

  ↳ [*Dictionary*](dictionary.md)

  ↳ [*StringDictionary*](stringdictionary.md)

  ↳ [*NumberDictionary*](numberdictionary.md)

  ↳ [*Union1*](union1.md)

  ↳ [*Union2*](union2.md)

  ↳ [*Union3*](union3.md)

  ↳ [*Union4*](union4.md)

  ↳ [*Union5*](union5.md)

  ↳ [*Union6*](union6.md)

  ↳ [*Union7*](union7.md)

  ↳ [*Union8*](union8.md)

  ↳ [*Union9*](union9.md)

  ↳ [*Union10*](union10.md)

  ↳ [*Union11*](union11.md)

  ↳ [*Union12*](union12.md)

  ↳ [*Union13*](union13.md)

  ↳ [*Union14*](union14.md)

  ↳ [*Union15*](union15.md)

  ↳ [*Union16*](union16.md)

  ↳ [*Union17*](union17.md)

  ↳ [*Union18*](union18.md)

  ↳ [*Union19*](union19.md)

  ↳ [*Union20*](union20.md)

  ↳ [*Intersect1*](intersect1.md)

  ↳ [*Intersect2*](intersect2.md)

  ↳ [*Intersect3*](intersect3.md)

  ↳ [*Intersect4*](intersect4.md)

  ↳ [*Intersect5*](intersect5.md)

  ↳ [*Intersect6*](intersect6.md)

  ↳ [*Intersect7*](intersect7.md)

  ↳ [*Intersect8*](intersect8.md)

  ↳ [*Intersect9*](intersect9.md)

  ↳ [*Intersect10*](intersect10.md)

  ↳ [*Function*](function.md)

  ↳ [*Constraint*](constraint.md)

  ↳ [*Brand*](brand.md)

## Table of contents

### Properties

- [\_falseWitness](runtype.md#_falsewitness)
- [reflect](runtype.md#reflect)

### Methods

- [And](runtype.md#and)
- [Or](runtype.md#or)
- [assert](runtype.md#assert)
- [check](runtype.md#check)
- [guard](runtype.md#guard)
- [validate](runtype.md#validate)
- [withBrand](runtype.md#withbrand)
- [withConstraint](runtype.md#withconstraint)
- [withGuard](runtype.md#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: A

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Runtype*](runtype.md)<A\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Runtype*](runtype.md)<A\>, B\>

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Runtype*](runtype.md)<A\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Runtype*](runtype.md)<A\>, B\>

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is A

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is A

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): A

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** A

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is A

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is A

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<A\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<A\>

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Runtype*](runtype.md)<A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Runtype*](runtype.md)<A\>\>

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Runtype*](runtype.md)<A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Runtype*](runtype.md)<A\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Default | Description |
:------ | :------ | :------ |
`T` | - | Optionally override the static type of the resulting runtype   |
`K` | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Runtype*](runtype.md)<A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Runtype*](runtype.md)<A\>, T, K\>

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: A) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Runtype*](runtype.md)<A\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Default | Description |
:------ | :------ | :------ |
`T` | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: A) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Runtype*](runtype.md)<A\>, T, K\>

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
