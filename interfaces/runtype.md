[runtypes](../Home) / [Exports](../modules) / Runtype

# Interface: Runtype<A\>

A runtype determines at runtime whether a value conforms to a type specification.

## Type parameters

Name | Default |
:------ | :------ |
`A` | *unknown* |

## Hierarchy

* **Runtype**

  ↳ [*Literal*](literal)

  ↳ [*InstanceOf*](instanceof)

  ↳ [*Unknown*](unknown)

  ↳ [*Never*](never)

  ↳ [*Boolean*](boolean)

  ↳ [*Number*](number)

  ↳ [*BigInt*](bigint)

  ↳ [*String*](string)

  ↳ [*Symbol*](symbol)

  ↳ [*Array*](array)

  ↳ [*Tuple0*](tuple0)

  ↳ [*Tuple1*](tuple1)

  ↳ [*Tuple2*](tuple2)

  ↳ [*Tuple3*](tuple3)

  ↳ [*Tuple4*](tuple4)

  ↳ [*Tuple5*](tuple5)

  ↳ [*Tuple6*](tuple6)

  ↳ [*Tuple7*](tuple7)

  ↳ [*Tuple8*](tuple8)

  ↳ [*Tuple9*](tuple9)

  ↳ [*Tuple10*](tuple10)

  ↳ [*InternalRecord*](internalrecord)

  ↳ [*Dictionary*](dictionary)

  ↳ [*StringDictionary*](stringdictionary)

  ↳ [*NumberDictionary*](numberdictionary)

  ↳ [*Union1*](union1)

  ↳ [*Union2*](union2)

  ↳ [*Union3*](union3)

  ↳ [*Union4*](union4)

  ↳ [*Union5*](union5)

  ↳ [*Union6*](union6)

  ↳ [*Union7*](union7)

  ↳ [*Union8*](union8)

  ↳ [*Union9*](union9)

  ↳ [*Union10*](union10)

  ↳ [*Union11*](union11)

  ↳ [*Union12*](union12)

  ↳ [*Union13*](union13)

  ↳ [*Union14*](union14)

  ↳ [*Union15*](union15)

  ↳ [*Union16*](union16)

  ↳ [*Union17*](union17)

  ↳ [*Union18*](union18)

  ↳ [*Union19*](union19)

  ↳ [*Union20*](union20)

  ↳ [*Intersect1*](intersect1)

  ↳ [*Intersect2*](intersect2)

  ↳ [*Intersect3*](intersect3)

  ↳ [*Intersect4*](intersect4)

  ↳ [*Intersect5*](intersect5)

  ↳ [*Intersect6*](intersect6)

  ↳ [*Intersect7*](intersect7)

  ↳ [*Intersect8*](intersect8)

  ↳ [*Intersect9*](intersect9)

  ↳ [*Intersect10*](intersect10)

  ↳ [*Function*](function)

  ↳ [*Constraint*](constraint)

  ↳ [*Brand*](brand)

## Table of contents

### Properties

- [\_falseWitness](runtype#_falsewitness)
- [reflect](runtype#reflect)

### Methods

- [And](runtype#and)
- [Or](runtype#or)
- [assert](runtype#assert)
- [check](runtype#check)
- [guard](runtype#guard)
- [validate](runtype#validate)
- [withBrand](runtype#withbrand)
- [withConstraint](runtype#withconstraint)
- [withGuard](runtype#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: A

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L100)

___

### reflect

• **reflect**: [*Reflect*](../modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L98)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2)<[*Runtype*](runtype)<A\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2)<[*Runtype*](runtype)<A\>, B\>

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2)<[*Runtype*](runtype)<A\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2)<[*Runtype*](runtype)<A\>, B\>

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L45)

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

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L23)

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

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is A

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is A

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules#result)<A\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules#result)<A\>

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules#brand)<B, [*Runtype*](runtype)<A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules#brand)<B, [*Runtype*](runtype)<A\>\>

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules#constraintcheck)<[*Runtype*](runtype)<A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules#constraintcheck)<[*Runtype*](runtype)<A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: A) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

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

**Returns:** [*Constraint*](../modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L85)
