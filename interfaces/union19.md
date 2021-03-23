[runtypes](../README.md) / [Exports](../modules.md) / Union19

# Interface: Union19<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype.md) |
`B` | [*Runtype*](runtype.md) |
`C` | [*Runtype*](runtype.md) |
`D` | [*Runtype*](runtype.md) |
`E` | [*Runtype*](runtype.md) |
`F` | [*Runtype*](runtype.md) |
`G` | [*Runtype*](runtype.md) |
`H` | [*Runtype*](runtype.md) |
`I` | [*Runtype*](runtype.md) |
`J` | [*Runtype*](runtype.md) |
`K` | [*Runtype*](runtype.md) |
`L` | [*Runtype*](runtype.md) |
`M` | [*Runtype*](runtype.md) |
`N` | [*Runtype*](runtype.md) |
`O` | [*Runtype*](runtype.md) |
`P` | [*Runtype*](runtype.md) |
`Q` | [*Runtype*](runtype.md) |
`R` | [*Runtype*](runtype.md) |
`S` | [*Runtype*](runtype.md) |

## Hierarchy

* [*Runtype*](runtype.md)<[*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>\>

  ↳ **Union19**

## Table of contents

### Properties

- [\_falseWitness](union19.md#_falsewitness)
- [alternatives](union19.md#alternatives)
- [match](union19.md#match)
- [reflect](union19.md#reflect)
- [tag](union19.md#tag)

### Methods

- [And](union19.md#and)
- [Or](union19.md#or)
- [assert](union19.md#assert)
- [check](union19.md#check)
- [guard](union19.md#guard)
- [validate](union19.md#validate)
- [withBrand](union19.md#withbrand)
- [withConstraint](union19.md#withconstraint)
- [withGuard](union19.md#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### alternatives

• **alternatives**: [A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S]

Defined in: [src/types/union.ts:475](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/union.ts#L475)

___

### match

• **match**: [*Match19*](match19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>

Defined in: [src/types/union.ts:476](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/union.ts#L476)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

___

### tag

• **tag**: *union*

Defined in: [src/types/union.ts:474](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/union.ts#L474)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<[*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<[*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, T, K\>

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
`guard` | (`x`: [*Static*](../modules.md#static)<A\> \| [*Static*](../modules.md#static)<B\> \| [*Static*](../modules.md#static)<C\> \| [*Static*](../modules.md#static)<D\> \| [*Static*](../modules.md#static)<E\> \| [*Static*](../modules.md#static)<F\> \| [*Static*](../modules.md#static)<G\> \| [*Static*](../modules.md#static)<H\> \| [*Static*](../modules.md#static)<I\> \| [*Static*](../modules.md#static)<J\> \| [*Static*](../modules.md#static)<K\> \| [*Static*](../modules.md#static)<L\> \| [*Static*](../modules.md#static)<M\> \| [*Static*](../modules.md#static)<N\> \| [*Static*](../modules.md#static)<O\> \| [*Static*](../modules.md#static)<P\> \| [*Static*](../modules.md#static)<Q\> \| [*Static*](../modules.md#static)<R\> \| [*Static*](../modules.md#static)<S\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Union19*](union19.md)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
