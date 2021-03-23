[runtypes](../README.md) / [Exports](../modules.md) / Match3

# Interface: Match3<A, B, C\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | [*Runtype*](runtype.md) |
`B` | [*Runtype*](runtype.md) |
`C` | [*Runtype*](runtype.md) |

## Callable

▸ **Match3**<Z\>(`a`: [*Case*](../modules.md#case)<A, Z\>, `b`: [*Case*](../modules.md#case)<B, Z\>, `c`: [*Case*](../modules.md#case)<C, Z\>): [*Matcher3*](../modules.md#matcher3)<A, B, C, Z\>

#### Type parameters:

Name |
:------ |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`a` | [*Case*](../modules.md#case)<A, Z\> |
`b` | [*Case*](../modules.md#case)<B, Z\> |
`c` | [*Case*](../modules.md#case)<C, Z\> |

**Returns:** [*Matcher3*](../modules.md#matcher3)<A, B, C, Z\>

Defined in: [src/types/union.ts:1015](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/types/union.ts#L1015)
