[runtypes](Home) / [Exports](modules) / Intersect

# Interface: Intersect<A\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | readonly [[*Runtype*](runtype), ...Runtype[]] |

## Hierarchy

* [*Runtype*](runtype)<{ [key in keyof A]: A[key] extends Runtype ? function : unknown}[*number*] *extends* (`k`: *infer* I) => *void* ? I : *never*\>

  ↳ **Intersect**

## Table of contents

### Constructors

- [constructor](intersect#constructor)

### Properties

- [\_falseWitness](intersect#_falsewitness)
- [intersectees](intersect#intersectees)
- [reflect](intersect#reflect)
- [tag](intersect#tag)

### Methods

- [And](intersect#and)
- [Or](intersect#or)
- [assert](intersect#assert)
- [check](intersect#check)
- [guard](intersect#guard)
- [optional](intersect#optional)
- [validate](intersect#validate)
- [withBrand](intersect#withbrand)
- [withConstraint](intersect#withconstraint)
- [withGuard](intersect#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### intersectees

• **intersectees**: A

Defined in: [src/types/intersect.ts:16](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/intersect.ts#L16)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *intersect*

Defined in: [src/types/intersect.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/intersect.ts#L15)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*Intersect*](modules#intersect)<A\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*Intersect*](modules#intersect)<A\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*Intersect*](modules#intersect)<A\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*Intersect*](modules#intersect)<A\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

___

### assert

▸ **assert**(`x`: *any*): asserts x is { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[number] extends function ? I : never

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[number] extends function ? I : never

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

___

### check

▸ **check**(`x`: *any*): { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[number] extends function ? I : never

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[number] extends function ? I : never

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*Intersect*](modules#intersect)<A\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*Intersect*](modules#intersect)<A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<{ [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<{ [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*Intersect*](modules#intersect)<A\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*Intersect*](modules#intersect)<A\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Intersect*](modules#intersect)<A\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Intersect*](modules#intersect)<A\>, T, K\>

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
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*Intersect*](modules#intersect)<A\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Intersect*](modules#intersect)<A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Intersect*](modules#intersect)<A\>, T, K\>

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
`guard` | (`x`: { [key in string \| number \| symbol]: A[key] extends Runtype<unknown\> ? function : unknown}[*number*] *extends* (`k`: I) => *void* ? I : *never*) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Intersect*](modules#intersect)<A\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
