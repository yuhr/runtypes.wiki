[runtypes](Home) / Exports

# runtypes

## Table of contents

### Classes

- [ValidationError](validationerror)

### Interfaces

- [Array](array)
- [AsyncContract0](asynccontract0)
- [AsyncContract1](asynccontract1)
- [AsyncContract10](asynccontract10)
- [AsyncContract2](asynccontract2)
- [AsyncContract3](asynccontract3)
- [AsyncContract4](asynccontract4)
- [AsyncContract5](asynccontract5)
- [AsyncContract6](asynccontract6)
- [AsyncContract7](asynccontract7)
- [AsyncContract8](asynccontract8)
- [AsyncContract9](asynccontract9)
- [BigInt](bigint)
- [Boolean](boolean)
- [Brand](brand)
- [Constraint](constraint)
- [Contract0](contract0)
- [Contract1](contract1)
- [Contract10](contract10)
- [Contract2](contract2)
- [Contract3](contract3)
- [Contract4](contract4)
- [Contract5](contract5)
- [Contract6](contract6)
- [Contract7](contract7)
- [Contract8](contract8)
- [Contract9](contract9)
- [Dictionary](dictionary)
- [Function](function)
- [InstanceOf](instanceof)
- [InternalRecord](internalrecord)
- [Intersect1](intersect1)
- [Intersect10](intersect10)
- [Intersect2](intersect2)
- [Intersect3](intersect3)
- [Intersect4](intersect4)
- [Intersect5](intersect5)
- [Intersect6](intersect6)
- [Intersect7](intersect7)
- [Intersect8](intersect8)
- [Intersect9](intersect9)
- [Literal](literal)
- [Match1](match1)
- [Match10](match10)
- [Match11](match11)
- [Match12](match12)
- [Match13](match13)
- [Match14](match14)
- [Match15](match15)
- [Match16](match16)
- [Match17](match17)
- [Match18](match18)
- [Match19](match19)
- [Match2](match2)
- [Match20](match20)
- [Match3](match3)
- [Match4](match4)
- [Match5](match5)
- [Match6](match6)
- [Match7](match7)
- [Match8](match8)
- [Match9](match9)
- [Never](never)
- [Number](number)
- [NumberDictionary](numberdictionary)
- [Runtype](runtype)
- [RuntypeBrand](runtypebrand)
- [String](string)
- [StringDictionary](stringdictionary)
- [Symbol](symbol)
- [Tuple0](tuple0)
- [Tuple1](tuple1)
- [Tuple10](tuple10)
- [Tuple2](tuple2)
- [Tuple3](tuple3)
- [Tuple4](tuple4)
- [Tuple5](tuple5)
- [Tuple6](tuple6)
- [Tuple7](tuple7)
- [Tuple8](tuple8)
- [Tuple9](tuple9)
- [Union1](union1)
- [Union10](union10)
- [Union11](union11)
- [Union12](union12)
- [Union13](union13)
- [Union14](union14)
- [Union15](union15)
- [Union16](union16)
- [Union17](union17)
- [Union18](union18)
- [Union19](union19)
- [Union2](union2)
- [Union20](union20)
- [Union3](union3)
- [Union4](union4)
- [Union5](union5)
- [Union6](union6)
- [Union7](union7)
- [Union8](union8)
- [Union9](union9)
- [Unknown](unknown)

### Type aliases

- [Case](modules#case)
- [ConstraintCheck](modules#constraintcheck)
- [Failure](modules#failure)
- [Matcher1](modules#matcher1)
- [Matcher10](modules#matcher10)
- [Matcher11](modules#matcher11)
- [Matcher12](modules#matcher12)
- [Matcher13](modules#matcher13)
- [Matcher14](modules#matcher14)
- [Matcher15](modules#matcher15)
- [Matcher16](modules#matcher16)
- [Matcher17](modules#matcher17)
- [Matcher18](modules#matcher18)
- [Matcher19](modules#matcher19)
- [Matcher2](modules#matcher2)
- [Matcher20](modules#matcher20)
- [Matcher3](modules#matcher3)
- [Matcher4](modules#matcher4)
- [Matcher5](modules#matcher5)
- [Matcher6](modules#matcher6)
- [Matcher7](modules#matcher7)
- [Matcher8](modules#matcher8)
- [Matcher9](modules#matcher9)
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
`T` | [*Runtype*](runtype) |
`Result` | - |

#### Type declaration:

▸ (`v`: [*Static*](modules#static)<T\>): Result

#### Parameters:

Name | Type |
:------ | :------ |
`v` | [*Static*](modules#static)<T\> |

**Returns:** Result

Defined in: [src/types/union.ts:1506](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1506)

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

Defined in: [src/types/constraint.ts:5](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/constraint.ts#L5)

___

### Failure

Ƭ **Failure**: *object*

A failed validation result.

#### Type declaration:

Name | Type | Description |
:------ | :------ | :------ |
`key`? | *string* | A key indicating the location at which validation failed.   |
`message` | *string* | A message indicating the reason validation failed.   |
`success` | *false* | A tag indicating failure.   |

Defined in: [src/result.ts:19](https://github.com/yuhr/runtypes/blob/da2ccc9/src/result.ts#L19)

___

### Matcher1

Ƭ **Matcher1**<A, Z\>: (`x`: [*Static*](modules#static)<A\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> |

**Returns:** Z

Defined in: [src/types/union.ts:1508](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1508)

___

### Matcher10

Ƭ **Matcher10**<A, B, C, D, E, F, G, H, I, J, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> |

**Returns:** Z

Defined in: [src/types/union.ts:1574](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1574)

___

### Matcher11

Ƭ **Matcher11**<A, B, C, D, E, F, G, H, I, J, K, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> |

**Returns:** Z

Defined in: [src/types/union.ts:1599](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1599)

___

### Matcher12

Ƭ **Matcher12**<A, B, C, D, E, F, G, H, I, J, K, L, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> |

**Returns:** Z

Defined in: [src/types/union.ts:1626](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1626)

___

### Matcher13

Ƭ **Matcher13**<A, B, C, D, E, F, G, H, I, J, K, L, M, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> |

**Returns:** Z

Defined in: [src/types/union.ts:1655](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1655)

___

### Matcher14

Ƭ **Matcher14**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> |

**Returns:** Z

Defined in: [src/types/union.ts:1686](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1686)

___

### Matcher15

Ƭ **Matcher15**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> |

**Returns:** Z

Defined in: [src/types/union.ts:1719](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1719)

___

### Matcher16

Ƭ **Matcher16**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> |

**Returns:** Z

Defined in: [src/types/union.ts:1754](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1754)

___

### Matcher17

Ƭ **Matcher17**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> |

**Returns:** Z

Defined in: [src/types/union.ts:1791](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1791)

___

### Matcher18

Ƭ **Matcher18**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> |

**Returns:** Z

Defined in: [src/types/union.ts:1830](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1830)

___

### Matcher19

Ƭ **Matcher19**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> \| [*Static*](modules#static)<S\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> \| [*Static*](modules#static)<S\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> \| [*Static*](modules#static)<S\> |

**Returns:** Z

Defined in: [src/types/union.ts:1871](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1871)

___

### Matcher2

Ƭ **Matcher2**<A, B, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> |

**Returns:** Z

Defined in: [src/types/union.ts:1509](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1509)

___

### Matcher20

Ƭ **Matcher20**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> \| [*Static*](modules#static)<S\> \| [*Static*](modules#static)<T\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> \| [*Static*](modules#static)<S\> \| [*Static*](modules#static)<T\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> \| [*Static*](modules#static)<J\> \| [*Static*](modules#static)<K\> \| [*Static*](modules#static)<L\> \| [*Static*](modules#static)<M\> \| [*Static*](modules#static)<N\> \| [*Static*](modules#static)<O\> \| [*Static*](modules#static)<P\> \| [*Static*](modules#static)<Q\> \| [*Static*](modules#static)<R\> \| [*Static*](modules#static)<S\> \| [*Static*](modules#static)<T\> |

**Returns:** Z

Defined in: [src/types/union.ts:1914](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1914)

___

### Matcher3

Ƭ **Matcher3**<A, B, C, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> |

**Returns:** Z

Defined in: [src/types/union.ts:1510](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1510)

___

### Matcher4

Ƭ **Matcher4**<A, B, C, D, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`D` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> |

**Returns:** Z

Defined in: [src/types/union.ts:1513](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1513)

___

### Matcher5

Ƭ **Matcher5**<A, B, C, D, E, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`D` | [*Runtype*](runtype) |
`E` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> |

**Returns:** Z

Defined in: [src/types/union.ts:1516](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1516)

___

### Matcher6

Ƭ **Matcher6**<A, B, C, D, E, F, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`D` | [*Runtype*](runtype) |
`E` | [*Runtype*](runtype) |
`F` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> |

**Returns:** Z

Defined in: [src/types/union.ts:1519](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1519)

___

### Matcher7

Ƭ **Matcher7**<A, B, C, D, E, F, G, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\>) => Z

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`B` | [*Runtype*](runtype) |
`C` | [*Runtype*](runtype) |
`D` | [*Runtype*](runtype) |
`E` | [*Runtype*](runtype) |
`F` | [*Runtype*](runtype) |
`G` | [*Runtype*](runtype) |
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> |

**Returns:** Z

Defined in: [src/types/union.ts:1528](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1528)

___

### Matcher8

Ƭ **Matcher8**<A, B, C, D, E, F, G, H, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> |

**Returns:** Z

Defined in: [src/types/union.ts:1538](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1538)

___

### Matcher9

Ƭ **Matcher9**<A, B, C, D, E, F, G, H, I, Z\>: (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\>) => Z

#### Type parameters:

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
`Z` | - |

#### Type declaration:

▸ (`x`: [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\>): Z

#### Parameters:

Name | Type |
:------ | :------ |
`x` | [*Static*](modules#static)<A\> \| [*Static*](modules#static)<B\> \| [*Static*](modules#static)<C\> \| [*Static*](modules#static)<D\> \| [*Static*](modules#static)<E\> \| [*Static*](modules#static)<F\> \| [*Static*](modules#static)<G\> \| [*Static*](modules#static)<H\> \| [*Static*](modules#static)<I\> |

**Returns:** Z

Defined in: [src/types/union.ts:1551](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L1551)

___

### PairCase

Ƭ **PairCase**<A, Z\>: [A, [*Case*](modules#case)<A, Z\>]

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |
`Z` | - |

Defined in: [src/match.ts:146](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L146)

___

### Partial

Ƭ **Partial**<O, RO\>: [*InternalRecord*](modules#internalrecord)<O, *true*, RO\>

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |
`RO` | *boolean* |

Defined in: [src/types/record.ts:37](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/record.ts#L37)

___

### Record

Ƭ **Record**<O, RO\>: [*InternalRecord*](modules#internalrecord)<O, *false*, RO\>

#### Type parameters:

Name | Type |
:------ | :------ |
`O` | *object* |
`RO` | *boolean* |

Defined in: [src/types/record.ts:31](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/record.ts#L31)

___

### Reflect

Ƭ **Reflect**: { `tag`: *unknown*  } & [*Runtype*](runtype) \| { `tag`: *never*  } & [*Runtype*](runtype)<never\> \| { `tag`: *void*  } & [*Runtype*](runtype)<void\> \| { `tag`: *boolean*  } & [*Runtype*](runtype)<boolean\> \| { `tag`: *number*  } & [*Runtype*](runtype)<number\> \| { `tag`: *bigint*  } & [*Runtype*](runtype)<bigint\> \| { `tag`: *string*  } & [*Runtype*](runtype)<string\> \| { `tag`: *symbol*  } & [*Runtype*](runtype)<symbol\> \| { `tag`: *literal* ; `value`: LiteralBase  } & [*Runtype*](runtype)<LiteralBase\> \| { `element`: [*Reflect*](modules#reflect) ; `isReadonly`: *boolean* ; `tag`: *array*  } & [*Runtype*](runtype)<ReadonlyArray<unknown\>\> \| { `fields`: { [_: string]: [*Reflect*](modules#reflect);  } ; `isPartial`: *boolean* ; `isReadonly`: *boolean* ; `tag`: *record*  } & [*Runtype*](runtype)<{ readonly[\_ in string]: unknown}\> \| { `key`: *string* \| *number* \| *symbol* ; `tag`: *dictionary* ; `value`: [*Reflect*](modules#reflect)  } & [*Runtype*](runtype)<{ [_: string]: *unknown*;  }\> \| { `components`: [*Reflect*](modules#reflect)[] ; `tag`: *tuple*  } & [*Runtype*](runtype)<unknown[]\> \| { `alternatives`: [*Reflect*](modules#reflect)[] ; `tag`: *union*  } & [*Runtype*](runtype) \| { `intersectees`: [*Reflect*](modules#reflect)[] ; `tag`: *intersect*  } & [*Runtype*](runtype) \| { `tag`: *function*  } & [*Runtype*](runtype)<(...`args`: *any*[]) => *any*\> \| { `args?`: *any* ; `constraint`: [*ConstraintCheck*](modules#constraintcheck)<[*Runtype*](runtype)<never\>\> ; `name?`: *string* ; `tag`: *constraint* ; `underlying`: [*Reflect*](modules#reflect)  } & [*Runtype*](runtype) \| { `ctor`: *Constructor*<unknown\> ; `tag`: *instanceof*  } & [*Runtype*](runtype) \| { `brand`: *string* ; `entity`: [*Reflect*](modules#reflect) ; `tag`: *brand*  } & [*Runtype*](runtype)

Defined in: [src/reflect.ts:6](https://github.com/yuhr/runtypes/blob/da2ccc9/src/reflect.ts#L6)

___

### Result

Ƭ **Result**<T\>: [*Success*](modules#success)<T\> \| [*Failure*](modules#failure)

The result of a type validation.

#### Type parameters:

Name |
:------ |
`T` |

Defined in: [src/result.ts:39](https://github.com/yuhr/runtypes/blob/da2ccc9/src/result.ts#L39)

___

### Static

Ƭ **Static**<A\>: A[*_falseWitness*]

Obtains the static type associated with a Runtype.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype) |

Defined in: [src/runtype.ts:106](https://github.com/yuhr/runtypes/blob/da2ccc9/src/runtype.ts#L106)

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

Defined in: [src/result.ts:4](https://github.com/yuhr/runtypes/blob/da2ccc9/src/result.ts#L4)

___

### Void

Ƭ **Void**: [*Unknown*](modules#unknown)

Defined in: [src/types/void.ts:3](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/void.ts#L3)

## Variables

### BigInt

• **BigInt**: [*BigInt*](modules#bigint)

Validates that a value is a bigint.

Defined in: [src/types/bigint.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/bigint.ts#L10)

___

### Boolean

• **Boolean**: [*Boolean*](modules#boolean)

Validates that a value is a boolean.

Defined in: [src/types/boolean.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/boolean.ts#L10)

___

### Function

• **Function**: [*Function*](modules#function)

Construct a runtype for functions.

Defined in: [src/types/function.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/function.ts#L10)

___

### Never

• **Never**: [*Never*](modules#never)

Validates nothing (unknown fails).

Defined in: [src/types/never.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/never.ts#L10)

___

### Null

• `Const` **Null**: [*Literal*](modules#literal)<*null*\>

An alias for Literal(null).

Defined in: [src/types/literal.ts:48](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/literal.ts#L48)

___

### Number

• **Number**: [*Number*](modules#number)

Validates that a value is a number.

Defined in: [src/types/number.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/number.ts#L10)

___

### RuntypeName

• `Const` **RuntypeName**: unique *symbol*

Defined in: [src/types/brand.ts:3](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/brand.ts#L3)

___

### String

• **String**: [*String*](modules#string)

Validates that a value is a string.

Defined in: [src/types/string.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/string.ts#L10)

___

### Symbol

• **Symbol**: [*Symbol*](modules#symbol)

Validates that a value is a symbol.

Defined in: [src/types/symbol.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/symbol.ts#L10)

___

### Undefined

• `Const` **Undefined**: [*Literal*](modules#literal)<undefined\>

An alias for Literal(undefined).

Defined in: [src/types/literal.ts:43](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/literal.ts#L43)

___

### Unknown

• **Unknown**: [*Unknown*](modules#unknown)

Validates anything, but provides no new type information about it.

Defined in: [src/types/unknown.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/unknown.ts#L10)

___

### Void

• **Void**: [*Unknown*](modules#unknown)

Void is an alias for Unknown

**`deprecated`** Please use Unknown instead

Defined in: [src/types/void.ts:10](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/void.ts#L10)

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

Defined in: [src/types/array.ts:50](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/array.ts#L50)

___

### AsyncContract

▸ **AsyncContract**<Z\>(`Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract0*](asynccontract0)<Z\>

Create a function contract.

#### Type parameters:

Name |
:------ |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract0*](asynccontract0)<Z\>

Defined in: [src/asynccontract.ts:63](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L63)

▸ **AsyncContract**<A, Z\>(`A`: [*Runtype*](runtype)<A\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract1*](asynccontract1)<A, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract1*](asynccontract1)<A, Z\>

Defined in: [src/asynccontract.ts:64](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L64)

▸ **AsyncContract**<A, B, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract2*](asynccontract2)<A, B, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract2*](asynccontract2)<A, B, Z\>

Defined in: [src/asynccontract.ts:65](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L65)

▸ **AsyncContract**<A, B, C, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract3*](asynccontract3)<A, B, C, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract3*](asynccontract3)<A, B, C, Z\>

Defined in: [src/asynccontract.ts:70](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L70)

▸ **AsyncContract**<A, B, C, D, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract4*](asynccontract4)<A, B, C, D, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract4*](asynccontract4)<A, B, C, D, Z\>

Defined in: [src/asynccontract.ts:76](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L76)

▸ **AsyncContract**<A, B, C, D, E, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract5*](asynccontract5)<A, B, C, D, E, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract5*](asynccontract5)<A, B, C, D, E, Z\>

Defined in: [src/asynccontract.ts:83](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L83)

▸ **AsyncContract**<A, B, C, D, E, F, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract6*](asynccontract6)<A, B, C, D, E, F, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract6*](asynccontract6)<A, B, C, D, E, F, Z\>

Defined in: [src/asynccontract.ts:91](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L91)

▸ **AsyncContract**<A, B, C, D, E, F, G, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract7*](asynccontract7)<A, B, C, D, E, F, G, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract7*](asynccontract7)<A, B, C, D, E, F, G, Z\>

Defined in: [src/asynccontract.ts:100](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L100)

▸ **AsyncContract**<A, B, C, D, E, F, G, H, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `H`: [*Runtype*](runtype)<H\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract8*](asynccontract8)<A, B, C, D, E, F, G, H, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`H` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`H` | [*Runtype*](runtype)<H\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract8*](asynccontract8)<A, B, C, D, E, F, G, H, Z\>

Defined in: [src/asynccontract.ts:110](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L110)

▸ **AsyncContract**<A, B, C, D, E, F, G, H, I, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `H`: [*Runtype*](runtype)<H\>, `I`: [*Runtype*](runtype)<I\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract9*](asynccontract9)<A, B, C, D, E, F, G, H, I, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`H` |
`I` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`H` | [*Runtype*](runtype)<H\> |
`I` | [*Runtype*](runtype)<I\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract9*](asynccontract9)<A, B, C, D, E, F, G, H, I, Z\>

Defined in: [src/asynccontract.ts:121](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L121)

▸ **AsyncContract**<A, B, C, D, E, F, G, H, I, J, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `H`: [*Runtype*](runtype)<H\>, `I`: [*Runtype*](runtype)<I\>, `J`: [*Runtype*](runtype)<J\>, `Z`: [*Runtype*](runtype)<Z\>): [*AsyncContract10*](asynccontract10)<A, B, C, D, E, F, G, H, I, J, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`H` |
`I` |
`J` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`H` | [*Runtype*](runtype)<H\> |
`I` | [*Runtype*](runtype)<I\> |
`J` | [*Runtype*](runtype)<J\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*AsyncContract10*](asynccontract10)<A, B, C, D, E, F, G, H, I, J, Z\>

Defined in: [src/asynccontract.ts:133](https://github.com/yuhr/runtypes/blob/da2ccc9/src/asynccontract.ts#L133)

___

### Brand

▸ **Brand**<B, A\>(`brand`: B, `entity`: A): [*Brand*](modules#brand)<B, A\>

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

**Returns:** [*Brand*](modules#brand)<B, A\>

Defined in: [src/types/brand.ts:20](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/brand.ts#L20)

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

Defined in: [src/types/constraint.ts:18](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/constraint.ts#L18)

___

### Contract

▸ **Contract**<Z\>(`Z`: [*Runtype*](runtype)<Z\>): [*Contract0*](contract0)<Z\>

Create a function contract.

#### Type parameters:

Name |
:------ |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract0*](contract0)<Z\>

Defined in: [src/contract.ts:59](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L59)

▸ **Contract**<A, Z\>(`A`: [*Runtype*](runtype)<A\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract1*](contract1)<A, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract1*](contract1)<A, Z\>

Defined in: [src/contract.ts:60](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L60)

▸ **Contract**<A, B, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract2*](contract2)<A, B, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract2*](contract2)<A, B, Z\>

Defined in: [src/contract.ts:61](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L61)

▸ **Contract**<A, B, C, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract3*](contract3)<A, B, C, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract3*](contract3)<A, B, C, Z\>

Defined in: [src/contract.ts:62](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L62)

▸ **Contract**<A, B, C, D, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract4*](contract4)<A, B, C, D, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract4*](contract4)<A, B, C, D, Z\>

Defined in: [src/contract.ts:68](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L68)

▸ **Contract**<A, B, C, D, E, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract5*](contract5)<A, B, C, D, E, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract5*](contract5)<A, B, C, D, E, Z\>

Defined in: [src/contract.ts:75](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L75)

▸ **Contract**<A, B, C, D, E, F, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract6*](contract6)<A, B, C, D, E, F, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract6*](contract6)<A, B, C, D, E, F, Z\>

Defined in: [src/contract.ts:83](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L83)

▸ **Contract**<A, B, C, D, E, F, G, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract7*](contract7)<A, B, C, D, E, F, G, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract7*](contract7)<A, B, C, D, E, F, G, Z\>

Defined in: [src/contract.ts:92](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L92)

▸ **Contract**<A, B, C, D, E, F, G, H, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `H`: [*Runtype*](runtype)<H\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract8*](contract8)<A, B, C, D, E, F, G, H, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`H` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`H` | [*Runtype*](runtype)<H\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract8*](contract8)<A, B, C, D, E, F, G, H, Z\>

Defined in: [src/contract.ts:102](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L102)

▸ **Contract**<A, B, C, D, E, F, G, H, I, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `H`: [*Runtype*](runtype)<H\>, `I`: [*Runtype*](runtype)<I\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract9*](contract9)<A, B, C, D, E, F, G, H, I, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`H` |
`I` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`H` | [*Runtype*](runtype)<H\> |
`I` | [*Runtype*](runtype)<I\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract9*](contract9)<A, B, C, D, E, F, G, H, I, Z\>

Defined in: [src/contract.ts:113](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L113)

▸ **Contract**<A, B, C, D, E, F, G, H, I, J, Z\>(`A`: [*Runtype*](runtype)<A\>, `B`: [*Runtype*](runtype)<B\>, `C`: [*Runtype*](runtype)<C\>, `D`: [*Runtype*](runtype)<D\>, `E`: [*Runtype*](runtype)<E\>, `F`: [*Runtype*](runtype)<F\>, `G`: [*Runtype*](runtype)<G\>, `H`: [*Runtype*](runtype)<H\>, `I`: [*Runtype*](runtype)<I\>, `J`: [*Runtype*](runtype)<J\>, `Z`: [*Runtype*](runtype)<Z\>): [*Contract10*](contract10)<A, B, C, D, E, F, G, H, I, J, Z\>

#### Type parameters:

Name |
:------ |
`A` |
`B` |
`C` |
`D` |
`E` |
`F` |
`G` |
`H` |
`I` |
`J` |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<A\> |
`B` | [*Runtype*](runtype)<B\> |
`C` | [*Runtype*](runtype)<C\> |
`D` | [*Runtype*](runtype)<D\> |
`E` | [*Runtype*](runtype)<E\> |
`F` | [*Runtype*](runtype)<F\> |
`G` | [*Runtype*](runtype)<G\> |
`H` | [*Runtype*](runtype)<H\> |
`I` | [*Runtype*](runtype)<I\> |
`J` | [*Runtype*](runtype)<J\> |
`Z` | [*Runtype*](runtype)<Z\> |

**Returns:** [*Contract10*](contract10)<A, B, C, D, E, F, G, H, I, J, Z\>

Defined in: [src/contract.ts:125](https://github.com/yuhr/runtypes/blob/da2ccc9/src/contract.ts#L125)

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

Defined in: [src/types/dictionary.ts:42](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/dictionary.ts#L42)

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

Defined in: [src/types/dictionary.ts:53](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/dictionary.ts#L53)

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

Defined in: [src/types/dictionary.ts:61](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/dictionary.ts#L61)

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

Defined in: [src/types/constraint.ts:47](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/constraint.ts#L47)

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

Defined in: [src/types/instanceof.ts:12](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/instanceof.ts#L12)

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

Defined in: [src/types/record.ts:46](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/record.ts#L46)

___

### Intersect

▸ **Intersect**<A\>(`A`: *A*): [*Intersect1*](intersect1)<A\>

Construct an intersection runtype from runtypes for its alternatives.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |

**Returns:** [*Intersect1*](intersect1)<A\>

Defined in: [src/types/intersect.ts:138](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L138)

▸ **Intersect**<A, B\>(`A`: *A*, `B`: *B*): [*Intersect2*](intersect2)<A, B\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |

**Returns:** [*Intersect2*](intersect2)<A, B\>

Defined in: [src/types/intersect.ts:139](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L139)

▸ **Intersect**<A, B, C\>(`A`: *A*, `B`: *B*, `C`: *C*): [*Intersect3*](intersect3)<A, B, C\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |

**Returns:** [*Intersect3*](intersect3)<A, B, C\>

Defined in: [src/types/intersect.ts:140](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L140)

▸ **Intersect**<A, B, C, D\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*): [*Intersect4*](intersect4)<A, B, C, D\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |

**Returns:** [*Intersect4*](intersect4)<A, B, C, D\>

Defined in: [src/types/intersect.ts:145](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L145)

▸ **Intersect**<A, B, C, D, E\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*): [*Intersect5*](intersect5)<A, B, C, D, E\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |

**Returns:** [*Intersect5*](intersect5)<A, B, C, D, E\>

Defined in: [src/types/intersect.ts:151](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L151)

▸ **Intersect**<A, B, C, D, E, F\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*): [*Intersect6*](intersect6)<A, B, C, D, E, F\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |

**Returns:** [*Intersect6*](intersect6)<A, B, C, D, E, F\>

Defined in: [src/types/intersect.ts:158](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L158)

▸ **Intersect**<A, B, C, D, E, F, G\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*): [*Intersect7*](intersect7)<A, B, C, D, E, F, G\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |

**Returns:** [*Intersect7*](intersect7)<A, B, C, D, E, F, G\>

Defined in: [src/types/intersect.ts:166](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L166)

▸ **Intersect**<A, B, C, D, E, F, G, H\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*): [*Intersect8*](intersect8)<A, B, C, D, E, F, G, H\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |

**Returns:** [*Intersect8*](intersect8)<A, B, C, D, E, F, G, H\>

Defined in: [src/types/intersect.ts:175](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L175)

▸ **Intersect**<A, B, C, D, E, F, G, H, I\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*): [*Intersect9*](intersect9)<A, B, C, D, E, F, G, H, I\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |

**Returns:** [*Intersect9*](intersect9)<A, B, C, D, E, F, G, H, I\>

Defined in: [src/types/intersect.ts:185](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L185)

▸ **Intersect**<A, B, C, D, E, F, G, H, I, J\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*): [*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |

**Returns:** [*Intersect10*](intersect10)<A, B, C, D, E, F, G, H, I, J\>

Defined in: [src/types/intersect.ts:196](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/intersect.ts#L196)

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

Defined in: [src/types/lazy.ts:6](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/lazy.ts#L6)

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

Defined in: [src/types/literal.ts:27](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/literal.ts#L27)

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

Defined in: [src/types/record.ts:84](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/record.ts#L84)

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

Defined in: [src/types/record.ts:80](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/record.ts#L80)

___

### Tuple

▸ **Tuple**(): [*Tuple0*](tuple0)

Construct a tuple runtype from runtypes for each of its elements.

**Returns:** [*Tuple0*](tuple0)

Defined in: [src/types/tuple.ts:144](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L144)

▸ **Tuple**<A\>(`A`: *A*): [*Tuple1*](tuple1)<A\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |

**Returns:** [*Tuple1*](tuple1)<A\>

Defined in: [src/types/tuple.ts:145](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L145)

▸ **Tuple**<A, B\>(`A`: *A*, `B`: *B*): [*Tuple2*](tuple2)<A, B\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |

**Returns:** [*Tuple2*](tuple2)<A, B\>

Defined in: [src/types/tuple.ts:146](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L146)

▸ **Tuple**<A, B, C\>(`A`: *A*, `B`: *B*, `C`: *C*): [*Tuple3*](tuple3)<A, B, C\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |

**Returns:** [*Tuple3*](tuple3)<A, B, C\>

Defined in: [src/types/tuple.ts:147](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L147)

▸ **Tuple**<A, B, C, D\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*): [*Tuple4*](tuple4)<A, B, C, D\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |

**Returns:** [*Tuple4*](tuple4)<A, B, C, D\>

Defined in: [src/types/tuple.ts:152](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L152)

▸ **Tuple**<A, B, C, D, E\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*): [*Tuple5*](tuple5)<A, B, C, D, E\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |

**Returns:** [*Tuple5*](tuple5)<A, B, C, D, E\>

Defined in: [src/types/tuple.ts:158](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L158)

▸ **Tuple**<A, B, C, D, E, F\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*): [*Tuple6*](tuple6)<A, B, C, D, E, F\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |

**Returns:** [*Tuple6*](tuple6)<A, B, C, D, E, F\>

Defined in: [src/types/tuple.ts:165](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L165)

▸ **Tuple**<A, B, C, D, E, F, G\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*): [*Tuple7*](tuple7)<A, B, C, D, E, F, G\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |

**Returns:** [*Tuple7*](tuple7)<A, B, C, D, E, F, G\>

Defined in: [src/types/tuple.ts:173](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L173)

▸ **Tuple**<A, B, C, D, E, F, G, H\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*): [*Tuple8*](tuple8)<A, B, C, D, E, F, G, H\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |

**Returns:** [*Tuple8*](tuple8)<A, B, C, D, E, F, G, H\>

Defined in: [src/types/tuple.ts:182](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L182)

▸ **Tuple**<A, B, C, D, E, F, G, H, I\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*): [*Tuple9*](tuple9)<A, B, C, D, E, F, G, H, I\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |

**Returns:** [*Tuple9*](tuple9)<A, B, C, D, E, F, G, H, I\>

Defined in: [src/types/tuple.ts:192](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L192)

▸ **Tuple**<A, B, C, D, E, F, G, H, I, J\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*): [*Tuple10*](tuple10)<A, B, C, D, E, F, G, H, I, J\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |

**Returns:** [*Tuple10*](tuple10)<A, B, C, D, E, F, G, H, I, J\>

Defined in: [src/types/tuple.ts:203](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/tuple.ts#L203)

___

### Union

▸ **Union**<A\>(`A`: *A*): [*Union1*](union1)<A\>

Construct a union runtype from runtypes for its alternatives.

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |

**Returns:** [*Union1*](union1)<A\>

Defined in: [src/types/union.ts:530](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L530)

▸ **Union**<A, B\>(`A`: *A*, `B`: *B*): [*Union2*](union2)<A, B\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |

**Returns:** [*Union2*](union2)<A, B\>

Defined in: [src/types/union.ts:531](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L531)

▸ **Union**<A, B, C\>(`A`: *A*, `B`: *B*, `C`: *C*): [*Union3*](union3)<A, B, C\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |

**Returns:** [*Union3*](union3)<A, B, C\>

Defined in: [src/types/union.ts:532](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L532)

▸ **Union**<A, B, C, D\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*): [*Union4*](union4)<A, B, C, D\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |

**Returns:** [*Union4*](union4)<A, B, C, D\>

Defined in: [src/types/union.ts:533](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L533)

▸ **Union**<A, B, C, D, E\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*): [*Union5*](union5)<A, B, C, D, E\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |

**Returns:** [*Union5*](union5)<A, B, C, D, E\>

Defined in: [src/types/union.ts:539](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L539)

▸ **Union**<A, B, C, D, E, F\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*): [*Union6*](union6)<A, B, C, D, E, F\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |

**Returns:** [*Union6*](union6)<A, B, C, D, E, F\>

Defined in: [src/types/union.ts:546](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L546)

▸ **Union**<A, B, C, D, E, F, G\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*): [*Union7*](union7)<A, B, C, D, E, F, G\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |

**Returns:** [*Union7*](union7)<A, B, C, D, E, F, G\>

Defined in: [src/types/union.ts:554](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L554)

▸ **Union**<A, B, C, D, E, F, G, H\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*): [*Union8*](union8)<A, B, C, D, E, F, G, H\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |

**Returns:** [*Union8*](union8)<A, B, C, D, E, F, G, H\>

Defined in: [src/types/union.ts:563](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L563)

▸ **Union**<A, B, C, D, E, F, G, H, I\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*): [*Union9*](union9)<A, B, C, D, E, F, G, H, I\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |

**Returns:** [*Union9*](union9)<A, B, C, D, E, F, G, H, I\>

Defined in: [src/types/union.ts:573](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L573)

▸ **Union**<A, B, C, D, E, F, G, H, I, J\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*): [*Union10*](union10)<A, B, C, D, E, F, G, H, I, J\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |

**Returns:** [*Union10*](union10)<A, B, C, D, E, F, G, H, I, J\>

Defined in: [src/types/union.ts:584](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L584)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*): [*Union11*](union11)<A, B, C, D, E, F, G, H, I, J, K\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |

**Returns:** [*Union11*](union11)<A, B, C, D, E, F, G, H, I, J, K\>

Defined in: [src/types/union.ts:607](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L607)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*): [*Union12*](union12)<A, B, C, D, E, F, G, H, I, J, K, L\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |

**Returns:** [*Union12*](union12)<A, B, C, D, E, F, G, H, I, J, K, L\>

Defined in: [src/types/union.ts:632](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L632)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*): [*Union13*](union13)<A, B, C, D, E, F, G, H, I, J, K, L, M\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |

**Returns:** [*Union13*](union13)<A, B, C, D, E, F, G, H, I, J, K, L, M\>

Defined in: [src/types/union.ts:659](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L659)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*): [*Union14*](union14)<A, B, C, D, E, F, G, H, I, J, K, L, M, N\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |

**Returns:** [*Union14*](union14)<A, B, C, D, E, F, G, H, I, J, K, L, M, N\>

Defined in: [src/types/union.ts:688](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L688)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*, `O`: *O*): [*Union15*](union15)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |
`O` | [*Runtype*](runtype)<unknown, O\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |
`O` | *O* |

**Returns:** [*Union15*](union15)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O\>

Defined in: [src/types/union.ts:719](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L719)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*, `O`: *O*, `P`: *P*): [*Union16*](union16)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |
`O` | [*Runtype*](runtype)<unknown, O\> |
`P` | [*Runtype*](runtype)<unknown, P\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |
`O` | *O* |
`P` | *P* |

**Returns:** [*Union16*](union16)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P\>

Defined in: [src/types/union.ts:752](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L752)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*, `O`: *O*, `P`: *P*, `Q`: *Q*): [*Union17*](union17)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |
`O` | [*Runtype*](runtype)<unknown, O\> |
`P` | [*Runtype*](runtype)<unknown, P\> |
`Q` | [*Runtype*](runtype)<unknown, Q\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |
`O` | *O* |
`P` | *P* |
`Q` | *Q* |

**Returns:** [*Union17*](union17)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q\>

Defined in: [src/types/union.ts:787](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L787)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*, `O`: *O*, `P`: *P*, `Q`: *Q*, `R`: *R*): [*Union18*](union18)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |
`O` | [*Runtype*](runtype)<unknown, O\> |
`P` | [*Runtype*](runtype)<unknown, P\> |
`Q` | [*Runtype*](runtype)<unknown, Q\> |
`R` | [*Runtype*](runtype)<unknown, R\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |
`O` | *O* |
`P` | *P* |
`Q` | *Q* |
`R` | *R* |

**Returns:** [*Union18*](union18)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R\>

Defined in: [src/types/union.ts:824](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L824)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*, `O`: *O*, `P`: *P*, `Q`: *Q*, `R`: *R*, `S`: *S*): [*Union19*](union19)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |
`O` | [*Runtype*](runtype)<unknown, O\> |
`P` | [*Runtype*](runtype)<unknown, P\> |
`Q` | [*Runtype*](runtype)<unknown, Q\> |
`R` | [*Runtype*](runtype)<unknown, R\> |
`S` | [*Runtype*](runtype)<unknown, S\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |
`O` | *O* |
`P` | *P* |
`Q` | *Q* |
`R` | *R* |
`S` | *S* |

**Returns:** [*Union19*](union19)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S\>

Defined in: [src/types/union.ts:863](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L863)

▸ **Union**<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>(`A`: *A*, `B`: *B*, `C`: *C*, `D`: *D*, `E`: *E*, `F`: *F*, `G`: *G*, `H`: *H*, `I`: *I*, `J`: *J*, `K`: *K*, `L`: *L*, `M`: *M*, `N`: *N*, `O`: *O*, `P`: *P*, `Q`: *Q*, `R`: *R*, `S`: *S*, `T`: *T*): [*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`K` | [*Runtype*](runtype)<unknown, K\> |
`L` | [*Runtype*](runtype)<unknown, L\> |
`M` | [*Runtype*](runtype)<unknown, M\> |
`N` | [*Runtype*](runtype)<unknown, N\> |
`O` | [*Runtype*](runtype)<unknown, O\> |
`P` | [*Runtype*](runtype)<unknown, P\> |
`Q` | [*Runtype*](runtype)<unknown, Q\> |
`R` | [*Runtype*](runtype)<unknown, R\> |
`S` | [*Runtype*](runtype)<unknown, S\> |
`T` | [*Runtype*](runtype)<unknown, T\> |

#### Parameters:

Name | Type |
:------ | :------ |
`A` | *A* |
`B` | *B* |
`C` | *C* |
`D` | *D* |
`E` | *E* |
`F` | *F* |
`G` | *G* |
`H` | *H* |
`I` | *I* |
`J` | *J* |
`K` | *K* |
`L` | *L* |
`M` | *M* |
`N` | *N* |
`O` | *O* |
`P` | *P* |
`Q` | *Q* |
`R` | *R* |
`S` | *S* |
`T` | *T* |

**Returns:** [*Union20*](union20)<A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P, Q, R, S, T\>

Defined in: [src/types/union.ts:904](https://github.com/yuhr/runtypes/blob/da2ccc9/src/types/union.ts#L904)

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

Defined in: [src/decorator.ts:15](https://github.com/yuhr/runtypes/blob/da2ccc9/src/decorator.ts#L15)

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

Defined in: [src/decorator.ts:60](https://github.com/yuhr/runtypes/blob/da2ccc9/src/decorator.ts#L60)

___

### match

▸ **match**<A, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>): [*Matcher1*](modules#matcher1)<A, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |

**Returns:** [*Matcher1*](modules#matcher1)<A, Z\>

Defined in: [src/match.ts:16](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L16)

▸ **match**<A, B, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>): [*Matcher2*](modules#matcher2)<A, B, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |

**Returns:** [*Matcher2*](modules#matcher2)<A, B, Z\>

Defined in: [src/match.ts:17](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L17)

▸ **match**<A, B, C, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>): [*Matcher3*](modules#matcher3)<A, B, C, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |

**Returns:** [*Matcher3*](modules#matcher3)<A, B, C, Z\>

Defined in: [src/match.ts:21](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L21)

▸ **match**<A, B, C, D, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>): [*Matcher4*](modules#matcher4)<A, B, C, D, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |

**Returns:** [*Matcher4*](modules#matcher4)<A, B, C, D, Z\>

Defined in: [src/match.ts:26](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L26)

▸ **match**<A, B, C, D, E, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>, `e`: [*PairCase*](modules#paircase)<E, Z\>): [*Matcher5*](modules#matcher5)<A, B, C, D, E, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |
`e` | [*PairCase*](modules#paircase)<E, Z\> |

**Returns:** [*Matcher5*](modules#matcher5)<A, B, C, D, E, Z\>

Defined in: [src/match.ts:32](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L32)

▸ **match**<A, B, C, D, E, F, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>, `e`: [*PairCase*](modules#paircase)<E, Z\>, `f`: [*PairCase*](modules#paircase)<F, Z\>): [*Matcher6*](modules#matcher6)<A, B, C, D, E, F, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |
`e` | [*PairCase*](modules#paircase)<E, Z\> |
`f` | [*PairCase*](modules#paircase)<F, Z\> |

**Returns:** [*Matcher6*](modules#matcher6)<A, B, C, D, E, F, Z\>

Defined in: [src/match.ts:39](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L39)

▸ **match**<A, B, C, D, E, F, G, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>, `e`: [*PairCase*](modules#paircase)<E, Z\>, `f`: [*PairCase*](modules#paircase)<F, Z\>, `g`: [*PairCase*](modules#paircase)<G, Z\>): [*Matcher7*](modules#matcher7)<A, B, C, D, E, F, G, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |
`e` | [*PairCase*](modules#paircase)<E, Z\> |
`f` | [*PairCase*](modules#paircase)<F, Z\> |
`g` | [*PairCase*](modules#paircase)<G, Z\> |

**Returns:** [*Matcher7*](modules#matcher7)<A, B, C, D, E, F, G, Z\>

Defined in: [src/match.ts:55](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L55)

▸ **match**<A, B, C, D, E, F, G, H, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>, `e`: [*PairCase*](modules#paircase)<E, Z\>, `f`: [*PairCase*](modules#paircase)<F, Z\>, `g`: [*PairCase*](modules#paircase)<G, Z\>, `h`: [*PairCase*](modules#paircase)<H, Z\>): [*Matcher8*](modules#matcher8)<A, B, C, D, E, F, G, H, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |
`e` | [*PairCase*](modules#paircase)<E, Z\> |
`f` | [*PairCase*](modules#paircase)<F, Z\> |
`g` | [*PairCase*](modules#paircase)<G, Z\> |
`h` | [*PairCase*](modules#paircase)<H, Z\> |

**Returns:** [*Matcher8*](modules#matcher8)<A, B, C, D, E, F, G, H, Z\>

Defined in: [src/match.ts:73](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L73)

▸ **match**<A, B, C, D, E, F, G, H, I, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>, `e`: [*PairCase*](modules#paircase)<E, Z\>, `f`: [*PairCase*](modules#paircase)<F, Z\>, `g`: [*PairCase*](modules#paircase)<G, Z\>, `h`: [*PairCase*](modules#paircase)<H, Z\>, `i`: [*PairCase*](modules#paircase)<I, Z\>): [*Matcher9*](modules#matcher9)<A, B, C, D, E, F, G, H, I, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |
`e` | [*PairCase*](modules#paircase)<E, Z\> |
`f` | [*PairCase*](modules#paircase)<F, Z\> |
`g` | [*PairCase*](modules#paircase)<G, Z\> |
`h` | [*PairCase*](modules#paircase)<H, Z\> |
`i` | [*PairCase*](modules#paircase)<I, Z\> |

**Returns:** [*Matcher9*](modules#matcher9)<A, B, C, D, E, F, G, H, I, Z\>

Defined in: [src/match.ts:93](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L93)

▸ **match**<A, B, C, D, E, F, G, H, I, J, Z\>(`a`: [*PairCase*](modules#paircase)<A, Z\>, `b`: [*PairCase*](modules#paircase)<B, Z\>, `c`: [*PairCase*](modules#paircase)<C, Z\>, `d`: [*PairCase*](modules#paircase)<D, Z\>, `e`: [*PairCase*](modules#paircase)<E, Z\>, `f`: [*PairCase*](modules#paircase)<F, Z\>, `g`: [*PairCase*](modules#paircase)<G, Z\>, `h`: [*PairCase*](modules#paircase)<H, Z\>, `i`: [*PairCase*](modules#paircase)<I, Z\>, `j`: [*PairCase*](modules#paircase)<J, Z\>): [*Matcher10*](modules#matcher10)<A, B, C, D, E, F, G, H, I, J, Z\>

#### Type parameters:

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype)<unknown, A\> |
`B` | [*Runtype*](runtype)<unknown, B\> |
`C` | [*Runtype*](runtype)<unknown, C\> |
`D` | [*Runtype*](runtype)<unknown, D\> |
`E` | [*Runtype*](runtype)<unknown, E\> |
`F` | [*Runtype*](runtype)<unknown, F\> |
`G` | [*Runtype*](runtype)<unknown, G\> |
`H` | [*Runtype*](runtype)<unknown, H\> |
`I` | [*Runtype*](runtype)<unknown, I\> |
`J` | [*Runtype*](runtype)<unknown, J\> |
`Z` | - |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*PairCase*](modules#paircase)<A, Z\> |
`b` | [*PairCase*](modules#paircase)<B, Z\> |
`c` | [*PairCase*](modules#paircase)<C, Z\> |
`d` | [*PairCase*](modules#paircase)<D, Z\> |
`e` | [*PairCase*](modules#paircase)<E, Z\> |
`f` | [*PairCase*](modules#paircase)<F, Z\> |
`g` | [*PairCase*](modules#paircase)<G, Z\> |
`h` | [*PairCase*](modules#paircase)<H, Z\> |
`i` | [*PairCase*](modules#paircase)<I, Z\> |
`j` | [*PairCase*](modules#paircase)<J, Z\> |

**Returns:** [*Matcher10*](modules#matcher10)<A, B, C, D, E, F, G, H, I, J, Z\>

Defined in: [src/match.ts:115](https://github.com/yuhr/runtypes/blob/da2ccc9/src/match.ts#L115)
