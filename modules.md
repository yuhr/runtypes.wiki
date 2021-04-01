[runtypes](Home) / Exports

# runtypes

## Table of contents

### Classes

- [ValidationError](validationerror)

### Interfaces

- [Array](array)
- [AsyncContract](asynccontract)
- [BigInt](bigint)
- [Boolean](boolean)
- [Brand](brand)
- [Constraint](constraint)
- [Contract](contract)
- [Dictionary](dictionary)
- [Function](function)
- [InstanceOf](instanceof)
- [InternalRecord](internalrecord)
- [Intersect](intersect)
- [Literal](literal)
- [Match](match)
- [Never](never)
- [Number](number)
- [NumberDictionary](numberdictionary)
- [Optional](optional)
- [Runtype](runtype)
- [RuntypeBrand](runtypebrand)
- [String](string)
- [StringDictionary](stringdictionary)
- [Symbol](symbol)
- [SymbolFor](symbolfor)
- [Tuple](tuple)
- [Union](union)
- [Unknown](unknown)

### Type aliases

- [Case](modules#case)
- [ConstraintCheck](modules#constraintcheck)
- [Details](modules#details)
- [Failcode](modules#failcode)
- [Failure](modules#failure)
- [Matcher](modules#matcher)
- [PairCase](modules#paircase)
- [Partial](modules#partial)
- [Record](modules#record)
- [Reflect](modules#reflect)
- [Result](modules#result)
- [Static](modules#static)
- [Success](modules#success)
- [Void](modules#void)

### Variables

- [BigInt](modules#bigint)
- [Boolean](modules#boolean)
- [Failcode](modules#failcode)
- [Function](modules#function)
- [Never](modules#never)
- [Null](modules#null)
- [Number](modules#number)
- [RuntypeName](modules#runtypename)
- [String](modules#string)
- [Symbol](modules#symbol)
- [Undefined](modules#undefined)
- [Unknown](modules#unknown)
- [Void](modules#void)

### Functions

- [Array](modules#array)
- [AsyncContract](modules#asynccontract)
- [Brand](modules#brand)
- [Constraint](modules#constraint)
- [Contract](modules#contract)
- [Dictionary](modules#dictionary)
- [Guard](modules#guard)
- [InstanceOf](modules#instanceof)
- [InternalRecord](modules#internalrecord)
- [Intersect](modules#intersect)
- [Lazy](modules#lazy)
- [Literal](modules#literal)
- [Optional](modules#optional)
- [Partial](modules#partial)
- [Record](modules#record)
- [Tuple](modules#tuple)
- [Union](modules#union)
- [check](modules#check)
- [checked](modules#checked)
- [match](modules#match)

## Type aliases

### Case

Ƭ **Case**<T, Result\>: (`v`: [*Static*](modules#static)<T\>) => Result

#### Type parameters:

Name | Type |
:------ | :------ |
`T` | Rt |
`Result` | - |

#### Type declaration:

▸ (`v`: [*Static*](modules#static)<T\>): Result

#### Parameters:

Name | Type |
:------ | :------ |
`v` | [*Static*](modules#static)<T\> |

**Returns:** Result

Defined in: [src/types/union.ts:82](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L82)

___

### ConstraintCheck

Ƭ **ConstraintCheck**<A\>: (`x`: [*Static*](modules#static)<A\>) => *boolean* \| *string*

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\>): *boolean* \| *string*

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> |

**Returns:** *boolean* \| *string*

Defined in: [src/types/constraint.ts:6](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L6)

___

### Details

Ƭ **Details**: (*string* \| [*Details*](modules#details))[] \| { [key in string \| number \| symbol]: string \| Details}

A detailed object enumerating where the validation failed exactly.

Defined in: [src/result.ts:4](https://github.com/yuhr/runtypes/blob/3bd4e58/src/result.ts#L4)

___

### Failcode

Ƭ **Failcode**: *typeof* [*Failcode*](modules#failcode)[keyof *typeof* [*Failcode*](modules#failcode)]

A predefined error code indicating what type of failure has occured.

Defined in: [src/result.ts:11](https://github.com/yuhr/runtypes/blob/3bd4e58/src/result.ts#L11)

___

### Failure

Ƭ **Failure**: *object*

A failed validation result.

#### Type declaration:

Name | Type | Description |
:------ | :------ | :------ |
`code` | [*Failcode*](modules#failcode) | An error code assigned to this type of error.   |
`details`? | [*Details*](modules#details) | A detailed object enumerating where the validation failed exactly.   |
`message` | *string* | A message indicating the reason why the validation failed.   |
`success` | *false* | A tag indicating failure.   |

Defined in: [src/result.ts:53](https://github.com/yuhr/runtypes/blob/3bd4e58/src/result.ts#L53)

___

### Matcher

Ƭ **Matcher**<A, Z\>: (`x`: { [key in keyof A]: A[key] extends Rt<infer Type\> ? Type : unknown}[*number*]) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | readonly [Rt, ...Rt[]] |
`Z` | - |

#### Type declaration:

▸ (`x`: { [key in keyof A]: A[key] extends Rt<infer Type\> ? Type : unknown}[*number*]): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | { [key in keyof A]: A[key] extends Rt<infer Type\> ? Type : unknown}[*number*] |

**Returns:** Z

Defined in: [src/types/union.ts:84](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L84)

___

### PairCase

Ƭ **PairCase**<A, Z\>: [A, [*Case*](modules#case)<A, Z\>]

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`Z` | - |

Defined in: [src/match.ts:19](https://github.com/yuhr/runtypes/blob/3bd4e58/src/match.ts#L19)

___

### Partial

Ƭ **Partial**<O, RO\>: [*InternalRecord*](modules#internalrecord)<O, *true*, RO\>

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |
`RO` | *boolean* |

Defined in: [src/types/record.ts:69](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L69)

___

### Record

Ƭ **Record**<O, RO\>: [*InternalRecord*](modules#internalrecord)<O, *false*, RO\>

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |
`RO` | *boolean* |

Defined in: [src/types/record.ts:63](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L63)

___

### Reflect

Ƭ **Reflect**: { `tag`: *unknown*  } & [*Runtype*](runtype) \| { `tag`: *never*  } & [*Runtype*](runtype)<never\> \| { `tag`: *void*  } & [*Runtype*](runtype)<void\> \| { `tag`: *boolean*  } & [*Runtype*](runtype)<boolean\> \| { `tag`: *number*  } & [*Runtype*](runtype)<number\> \| { `tag`: *bigint*  } & [*Runtype*](runtype)<bigint\> \| { `tag`: *string*  } & [*Runtype*](runtype)<string\> \| { `key`: *string* \| *undefined* ; `tag`: *symbol*  } & [*Runtype*](runtype)<symbol\> \| (`key`: *undefined* \| *string*) => [*Runtype*](runtype)<symbol\> & [*Runtype*](runtype)<symbol\> \| { `tag`: *literal* ; `value`: LiteralBase  } & [*Runtype*](runtype)<LiteralBase\> \| { `element`: [*Reflect*](modules#reflect) ; `isReadonly`: *boolean* ; `tag`: *array*  } & [*Runtype*](runtype)<ReadonlyArray<unknown\>\> \| { `fields`: { [_: string]: [*Reflect*](modules#reflect);  } ; `isPartial`: *boolean* ; `isReadonly`: *boolean* ; `tag`: *record*  } & [*Runtype*](runtype)<{ readonly[\_ in string]: unknown}\> \| { `key`: *string* \| *number* \| *symbol* ; `tag`: *dictionary* ; `value`: [*Reflect*](modules#reflect)  } & [*Runtype*](runtype)<{ [_: string]: *unknown*;  }\> \| { `components`: [*Reflect*](modules#reflect)[] ; `tag`: *tuple*  } & [*Runtype*](runtype)<unknown[]\> \| { `alternatives`: [*Reflect*](modules#reflect)[] ; `tag`: *union*  } & [*Runtype*](runtype) \| { `intersectees`: [*Reflect*](modules#reflect)[] ; `tag`: *intersect*  } & [*Runtype*](runtype) \| { `tag`: *optional* ; `underlying`: [*Reflect*](modules#reflect)  } & [*Runtype*](runtype) \| { `tag`: *function*  } & [*Runtype*](runtype)<(...`args`: *any*[]) => *any*\> \| { `args?`: *any* ; `constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Runtype*](runtype)<never\>\> ; `name?`: *string* ; `tag`: *constraint* ; `underlying`: [*Reflect*](modules#reflect)  } & [*Runtype*](runtype) \| { `ctor`: *Constructor*<unknown\> ; `tag`: *instanceof*  } & [*Runtype*](runtype) \| { `brand`: *string* ; `entity`: [*Reflect*](modules#reflect) ; `tag`: *brand*  } & [*Runtype*](runtype)

Defined in: [src/reflect.ts:6](https://github.com/yuhr/runtypes/blob/3bd4e58/src/reflect.ts#L6)

___

### Result

Ƭ **Result**<T\>: [*Success*](modules#success)<T\> \| [*Failure*](modules#failure)

The result of a type validation.

#### Type parameters:

Name |
:------ |
`T` |

Defined in: [src/result.ts:78](https://github.com/yuhr/runtypes/blob/3bd4e58/src/result.ts#L78)

___

### Static

Ƭ **Static**<A\>: A[*_falseWitness*]

Obtains the static type associated with a Runtype.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | RuntypeBase |

Defined in: [src/runtype.ts:108](https://github.com/yuhr/runtypes/blob/3bd4e58/src/runtype.ts#L108)

___

### Success

Ƭ **Success**<T\>: *object*

A successful validation result.

#### Type parameters:

Name |
:------ |
`T` |

#### Type declaration:

Name | Type | Description |
:------ | :------ | :------ |
`success` | *true* | A tag indicating success.   |
`value` | T | The original value, cast to its validated type.   |

Defined in: [src/result.ts:38](https://github.com/yuhr/runtypes/blob/3bd4e58/src/result.ts#L38)

___

### Void

Ƭ **Void**: [*Unknown*](modules#unknown)

Defined in: [src/types/void.ts:3](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/void.ts#L3)

## Variables

### BigInt

• **BigInt**: [*BigInt*](modules#bigint)

Validates that a value is a bigint.

Defined in: [src/types/bigint.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/bigint.ts#L14)

___

### Boolean

• **Boolean**: [*Boolean*](modules#boolean)

Validates that a value is a boolean.

Defined in: [src/types/boolean.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/boolean.ts#L14)

___

### Failcode

• **Failcode**: *object*

#### Type declaration:

Name | Type |
:------ | :------ |
`ARGUMENT_INCORRECT` | *ARGUMENT_INCORRECT* |
`CONSTRAINT_FAILED` | *CONSTRAINT_FAILED* |
`CONTENT_INCORRECT` | *CONTENT_INCORRECT* |
`KEY_INCORRECT` | *KEY_INCORRECT* |
`NOTHING_EXPECTED` | *NOTHING_EXPECTED* |
`PROPERTY_MISSING` | *PROPERTY_MISSING* |
`PROPERTY_PRESENT` | *PROPERTY_PRESENT* |
`RETURN_INCORRECT` | *RETURN_INCORRECT* |
`TYPE_INCORRECT` | *TYPE_INCORRECT* |
`VALUE_INCORRECT` | *VALUE_INCORRECT* |

Defined in: [src/result.ts:12](https://github.com/yuhr/runtypes/blob/3bd4e58/src/result.ts#L12)

___

### Function

• **Function**: [*Function*](modules#function)

Construct a runtype for functions.

Defined in: [src/types/function.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/function.ts#L14)

___

### Never

• **Never**: [*Never*](modules#never)

Validates nothing (unknown fails).

Defined in: [src/types/never.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/never.ts#L14)

___

### Null

• `Const` **Null**: [*Literal*](modules#literal)<*null*\>

An alias for Literal(null).

Defined in: [src/types/literal.ts:48](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/literal.ts#L48)

___

### Number

• **Number**: [*Number*](modules#number)

Validates that a value is a number.

Defined in: [src/types/number.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/number.ts#L14)

___

### RuntypeName

• `Const` **RuntypeName**: unique *symbol*

Defined in: [src/types/brand.ts:4](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/brand.ts#L4)

___

### String

• **String**: [*String*](modules#string)

Validates that a value is a string.

Defined in: [src/types/string.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/string.ts#L14)

___

### Symbol

• **Symbol**: [*Symbol*](modules#symbol)

Validates that a value is a symbol, regardless of whether it is keyed or not.

Defined in: [src/types/symbol.ts:41](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/symbol.ts#L41)

___

### Undefined

• `Const` **Undefined**: [*Literal*](modules#literal)<undefined\>

An alias for Literal(undefined).

Defined in: [src/types/literal.ts:43](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/literal.ts#L43)

___

### Unknown

• **Unknown**: [*Unknown*](modules#unknown)

Validates anything, but provides no new type information about it.

Defined in: [src/types/unknown.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/unknown.ts#L14)

___

### Void

• **Void**: [*Unknown*](modules#unknown)

Void is an alias for Unknown

**`deprecated`** Please use Unknown instead

Defined in: [src/types/void.ts:10](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/void.ts#L10)

## Functions

### Array

▸ **Array**<E, RO\>(`element`: E): [*Array*](modules#array)<E, *false*\>

#### Type parameters:

Name | Type |
:------ | :------ |
`E` | [*Runtype*](runtype)<unknown, E\> |
`RO` | *boolean* |

#### Parameters:

Name | Type |
:------ | :------ |
`element` | E |

**Returns:** [*Array*](modules#array)<E, *false*\>

Defined in: [src/types/array.ts:49](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/array.ts#L49)

___

### AsyncContract

▸ **AsyncContract**<A, R\>(...`runtypes`: [...A, R]): [*AsyncContract*](modules#asynccontract)<A, R\>

Create a function contract.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | readonly [*Runtype*](runtype)<unknown\>[] |
`R` | [*Runtype*](runtype)<unknown, R\> |

#### Parameters:

Name | Type |
:------ | :------ |
`...runtypes` | [...A, R] |

**Returns:** [*AsyncContract*](modules#asynccontract)<A, R\>

Defined in: [src/asynccontract.ts:23](https://github.com/yuhr/runtypes/blob/3bd4e58/src/asynccontract.ts#L23)

___

### Brand

▸ **Brand**<B, A\>(`brand`: B, `entity`: A): *any*

#### Type parameters:

Name | Type |
:------ | :------ |
`B` | *string* |
`A` | [*Runtype*](runtype)<unknown, A\> |

#### Parameters:

Name | Type |
:------ | :------ |
`brand` | B |
`entity` | A |

**Returns:** *any*

Defined in: [src/types/brand.ts:21](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/brand.ts#L21)

___

### Constraint

▸ **Constraint**<A, T, K\>(`underlying`: A, `constraint`: [*ConstraintCheck*](modules#constraintcheck)<A\>, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<A, T, K\>

#### Type parameters:

Name | Type | Default |
:------ | :------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> | - |
`T` | *unknown* | [*Static*](modules#static)<A\> |
`K` | - | *unknown* |

#### Parameters:

Name | Type |
:------ | :------ |
`underlying` | A |
`constraint` | [*ConstraintCheck*](modules#constraintcheck)<A\> |
`options?` | *object* |
`options.args?` | K |
`options.name?` | *string* |

**Returns:** [*Constraint*](modules#constraint)<A, T, K\>

Defined in: [src/types/constraint.ts:19](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L19)

___

### Contract

▸ **Contract**<A, R\>(...`runtypes`: [...A, R]): [*Contract*](modules#contract)<A, R\>

Create a function contract.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | readonly [*Runtype*](runtype)<unknown\>[] |
`R` | [*Runtype*](runtype)<unknown, R\> |

#### Parameters:

Name | Type |
:------ | :------ |
`...runtypes` | [...A, R] |

**Returns:** [*Contract*](modules#contract)<A, R\>

Defined in: [src/contract.ts:23](https://github.com/yuhr/runtypes/blob/3bd4e58/src/contract.ts#L23)

___

### Dictionary

▸ **Dictionary**<V, K\>(`value`: V, `key?`: K): [*Dictionary*](modules#dictionary)<V, [*Static*](modules#static)<K\>\>

Construct a runtype for arbitrary dictionaries.

#### Type parameters:

Name | Type |
:------ | :------ |
`V` | [*Runtype*](runtype)<unknown, V\> |
`K` | [*Runtype*](runtype)<string \| number \| symbol, K\> |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`value` | V | A `Runtype` for value.   |
`key?` | K | - |

**Returns:** [*Dictionary*](modules#dictionary)<V, [*Static*](modules#static)<K\>\>

Defined in: [src/types/dictionary.ts:44](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/dictionary.ts#L44)

▸ **Dictionary**<V\>(`value`: V, `key`: *string*): [*StringDictionary*](stringdictionary)<V\>

Construct a runtype for arbitrary dictionaries.

**`deprecated`** When you want to specify `key`, pass a `Runtype` for it.

#### Type parameters:

Name | Type |
:------ | :------ |
`V` | [*Runtype*](runtype)<unknown, V\> |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`value` | V | A `Runtype` for value.   |
`key` | *string* | - |

**Returns:** [*StringDictionary*](stringdictionary)<V\>

Defined in: [src/types/dictionary.ts:55](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/dictionary.ts#L55)

▸ **Dictionary**<V\>(`value`: V, `key`: *number*): [*NumberDictionary*](numberdictionary)<V\>

Construct a runtype for arbitrary dictionaries.

**`deprecated`** When you want to specify `key`, pass a `Runtype` for it.

#### Type parameters:

Name | Type |
:------ | :------ |
`V` | [*Runtype*](runtype)<unknown, V\> |

#### Parameters:

Name | Type | Description |
:------ | :------ | :------ |
`value` | V | A `Runtype` for value.   |
`key` | *number* | - |

**Returns:** [*NumberDictionary*](numberdictionary)<V\>

Defined in: [src/types/dictionary.ts:63](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/dictionary.ts#L63)

___

### Guard

▸ `Const`**Guard**<T, K\>(`guard`: (`x`: *unknown*) => x is T, `options?`: { `args?`: K ; `name?`: *string*  }): [*Constraint*](modules#constraint)<[*Unknown*](modules#unknown), T, K\>

#### Type parameters:

Name | Default |
:------ | :------ |
`T` | - |
`K` | *unknown* |

#### Parameters:

Name | Type |
:------ | :------ |
`guard` | (`x`: *unknown*) => x is T |
`options?` | *object* |
`options.args?` | K |
`options.name?` | *string* |

**Returns:** [*Constraint*](modules#constraint)<[*Unknown*](modules#unknown), T, K\>

Defined in: [src/types/constraint.ts:45](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/constraint.ts#L45)

___

### InstanceOf

▸ **InstanceOf**<V\>(`ctor`: *Constructor*<V\>): [*InstanceOf*](modules#instanceof)<V\>

#### Type parameters:

Name |
:------ |
`V` |

#### Parameters:

Name | Type |
:------ | :------ |
`ctor` | *Constructor*<V\> |

**Returns:** [*InstanceOf*](modules#instanceof)<V\>

Defined in: [src/types/instanceof.ts:14](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/instanceof.ts#L14)

___

### InternalRecord

▸ **InternalRecord**<O, Part, RO\>(`fields`: O, `isPartial`: Part, `isReadonly`: RO): [*InternalRecord*](modules#internalrecord)<O, Part, RO\>

Construct a record runtype from runtypes for its values.

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |
`Part` | *boolean* |
`RO` | *boolean* |

#### Parameters:

Name | Type |
:------ | :------ |
`fields` | O |
`isPartial` | Part |
`isReadonly` | RO |

**Returns:** [*InternalRecord*](modules#internalrecord)<O, Part, RO\>

Defined in: [src/types/record.ts:78](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L78)

___

### Intersect

▸ **Intersect**<A\>(...`intersectees`: A): [*Intersect*](modules#intersect)<A\>

Construct an intersection runtype from runtypes for its alternatives.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | readonly [[*Runtype*](runtype)<unknown\>, [*Runtype*](runtype)<unknown\>, A] |

#### Parameters:

Name | Type |
:------ | :------ |
`...intersectees` | A |

**Returns:** [*Intersect*](modules#intersect)<A\>

Defined in: [src/types/intersect.ts:22](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/intersect.ts#L22)

___

### Lazy

▸ **Lazy**<A\>(`delayed`: () => A): A

Construct a possibly-recursive Runtype.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |

#### Parameters:

Name | Type |
:------ | :------ |
`delayed` | () => A |

**Returns:** A

Defined in: [src/types/lazy.ts:6](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/lazy.ts#L6)

___

### Literal

▸ **Literal**<A\>(`valueBase`: A): [*Literal*](modules#literal)<A\>

Construct a runtype for a type literal.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | LiteralBase |

#### Parameters:

Name | Type |
:------ | :------ |
`valueBase` | A |

**Returns:** [*Literal*](modules#literal)<A\>

Defined in: [src/types/literal.ts:29](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/literal.ts#L29)

___

### Optional

▸ **Optional**<R\>(`runtype`: R): [*Optional*](modules#optional)<R\>

Validates optional value.

#### Type parameters:

Name | Type |
:------ | :------ |
`R` | [*Runtype*](runtype)<unknown, R\> |

#### Parameters:

Name | Type |
:------ | :------ |
`runtype` | R |

**Returns:** [*Optional*](modules#optional)<R\>

Defined in: [src/types/optional.ts:13](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/optional.ts#L13)

___

### Partial

▸ **Partial**<O\>(`fields`: O): [*Partial*](modules#partial)<O, *false*\>

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |

#### Parameters:

Name | Type |
:------ | :------ |
`fields` | O |

**Returns:** [*Partial*](modules#partial)<O, *false*\>

Defined in: [src/types/record.ts:142](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L142)

___

### Record

▸ **Record**<O\>(`fields`: O): [*Record*](modules#record)<O, *false*\>

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |

#### Parameters:

Name | Type |
:------ | :------ |
`fields` | O |

**Returns:** [*Record*](modules#record)<O, *false*\>

Defined in: [src/types/record.ts:138](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/record.ts#L138)

___

### Tuple

▸ **Tuple**<T\>(...`components`: T): [*Tuple*](modules#tuple)<T\>

Construct a tuple runtype from runtypes for each of its elements.

#### Type parameters:

Name | Type |
:------ | :------ |
`T` | readonly [*Runtype*](runtype)<unknown\>[] |

#### Parameters:

Name | Type |
:------ | :------ |
`...components` | T |

**Returns:** [*Tuple*](modules#tuple)<T\>

Defined in: [src/types/tuple.ts:19](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/tuple.ts#L19)

___

### Union

▸ **Union**<T\>(...`alternatives`: T): [*Union*](modules#union)<T\>

Construct a union runtype from runtypes for its alternatives.

#### Type parameters:

Name | Type |
:------ | :------ |
`T` | readonly [*RuntypeBase*<unknown\>, *RuntypeBase*<unknown\>, T] |

#### Parameters:

Name | Type |
:------ | :------ |
`...alternatives` | T |

**Returns:** [*Union*](modules#union)<T\>

Defined in: [src/types/union.ts:20](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L20)

___

### check

▸ **check**(`target`: *any*, `propertyKey`: PropKey, `parameterIndex`: *number*): *void*

A parameter decorator. Explicitly mark the parameter as checked on every method call in combination with `@checked` method decorator. The number of `@check` params must be the same as the number of provided runtypes into `@checked`.\
Usage:
```ts
@checked(Runtype1, Runtype3)
method(@check p1: Static1, p2: number, @check p3: Static3) { ... }
```

#### Parameters:

Name | Type |
:------ | :------ |
`target` | *any* |
`propertyKey` | PropKey |
`parameterIndex` | *number* |

**Returns:** *void*

Defined in: [src/decorator.ts:16](https://github.com/yuhr/runtypes/blob/3bd4e58/src/decorator.ts#L16)

___

### checked

▸ **checked**(...`runtypes`: [*Runtype*](runtype)[]): *function*

A method decorator. Takes runtypes as arguments which correspond to the ones of the actual method.

Usually, the number of provided runtypes must be _**the same as**_ or _**less than**_ the actual parameters.

If you explicitly mark which parameter shall be checked using `@check` parameter decorator, the number of `@check` parameters must be _**the same as**_ the runtypes provided into `@checked`.

Usage:
```ts
@checked(Runtype1, Runtype2)
method1(param1: Static1, param2: Static2, param3: any) {
  ...
}

@checked(Runtype1, Runtype3)
method2(@check param1: Static1, param2: any, @check param3: Static3) {
  ...
}
```

#### Parameters:

Name | Type |
:------ | :------ |
`...runtypes` | [*Runtype*](runtype)[] |

**Returns:** (`target`: *any*, `propertyKey`: PropKey, `descriptor`: PropertyDescriptor) => *void*

Defined in: [src/decorator.ts:61](https://github.com/yuhr/runtypes/blob/3bd4e58/src/decorator.ts#L61)

___

### match

▸ **match**<A\>(...`cases`: A): [*Matcher*](modules#matcher)<{ [key in keyof A]: A[key] extends PairCase<infer RT, any\> ? RT : unknown}, { [key in keyof A]: A[key] extends PairCase<any, infer Z\> ? Z : unknown}\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [[*PairCase*](modules#paircase)<any, any\>, ...PairCase<any, any\>[]] |

#### Parameters:

Name | Type |
:------ | :------ |
`...cases` | A |

**Returns:** [*Matcher*](modules#matcher)<{ [key in keyof A]: A[key] extends PairCase<infer RT, any\> ? RT : unknown}, { [key in keyof A]: A[key] extends PairCase<any, infer Z\> ? Z : unknown}\>

Defined in: [src/match.ts:3](https://github.com/yuhr/runtypes/blob/3bd4e58/src/match.ts#L3)
