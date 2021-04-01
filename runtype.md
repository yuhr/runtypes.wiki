[runtypes](Home) / [Exports](modules) / Runtype

# Interface: Runtype<A\>

A runtype determines at runtime whether a value conforms to a type specification.

## Type parameters

Name | Default |
:------ | :------ |
`A` | *unknown* |

## Hierarchy

* *RuntypeBase*<A\>

  ↳ **Runtype**

  ↳↳ [*Literal*](literal)

  ↳↳ [*InstanceOf*](instanceof)

  ↳↳ [*Unknown*](unknown)

  ↳↳ [*Never*](never)

  ↳↳ [*Boolean*](boolean)

  ↳↳ [*Number*](number)

  ↳↳ [*BigInt*](bigint)

  ↳↳ [*String*](string)

  ↳↳ [*Symbol*](symbol)

  ↳↳ [*SymbolFor*](symbolfor)

  ↳↳ [*Array*](array)

  ↳↳ [*Tuple*](tuple)

  ↳↳ [*InternalRecord*](internalrecord)

  ↳↳ [*Dictionary*](dictionary)

  ↳↳ [*StringDictionary*](stringdictionary)

  ↳↳ [*NumberDictionary*](numberdictionary)

  ↳↳ [*Union*](union)

  ↳↳ [*Intersect*](intersect)

  ↳↳ [*Optional*](optional)

  ↳↳ [*Function*](function)

  ↳↳ [*Constraint*](constraint)

  ↳↳ [*Brand*](brand)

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
- [optional](runtype#optional)
- [validate](runtype#validate)
- [withBrand](runtype#withbrand)
- [withConstraint](runtype#withconstraint)
- [withGuard](runtype#withguard)

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: A

Inherited from: void

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: void

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*Runtype*](runtype)<A\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*Runtype*](runtype)<A\>, B]\>

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*Runtype*](runtype)<A\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*Runtype*](runtype)<A\>, B]\>

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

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

Inherited from: void

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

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

Inherited from: void

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is A

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is A

Inherited from: void

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*Runtype*](runtype)<A\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*Runtype*](runtype)<A\>\>

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<A\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<A\>

Inherited from: void

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*Runtype*](runtype)<A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*Runtype*](runtype)<A\>\>

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Runtype*](runtype)<A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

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
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*Runtype*](runtype)<A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: A) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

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

**Returns:** [*Constraint*](modules#constraint)<[*Runtype*](runtype)<A\>, T, K\>

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
