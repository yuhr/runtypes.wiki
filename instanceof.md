[runtypes](Home) / [Exports](modules) / InstanceOf

# Interface: InstanceOf<V\>

## Type parameters

Name |
:------ |
`V` |

## Hierarchy

* [*Runtype*](runtype)<V\>

  ↳ **InstanceOf**

## Table of contents

### Constructors

- [constructor](instanceof#constructor)

### Properties

- [\_falseWitness](instanceof#_falsewitness)
- [ctor](instanceof#ctor)
- [reflect](instanceof#reflect)
- [tag](instanceof#tag)

### Methods

- [And](instanceof#and)
- [Or](instanceof#or)
- [assert](instanceof#assert)
- [check](instanceof#check)
- [guard](instanceof#guard)
- [optional](instanceof#optional)
- [validate](instanceof#validate)
- [withBrand](instanceof#withbrand)
- [withConstraint](instanceof#withconstraint)
- [withGuard](instanceof#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: V

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### ctor

• **ctor**: *Constructor*<V\>

Defined in: [src/types/instanceof.ts:11](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/instanceof.ts#L11)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *instanceof*

Defined in: [src/types/instanceof.ts:10](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/instanceof.ts#L10)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*InstanceOf*](modules#instanceof)<V\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*InstanceOf*](modules#instanceof)<V\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*InstanceOf*](modules#instanceof)<V\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*InstanceOf*](modules#instanceof)<V\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

___

### assert

▸ **assert**(`x`: *any*): asserts x is V

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is V

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

___

### check

▸ **check**(`x`: *any*): V

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** V

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is V

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is V

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*InstanceOf*](modules#instanceof)<V\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*InstanceOf*](modules#instanceof)<V\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<V\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<V\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*InstanceOf*](modules#instanceof)<V\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*InstanceOf*](modules#instanceof)<V\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*InstanceOf*](modules#instanceof)<V\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*InstanceOf*](modules#instanceof)<V\>, T, K\>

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
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*InstanceOf*](modules#instanceof)<V\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*InstanceOf*](modules#instanceof)<V\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: V) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*InstanceOf*](modules#instanceof)<V\>, T, K\>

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
`guard` | (`x`: V) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*InstanceOf*](modules#instanceof)<V\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
