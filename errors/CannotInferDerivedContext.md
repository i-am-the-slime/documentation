# `CannotInferDerivedContext` Error

## Example

```purescript
module ShortFailingExample where

import Prelude

newtype App f a = App (f a)
  derive newtype (Show)
```

## Cause

A `derive newtype` or `derive … via` clause attached to a type infers the constraints of its instance. Those constraints can only be on the type's parameters, such as `Show a`. Here the instance needs `Show (f a)`, which is a constraint on a type built from the parameters.

The same error is reported when an instance the derivation needs does not exist at all, such as `Show (Box a)` for a `data Box a` without a `Show` instance.

## Fix

- Write the instance as a standalone declaration with an explicit context:

```purescript
newtype App f a = App (f a)

derive newtype instance Show (f a) => Show (App f a)
```

- Or, if an instance is missing, define or derive it first.
