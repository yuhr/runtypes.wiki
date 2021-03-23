[runtypes](../Home) / [Exports](../modules) / Brand

# Interface: Brand<B, A\>

## Type parameters

Name | Type |
:------ | :------ |
`B` | *string* |
`A` | [*Runtype*](runtype) |

## Hierarchy

* [*Runtype*](runtype)<[*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>\>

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

• **\_falseWitness**: [*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L100)

___

### brand

• **brand**: B

Defined in: [src/types/brand.ts:16](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/brand.ts#L16)

___

### entity

• **entity**: A

Defined in: [src/types/brand.ts:17](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/brand.ts#L17)

___

### reflect

• **reflect**: [*Reflect*](../modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L98)

___

### tag

• **tag**: *brand*

Defined in: [src/types/brand.ts:15](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/brand.ts#L15)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2)<[*Brand*](../modules#brand)<B, A\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2)<[*Brand*](../modules#brand)<B, A\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2)<[*Brand*](../modules#brand)<B, A\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2)<[*Brand*](../modules#brand)<B, A\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L45)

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

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L29)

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

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules#result)<[*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules#result)<[*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules#brand)<B, [*Brand*](../modules#brand)<B, A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules#brand)<B, [*Brand*](../modules#brand)<B, A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules#constraintcheck)<[*Brand*](../modules#brand)<B, A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Brand*](../modules#brand)<B, A\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules#constraintcheck)<[*Brand*](../modules#brand)<B, A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Brand*](../modules#brand)<B, A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Brand*](../modules#brand)<B, A\>, T, K\>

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
`guard` | (`x`: [*Static*](../modules#static)<A\> & [*RuntypeBrand*](runtypebrand)<B\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Brand*](../modules#brand)<B, A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L85)
