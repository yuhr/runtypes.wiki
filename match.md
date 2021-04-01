[runtypes](Home) / [Exports](modules) / Match

# Interface: Match<A\>

## Type parameters

Name | Type |
:------ | :------ |
`A` | readonly [Rt, ...Rt[]] |

## Callable

▸ **Match**<Z\>(...`a`: { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Case<any[any], Z\> : never}): [*Matcher*](modules#matcher)<A, Z\>

#### Type parameters:

Name |
:------ |
`Z` |

#### Parameters:

Name | Type |
:------ | :------ |
`...a` | { [key in string \| number \| symbol]: A[key] extends RuntypeBase<unknown\> ? Case<any[any], Z\> : never} |

**Returns:** [*Matcher*](modules#matcher)<A, Z\>

Defined in: [src/types/union.ts:78](https://github.com/yuhr/runtypes/blob/3bd4e58/src/types/union.ts#L78)
