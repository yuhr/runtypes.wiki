[runtypes](../Home) / [Exports](../modules) / Union20

# Interface: Union20<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>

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
`K` | [*Runtype*](runtype) |
`L` | [*Runtype*](runtype) |
`M` | [*Runtype*](runtype) |
`N` | [*Runtype*](runtype) |
`O` | [*Runtype*](runtype) |
`P` | [*Runtype*](runtype) |
`Q` | [*Runtype*](runtype) |
`R` | [*Runtype*](runtype) |
`S` | [*Runtype*](runtype) |
`T` | [*Runtype*](runtype) |

## Hierarchy

* [*Runtype*](runtype)<[*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>\>

  ↳ **Union20**

## Table of contents

### Properties

- [\_falseWitness](union20#_falsewitness)
- [alternatives](union20#alternatives)
- [match](union20#match)
- [reflect](union20#reflect)
- [tag](union20#tag)

### Methods

- [And](union20#and)
- [Or](union20#or)
- [assert](union20#assert)
- [check](union20#check)
- [guard](union20#guard)
- [validate](union20#validate)
- [withBrand](union20#withbrand)
- [withConstraint](union20#withconstraint)
- [withGuard](union20#withguard)

## Properties

### \_falseWitness

• **\_falseWitness**: [*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L100)

___

### alternatives

• **alternatives**: [A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T]

Defined in: [src/types/union.ts:523](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/union.ts#L523)

___

### match

• **match**: [*Match20*](match20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>

Defined in: [src/types/union.ts:524](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/union.ts#L524)

___

### reflect

• **reflect**: [*Reflect*](../modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L98)

___

### tag

• **tag**: *union*

Defined in: [src/types/union.ts:522](https://github.com/yuhr/runtypes/blob/8a63c0f/src/types/union.ts#L522)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, B\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L45)

___

### assert

▸ **assert**(`x`: *any*): asserts x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\> \| Static<T\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\> \| Static<T\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L23)

___

### check

▸ **check**(`x`: *any*): [*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\> \| Static<T\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is Static<A\> \| Static<B\> \| Static<C\> \| Static<D\> \| Static<E\> \| Static<F\> \| Static<G\> \| Static<H\> \| Static<I\> \| Static<J\> \| Static<K\> \| Static<L\> \| Static<M\> \| Static<N\> \| Static<O\> \| Static<P\> \| Static<Q\> \| Static<R\> \| Static<S\> \| Static<T\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules#result)<[*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules#result)<[*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules#brand)<B, [*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules#brand)<B, [*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules#constraintcheck)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules#constraintcheck)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: [*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules#constraint)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, T, K\>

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
`guard` | (`x`: [*Static*](../modules#static)<A\> \| [*Static*](../modules#static)<B\> \| [*Static*](../modules#static)<C\> \| [*Static*](../modules#static)<D\> \| [*Static*](../modules#static)<E\> \| [*Static*](../modules#static)<F\> \| [*Static*](../modules#static)<G\> \| [*Static*](../modules#static)<H\> \| [*Static*](../modules#static)<I\> \| [*Static*](../modules#static)<J\> \| [*Static*](../modules#static)<K\> \| [*Static*](../modules#static)<L\> \| [*Static*](../modules#static)<M\> \| [*Static*](../modules#static)<N\> \| [*Static*](../modules#static)<O\> \| [*Static*](../modules#static)<P\> \| [*Static*](../modules#static)<Q\> \| [*Static*](../modules#static)<R\> \| [*Static*](../modules#static)<S\> \| [*Static*](../modules#static)<T\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules#constraint)<[*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/8a63c0f/src/runtype.ts#L85)
