[runtypes](../README.md) / [Exports](../modules.md) / InternalRecord

# Interface: InternalRecord<O, Part, RO\>

## Type parameters

Name | Type |
:------ | :------ |
`O` | *object* |
`Part` | *boolean* |
`RO` | *boolean* |

## Hierarchy

* [*Runtype*](runtype.md)<RecordStaticType<O, Part, RO\>\>

  ↳ **InternalRecord**

## Table of contents

### Constructors

- [constructor](internalrecord.md#constructor)

### Properties

- [\_falseWitness](internalrecord.md#_falsewitness)
- [fields](internalrecord.md#fields)
- [isPartial](internalrecord.md#ispartial)
- [isReadonly](internalrecord.md#isreadonly)
- [reflect](internalrecord.md#reflect)
- [tag](internalrecord.md#tag)

### Methods

- [And](internalrecord.md#and)
- [Or](internalrecord.md#or)
- [asPartial](internalrecord.md#aspartial)
- [asReadonly](internalrecord.md#asreadonly)
- [assert](internalrecord.md#assert)
- [check](internalrecord.md#check)
- [guard](internalrecord.md#guard)
- [validate](internalrecord.md#validate)
- [withBrand](internalrecord.md#withbrand)
- [withConstraint](internalrecord.md#withconstraint)
- [withGuard](internalrecord.md#withguard)

## Constructors

### constructor

• **constructor**: *object*

Inherited from: void

## Properties

### \_falseWitness

• **\_falseWitness**: *RecordStaticType*<O, Part, RO\>

Inherited from: [Runtype](runtype.md).[_falseWitness](runtype.md#_falsewitness)

Defined in: [src/runtype.ts:100](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L100)

___

### fields

• **fields**: O

Defined in: [src/types/record.ts:23](https://github.com/yuhr/runtypes/blob/4601c03/src/types/record.ts#L23)

___

### isPartial

• **isPartial**: Part

Defined in: [src/types/record.ts:24](https://github.com/yuhr/runtypes/blob/4601c03/src/types/record.ts#L24)

___

### isReadonly

• **isReadonly**: RO

Defined in: [src/types/record.ts:25](https://github.com/yuhr/runtypes/blob/4601c03/src/types/record.ts#L25)

___

### reflect

• **reflect**: [*Reflect*](../modules.md#reflect)

Convert this to a Reflect, capable of introspecting the structure of the type.

Inherited from: [Runtype](runtype.md).[reflect](runtype.md#reflect)

Defined in: [src/runtype.ts:98](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L98)

___

### tag

• **tag**: *record*

Defined in: [src/types/record.ts:22](https://github.com/yuhr/runtypes/blob/4601c03/src/types/record.ts#L22)

## Methods

### And

▸ **And**<B\>(`B`: B): [*Intersect2*](intersect2.md)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, B\>

Intersect this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Intersect2*](intersect2.md)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:50](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L50)

___

### Or

▸ **Or**<B\>(`B`: B): [*Union2*](union2.md)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, B\>

Union this Runtype with another.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | [*Runtype*](runtype.md)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`B` | B |

**Returns:** [*Union2*](union2.md)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, B\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:45](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L45)

___

### asPartial

▸ **asPartial**(): [*InternalRecord*](../modules.md#internalrecord)<O, *true*, RO\>

**Returns:** [*InternalRecord*](../modules.md#internalrecord)<O, *true*, RO\>

Defined in: [src/types/record.ts:27](https://github.com/yuhr/runtypes/blob/4601c03/src/types/record.ts#L27)

___

### asReadonly

▸ **asReadonly**(): [*InternalRecord*](../modules.md#internalrecord)<O, Part, *true*\>

**Returns:** [*InternalRecord*](../modules.md#internalrecord)<O, Part, *true*\>

Defined in: [src/types/record.ts:28](https://github.com/yuhr/runtypes/blob/4601c03/src/types/record.ts#L28)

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

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:23](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L23)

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

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:29](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L29)

___

### guard

▸ **guard**(`x`: *any*): x is RecordStaticType<O, Part, RO\>

A type guard for this runtype.

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** x is RecordStaticType<O, Part, RO\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:40](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L40)

___

### validate

▸ **validate**(`x`: *any*): [*Result*](../modules.md#result)<RecordStaticType<O, Part, RO\>\>

Validates that a value conforms to this type, and returns a result indicating
success or failure (does not throw).

#### Parameters:

Name | Type |
:------ | :------ |
`x` | *any* |

**Returns:** [*Result*](../modules.md#result)<RecordStaticType<O, Part, RO\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:35](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L35)

___

### withBrand

▸ **withBrand**<B\>(`brand`: B): [*Brand*](../modules.md#brand)<B, [*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>\>

Adds a brand to the type.

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |

**Returns:** [*Brand*](../modules.md#brand)<B, [*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:93](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L93)

___

### withConstraint

▸ **withConstraint**<T, K\>(`constraint`: [*ConstraintCheck*](../modules.md#constraintcheck)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, T, K\>

Use an arbitrary constraint function to validate a runtype, and optionally
to change its name and/or its static type.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | { readonly[K in string \| number \| symbol]?: Static<O[K]\>} \| { [K in string \| number \| symbol]?: Static<O[K]\>} \| { readonly[K in string \| number \| symbol]: Static<O[K]\>} \| { [K in string \| number \| symbol]: Static<O[K]\>} | - | Optionally override the static type of the resulting runtype   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`constraint` | [*ConstraintCheck*](../modules.md#constraintcheck)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>\> | Custom function that returns `true` if the constraint is satisfied, `false` or a custom error message if not.   |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:65](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L65)

___

### withGuard

▸ **withGuard**<T, K\>(`guard`: (`x`: *RecordStaticType*<O, Part, RO\>) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](../modules.md#constraint)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, T, K\>

Helper function to convert an underlying Runtype into another static type
via a type guard function.  The static type of the runtype is inferred from
the type of the guard function.

#### Type parameters:

Name | Type | Default | Description |
:------ | :------ | :------ | :------ |
`T` | { readonly[K in string \| number \| symbol]?: Static<O[K]\>} \| { [K in string \| number \| symbol]?: Static<O[K]\>} \| { readonly[K in string \| number \| symbol]: Static<O[K]\>} \| { [K in string \| number \| symbol]: Static<O[K]\>} | - | Typically inferred from the return type of the type guard function, so usually not needed to specify manually.   |
`K` | - | *unknown* | - |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`guard` | (`x`: *RecordStaticType*<O, Part, RO\>) => x is T | Type guard function (see https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards)    |
`options?` | *object* | - |
`options.args?` | K | - |
`options.name?` | *string* | - |

**Returns:** [*Constraint*](../modules.md#constraint)<[*InternalRecord*](../modules.md#internalrecord)<O, Part, RO\>, T, K\>

Inherited from: [Runtype](runtype.md)

Defined in: [src/runtype.ts:85](https://github.com/yuhr/runtypes/blob/4601c03/src/runtype.ts#L85)
