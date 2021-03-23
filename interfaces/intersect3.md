[runtypes](../Home) / [Exports](../modules) / Intersect3

# Interface: Intersect3<A, B, C\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |

## Hierarchy

* [*Runtype*](runtype)<[*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>\>

  ↳ **Intersect3**

## Table of contents

### Properties

- [\_falseWitness](intersect3#_falsewitness)
- [intersectees](intersect3#intersectees)
- [reflect](intersect3#reflect)
- [tag](intersect3#tag)

### Methods

- [And](intersect3#and)
- [Or](intersect3#or)
- [assert](intersect3#assert)
- [check](intersect3#check)
- [guard](intersect3#guard)
- [validate](intersect3#validate)
- [withBrand](intersect3#withbrand)
- [withConstraint](intersect3#withconstraint)
- [withGuard](intersect3#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L100)

___

### intersectees

• **intersectees**: [A, B, C]

Defined in: [src/types/intersect.ts:16](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/intersect.ts#L16)

___

### reflect

• **reflect**: [*Reflect*](../modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L98)

___

### tag

• **tag**: *intersect*

Defined in: [src/types/intersect.ts:15](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/intersect.ts#L15)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2)<[*Intersect3*](intersect3)<A, B, C\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2)<[*Intersect3*](intersect3)<A, B, C\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2)<[*Intersect3*](intersect3)<A, B, C\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2)<[*Intersect3*](intersect3)<A, B, C\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is Static<A\> & Static<B\> & Static<C\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is Static<A\> & Static<B\> & Static<C\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is Static<A\> & Static<B\> & Static<C\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is Static<A\> & Static<B\> & Static<C\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules#result)<[*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules#result)<[*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules#brand)<B, [*Intersect3*](intersect3)<A, B, C\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules#brand)<B, [*Intersect3*](intersect3)<A, B, C\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules#constraintcheck)<[*Intersect3*](intersect3)<A, B, C\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Intersect3*](intersect3)<A, B, C\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules#constraintcheck)<[*Intersect3*](intersect3)<A, B, C\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Intersect3*](intersect3)<A, B, C\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Intersect3*](intersect3)<A, B, C\>, T, K\>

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
`guard` | (`x`: [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Intersect3*](intersect3)<A, B, C\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L85)
