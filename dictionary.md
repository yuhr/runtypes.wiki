[runtypes](Home) / [Exports](modules) / Dictionary

# Interface: Dictionary<V, K\>

## Type parameters

Name | Type |
:------ | :------ |
`V` | [*Runtype*](runtype) |
`K` | DictionaryKeyType |

## Hierarchy

* [*Runtype*](runtype)<{ [\_ in K]: Static<V\>}\>

  ↳ **Dictionary**

## Table of contents

### Constructors

- [constructor](dictionary#constructor)

### Properties

- [\_falseWitness](dictionary#_falsewitness)
- [key](dictionary#key)
- [reflect](dictionary#reflect)
- [tag](dictionary#tag)
- [value](dictionary#value)

### Methods

- [And](dictionary#and)
- [Or](dictionary#or)
- [assert](dictionary#assert)
- [check](dictionary#check)
- [guard](dictionary#guard)
- [optional](dictionary#optional)
- [validate](dictionary#validate)
- [withBrand](dictionary#withbrand)
- [withConstraint](dictionary#withconstraint)
- [withGuard](dictionary#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: { [\_ in DictionaryKeyType]: Static<V\>}

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### key

• **key**: *StringLiteralFor*<K\>

Defined in: [src/types/dictionary.ts:23](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/dictionary.ts#L23)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *dictionary*

Defined in: [src/types/dictionary.ts:22](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/dictionary.ts#L22)

___

### value

• **value**: V

Defined in: [src/types/dictionary.ts:24](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/dictionary.ts#L24)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*Dictionary*](modules#dictionary)<V, K\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*Dictionary*](modules#dictionary)<V, K\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*Dictionary*](modules#dictionary)<V, K\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*Dictionary*](modules#dictionary)<V, K\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

___

### assert

▸ **assert**(`x`: *any*): asserts x is { [\_ in DictionaryKeyType]: Static<V\>}

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is { [\_ in DictionaryKeyType]: Static<V\>}

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

___

### check

▸ **check**(`x`: *any*): { [\_ in DictionaryKeyType]: Static<V\>}

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** { [\_ in DictionaryKeyType]: Static<V\>}

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is { [\_ in DictionaryKeyType]: Static<V\>}

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is { [\_ in DictionaryKeyType]: Static<V\>}

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*Dictionary*](modules#dictionary)<V, K\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*Dictionary*](modules#dictionary)<V, K\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<{ [\_ in DictionaryKeyType]: Static<V\>}\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<{ [\_ in DictionaryKeyType]: Static<V\>}\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*Dictionary*](modules#dictionary)<V, K\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*Dictionary*](modules#dictionary)<V, K\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Dictionary*](modules#dictionary)<V, K\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Dictionary*](modules#dictionary)<V, K\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | { [\_ in DictionaryKeyType]: Static<V\>} | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*Dictionary*](modules#dictionary)<V, K\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Dictionary*](modules#dictionary)<V, K\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: { [\_ in DictionaryKeyType]: Static<V\>}) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Dictionary*](modules#dictionary)<V, K\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | { [\_ in DictionaryKeyType]: Static<V\>} | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: { [\_ in DictionaryKeyType]: Static<V\>}) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*Dictionary*](modules#dictionary)<V, K\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
