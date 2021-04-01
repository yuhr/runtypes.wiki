[runtypes](Home) / [Exports](modules) / Brand

# Interface: Brand<B, A\>

## Type parameters

Name | Type |
:------ | :------ |
`B` | *string* |
`A` | [*Runtype*](runtype) |

## Hierarchy

* [*Runtype*](runtype)<[*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>\>

  ↳ **Brand**

## Table of contents

### Constructors

- [constructor](brand#constructor)

### Properties

- [\_falseWitness](brand#_falsewitness)
- [brand](brand#brand)
- [entity](brand#entity)
- [reflect](brand#reflect)
- [tag](brand#tag)

### Methods

- [And](brand#and)
- [Or](brand#or)
- [assert](brand#assert)
- [check](brand#check)
- [guard](brand#guard)
- [optional](brand#optional)
- [validate](brand#validate)
- [withBrand](brand#withbrand)
- [withConstraint](brand#withconstraint)
- [withGuard](brand#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: [*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### brand

• **brand**: B

Defined in: [src/types/brand.ts:17](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/brand.ts#L17)

___

### entity

• **entity**: A

Defined in: [src/types/brand.ts:18](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/brand.ts#L18)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *brand*

Defined in: [src/types/brand.ts:16](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/brand.ts#L16)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*Brand*](modules#brand)<B, A\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*Brand*](modules#brand)<B, A\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*Brand*](modules#brand)<B, A\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*Brand*](modules#brand)<B, A\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

___

### assert

▸ **assert**(`x`: *any*): asserts x is Static<A\> & RuntypeBrand<B\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is Static<A\> & RuntypeBrand<B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

___

### check

▸ **check**(`x`: *any*): [*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is Static<A\> & RuntypeBrand<B\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is Static<A\> & RuntypeBrand<B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*Brand*](modules#brand)<B, A\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*Brand*](modules#brand)<B, A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<[*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<[*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*Brand*](modules#brand)<B, A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*Brand*](modules#brand)<B, A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Brand*](modules#brand)<B, A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Brand*](modules#brand)<B, A\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [*RuntypeBrand*](runtypebrand)<B, T\> | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*Brand*](modules#brand)<B, A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Brand*](modules#brand)<B, A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Brand*](modules#brand)<B, A\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | [*RuntypeBrand*](runtypebrand)<B, T\> | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: [*Static*](modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Brand*](modules#brand)<B, A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
