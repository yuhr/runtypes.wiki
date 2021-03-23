[runtypes](../README.md) / [Exports](../modules.md) / Dictionary

# Interface: Dictionary<V, K\>

## Type parameters

Name | Type |
:------ | :------ |
`V` | [*Runtype*](runtype.md) |
`K` | DictionaryKeyType |

## Hierarchy

* [*Runtype*](runtype.md)<{ [\_ in K]: Static<V\>}\>

  ↳ **Dictionary**

## Table of contents

### Constructors

- [constructor](dictionary.md#constructor)

### Properties

- [\_falseWitness](dictionary.md#_falsewitness)
- [key](dictionary.md#key)
- [reflect](dictionary.md#reflect)
- [tag](dictionary.md#tag)
- [value](dictionary.md#value)

### Methods

- [And](dictionary.md#and)
- [Or](dictionary.md#or)
- [assert](dictionary.md#assert)
- [check](dictionary.md#check)
- [guard](dictionary.md#guard)
- [validate](dictionary.md#validate)
- [withBrand](dictionary.md#withbrand)
- [withConstraint](dictionary.md#withconstraint)
- [withGuard](dictionary.md#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• **\_falseWitness**: { [\_ in DictionaryKeyType]: Static<V\>}

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L100)

___

### key

• **key**: *StringLiteralFor*<K\>

Defined in: [src/types/dictionary.ts:21](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/dictionary.ts#L21)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L98)

___

### tag

• **tag**: *dictionary*

Defined in: [src/types/dictionary.ts:20](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/dictionary.ts#L20)

___

### value

• **value**: V

Defined in: [src/types/dictionary.ts:22](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/dictionary.ts#L22)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*Dictionary*](../modules.md#dictionary)<V, K\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*Dictionary*](../modules.md#dictionary)<V, K\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*Dictionary*](../modules.md#dictionary)<V, K\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*Dictionary*](../modules.md#dictionary)<V, K\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L45)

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

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L23)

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

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is { [\_ in DictionaryKeyType]: Static<V\>}

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is { [\_ in DictionaryKeyType]: Static<V\>}

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<{ [\_ in DictionaryKeyType]: Static<V\>}\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<{ [\_ in DictionaryKeyType]: Static<V\>}\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*Dictionary*](../modules.md#dictionary)<V, K\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*Dictionary*](../modules.md#dictionary)<V, K\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*Dictionary*](../modules.md#dictionary)<V, K\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Dictionary*](../modules.md#dictionary)<V, K\>, T, K\>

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
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*Dictionary*](../modules.md#dictionary)<V, K\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*Dictionary*](../modules.md#dictionary)<V, K\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: { [\_ in DictionaryKeyType]: Static<V\>}) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*Dictionary*](../modules.md#dictionary)<V, K\>, T, K\>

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

**Returns:** [*Constraint*](../modules.md#constraint)<[*Dictionary*](../modules.md#dictionary)<V, K\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/runtype.ts#L85)
