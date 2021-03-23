[runtypes](../README.md) / [Exports](../modules.md) / ValidationError

# Class: ValidationError

## Hierarchy

* *Error*

  ↳ **ValidationError**

## Table of contents

### Constructors

- [constructor](validationerror.md#constructor)

### Properties

- [key](validationerror.md#key)
- [message](validationerror.md#message)
- [name](validationerror.md#name)
- [stack](validationerror.md#stack)
- [prepareStackTrace](validationerror.md#preparestacktrace)
- [stackTraceLimit](validationerror.md#stacktracelimit)

### Methods

- [captureStackTrace](validationerror.md#capturestacktrace)

## Constructors

### constructor

\+ **new ValidationError**(`message`: *string*, `key?`: *string*): [*ValidationError*](validationerror.md)

#### Parameters:

Name | Type |
:------ | :------ |
`message` | *string* |
`key?` | *string* |

**Returns:** [*ValidationError*](validationerror.md)

Overrides: void

Defined in: [src/errors.ts:2](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/errors.ts#L2)

## Properties

### key

• `Optional` **key**: *string*

___

### message

• **message**: *string*

Inherited from: void

Defined in: node_modules/typescript/lib/lib.es5.d.ts:974

___

### name

• **name**: *string*= 'ValidationError'

Overrides: void

Defined in: [src/errors.ts:2](https://github.com/yuhr/runtypes/blob/0c3ebb7/src/errors.ts#L2)

___

### stack

• `Optional` **stack**: *string*

Inherited from: void

Defined in: node_modules/typescript/lib/lib.es5.d.ts:975

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: Error, `stackTraces`: CallSite[]) => *any*

Optional override for formatting stack traces

**`see`** https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Type declaration:

▸ (`err`: Error, `stackTraces`: CallSite[]): *any*

#### Parameters:

Name | Type |
:------ | :------ |
`err` | Error |
`stackTraces` | CallSite[] |

**Returns:** *any*

Defined in: node_modules/@types/node/globals.d.ts:11

Inherited from: void

Defined in: node_modules/@types/node/globals.d.ts:11

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: *number*

Inherited from: void

Defined in: node_modules/@types/node/globals.d.ts:13

## Methods

### captureStackTrace

▸ `Static`**captureStackTrace**(`targetObject`: *object*, `constructorOpt?`: Function): *void*

Create .stack property on a target object

#### Parameters:

Name | Type |
:------ | :------ |
`targetObject` | *object* |
`constructorOpt?` | Function |

**Returns:** *void*

Inherited from: void

Defined in: node_modules/@types/node/globals.d.ts:4
