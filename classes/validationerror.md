[runtypes](../Home) / [Exports](../modules) / ValidationError

# Class: ValidationError

## Hierarchy

* *Error*

  ↳ **ValidationError**

## Table of contents

### Constructors

- [constructor](validationerror#constructor)

### Properties

- [key](validationerror#key)
- [message](validationerror#message)
- [name](validationerror#name)
- [stack](validationerror#stack)
- [prepareStackTrace](validationerror#preparestacktrace)
- [stackTraceLimit](validationerror#stacktracelimit)

### Methods

- [captureStackTrace](validationerror#capturestacktrace)

## Constructors

### constructor

\+ **new ValidationError**(`message`: *string*, `key?`: *string*): [*ValidationError*](validationerror)

#### Parameters:

Name | Type |
:------ | :------ |
`message` | *string* |
`key?` | *string* |

**Returns:** [*ValidationError*](validationerror)

Overrides: void

Defined in: [src/errors.ts:2](https://github.com/yuhr/runtypes/blob/8a63c0f/src/errors.ts#L2)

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

Defined in: [src/errors.ts:2](https://github.com/yuhr/runtypes/blob/8a63c0f/src/errors.ts#L2)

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
