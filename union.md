[runtypes](Home) / [Exports](modules) / Union

# Interface: Union<A\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | readonly [Rt, ...Rt[]] |

## Hierarchy

* [*Runtype*](runtype)<{ [key in keyof A]: A[key] extends Rt ? Static<A[key]\> : unknown}[*number*]\>

  ↳ **Union**

## Table of contents

### Constructors

- [constructor](union#constructor)

### Properties

- [\_falseWitness](union#_falsewitness)
- [alternatives](union#alternatives)
- [match](union#match)
- [reflect](union#reflect)
- [tag](union#tag)

### Methods

- [And](union#and)
- [Or](union#or)
- [assert](union#assert)
- [check](union#check)
- [guard](union#guard)
- [optional](union#optional)
- [validate](union#validate)
- [withBrand](union#withbrand)
- [withConstraint](union#withconstraint)
- [withGuard](union#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### alternatives

• **alternatives**: A

Defined in: [src/types/union.ts:13](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L13)

___

### match

• **match**: [*Match*](match)<A\>

Defined in: [src/types/union.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L14)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *union*

Defined in: [src/types/union.ts:12](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L12)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*Union*](modules#union)<A\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*Union*](modules#union)<A\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*Union*](modules#union)<A\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*Union*](modules#union)<A\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

___

### assert

▸ **assert**(`x`: *any*): asserts x is { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[number]

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[number]

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

___

### check

▸ **check**(`x`: *any*): { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[number]

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[number]

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*Union*](modules#union)<A\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*Union*](modules#union)<A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<{ [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<{ [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*Union*](modules#union)<A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*Union*](modules#union)<A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Union*](modules#union)<A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Union*](modules#union)<A\>, T, K\>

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
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*Union*](modules#union)<A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Union*](modules#union)<A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Union*](modules#union)<A\>, T, K\>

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
`guard` | (`x`: { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Static<any[any]\> : unknown}[*number*]) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Union*](modules#union)<A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
