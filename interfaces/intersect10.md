[runtypes](../Home) / [Exports](../modules) / Intersect10

# Interface: Intersect10<A, B, C, D, E, F, G, H, I, J\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`D` | [*Runtype*](runtype) |
`E` | [*Runtype*](runtype) |
`F` | [*Runtype*](runtype) |
`G` | [*Runtype*](runtype) |
`H` | [*Runtype*](runtype) |
`I` | [*Runtype*](runtype) |
`J` | [*Runtype*](runtype) |

## Hierarchy

* [*Runtype*](runtype)<[*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>\>

  ↳ **Intersect10**

## Table of contents

### Properties

- [\_falseWitness](intersect10#_falsewitness)
- [intersectees](intersect10#intersectees)
- [reflect](intersect10#reflect)
- [tag](intersect10#tag)

### Methods

- [And](intersect10#and)
- [Or](intersect10#or)
- [assert](intersect10#assert)
- [check](intersect10#check)
- [guard](intersect10#guard)
- [validate](intersect10#validate)
- [withBrand](intersect10#withbrand)
- [withConstraint](intersect10#withconstraint)
- [withGuard](intersect10#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L100)

___

### intersectees

• **intersectees**: [A, B, C, D, E, F, G, H, I, J]

Defined in: [src/types/intersect.ts:132](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/intersect.ts#L132)

___

### reflect

• **reflect**: [*Reflect*](../modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L98)

___

### tag

• **tag**: *intersect*

Defined in: [src/types/intersect.ts:131](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/intersect.ts#L131)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is Static<A\> & Static<B\> & Static<C\> & Static<D\> & Static<E\> & Static<F\> & Static<G\> & Static<H\> & Static<I\> & Static<J\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is Static<A\> & Static<B\> & Static<C\> & Static<D\> & Static<E\> & Static<F\> & Static<G\> & Static<H\> & Static<I\> & Static<J\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is Static<A\> & Static<B\> & Static<C\> & Static<D\> & Static<E\> & Static<F\> & Static<G\> & Static<H\> & Static<I\> & Static<J\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is Static<A\> & Static<B\> & Static<C\> & Static<D\> & Static<E\> & Static<F\> & Static<G\> & Static<H\> & Static<I\> & Static<J\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules#result)<[*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules#result)<[*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules#brand)<B, [*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules#brand)<B, [*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules#constraintcheck)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules#constraintcheck)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, T, K\>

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
`guard` | (`x`: [*Static*](../modules#static)<A\> & [*Static*](../modules#static)<B\> & [*Static*](../modules#static)<C\> & [*Static*](../modules#static)<D\> & [*Static*](../modules#static)<E\> & [*Static*](../modules#static)<F\> & [*Static*](../modules#static)<G\> & [*Static*](../modules#static)<H\> & [*Static*](../modules#static)<I\> & [*Static*](../modules#static)<J\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L85)
