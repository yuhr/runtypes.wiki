[runtypes](Home) / [Exports](modules) / ValidationError

# Class: ValidationError

## Hierarchy

* *Error*

  ↳ **ValidationError**

## Table of contents

### Constructors

- [constructor](validationerror#constructor)

### Properties

- [code](validationerror#code)
- [details](validationerror#details)
- [message](validationerror#message)
- [name](validationerror#name)
- [stack](validationerror#stack)
- [prepareStackTrace](validationerror#preparestacktrace)
- [stackTraceLimit](validationerror#stacktracelimit)

### Methods

- [captureStackTrace](validationerror#capturestacktrace)

## Constructors

### constructor

\+ **new ValidationError**(`failure`: [*Failure*](modules#failure)): [*ValidationError*](validationerror)

#### Parameters:

Name | Type |
:------ | :------ |
`failure` | [*Failure*](modules#failure) |

**Returns:** [*ValidationError*](validationerror)

Overrides: void

Defined in: [src/errors.ts:6](https://github.com/yuhr/runtypes/blob/3bd4e58/src/errors.ts#L6)

## Properties

### code

• **code**: [*Failcode*](modules#failcode)

Defined in: [src/errors.ts:5](https://github.com/yuhr/runtypes/blob/3bd4e58/src/errors.ts#L5)

___

### details

• `Optional` **details**: [*Details*](modules#details)

Defined in: [src/errors.ts:6](https://github.com/yuhr/runtypes/blob/3bd4e58/src/errors.ts#L6)

___

### message

• **message**: *string*

Inherited from: void

Defined in: node_modules/typescript/lib/lib.es5.d.ts:974

___

### name

• **name**: *string*= 'ValidationError'

Overrides: void

Defined in: [src/errors.ts:4](https://github.com/yuhr/runtypes/blob/3bd4e58/src/errors.ts#L4)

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
