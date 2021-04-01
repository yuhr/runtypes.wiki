[runtypes](Home) / [Exports](modules) / InternalRecord

# Interface: InternalRecord<O, Part, RO\>

## Type parameters

Name | Type |
:------ | :------ |
`O` | *object* |
`Part` | *boolean* |
`RO` | *boolean* |

## Hierarchy

* [*Runtype*](runtype)<RecordStaticType<O, Part, RO\>\>

  ↳ **InternalRecord**

## Table of contents

### Constructors

- [constructor](internalrecord#constructor)

### Properties

- [\_falseWitness](internalrecord#_falsewitness)
- [fields](internalrecord#fields)
- [isPartial](internalrecord#ispartial)
- [isReadonly](internalrecord#isreadonly)
- [reflect](internalrecord#reflect)
- [tag](internalrecord#tag)

### Methods

- [And](internalrecord#and)
- [Or](internalrecord#or)
- [asPartial](internalrecord#aspartial)
- [asReadonly](internalrecord#asreadonly)
- [assert](internalrecord#assert)
- [check](internalrecord#check)
- [guard](internalrecord#guard)
- [optional](internalrecord#optional)
- [validate](internalrecord#validate)
- [withBrand](internalrecord#withbrand)
- [withConstraint](internalrecord#withconstraint)
- [withGuard](internalrecord#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• `Readonly` **\_falseWitness**: *RecordStaticType*<O, Part, RO\>

Inherited from: [Runtype](runtype).[_falseWitness](runtype#_falsewitness)

Defined in: [src/runtype.ts:39](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L39)

___

### fields

• **fields**: O

Defined in: [src/types/record.ts:55](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L55)

___

### isPartial

• **isPartial**: Part

Defined in: [src/types/record.ts:56](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L56)

___

### isReadonly

• **isReadonly**: RO

Defined in: [src/types/record.ts:57](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L57)

___

### reflect

• `Readonly` **reflect**: [*Reflect*](modules#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype).[reflect](runtype#reflect)

Defined in: [src/runtype.ts:37](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L37)

___

### tag

• **tag**: *record*

Defined in: [src/types/record.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L54)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect*](modules#intersect)<[[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, B]\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect*](modules#intersect)<[[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:54](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L54)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union*](modules#union)<[[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, B]\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union*](modules#union)<[[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, B]\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L49)

___

### asPartial

▸ **asPartial**(): [*InternalRecord*](modules#internalrecord)<O, *true*, RO\>

**Returns:** [*InternalRecord*](modules#internalrecord)<O, *true*, RO\>

Defined in: [src/types/record.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L59)

___

### asReadonly

▸ **asReadonly**(): [*InternalRecord*](modules#internalrecord)<O, Part, *true*\>

**Returns:** [*InternalRecord*](modules#internalrecord)<O, Part, *true*\>

Defined in: [src/types/record.ts:60](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L60)

___

### assert

▸ **assert**(`x`: *any*): asserts x is RecordStaticType<O, Part, RO\>

Verifies that a value conforms to this runtype. When given a value that does
not conform to the runtype, throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** asserts x is RecordStaticType<O, Part, RO\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:15](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L15)

___

### check

▸ **check**(`x`: *any*): *RecordStaticType*<O, Part, RO\>

Verifies that a value conforms to this runtype. If so, returns the same value,
statically typed. Otherwise throws an exception.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** *RecordStaticType*<O, Part, RO\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L21)

___

### guard

▸ **guard**(`x`: *any*): x is RecordStaticType<O, Part, RO\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is RecordStaticType<O, Part, RO\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:32](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L32)

___

### optional

▸ **optional**(): [*Optional*](modules#optional)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>\>

Optionalize this Runtype.

**Returns:** [*Optional*](modules#optional)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:59](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L59)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](modules#result)<RecordStaticType<O, Part, RO\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](modules#result)<RecordStaticType<O, Part, RO\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:27](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L27)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](modules#brand)<B, [*InternalRecord*](modules#internalrecord)<O, Part, RO\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](modules#brand)<B, [*InternalRecord*](modules#internalrecord)<O, Part, RO\>\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:102](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L102)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | { readonly[K in string \| number \| symbol]?: Static<O[K]\>} \| { [K in string \| number \| symbol]?: Static<O[K]\>} \| {} \| {} | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:74](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L74)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: *RecordStaticType*<O, Part, RO\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | { readonly[K in string \| number \| symbol]?: Static<O[K]\>} \| { [K in string \| number \| symbol]?: Static<O[K]\>} \| {} \| {} | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: *RecordStaticType*<O, Part, RO\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](modules#constraint)<[*InternalRecord*](modules#internalrecord)<O, Part, RO\>, T, K\>

Inherited from: [Runtype](runtype)

Defined in: [src/runtype.ts:94](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L94)
