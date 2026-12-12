# `InvalidDeriveClauseKind` Error

## Example

```purescript
module ShortFailingExample where

import Prelude

newtype Score = Score Int
  derive newtype (Functor)
```

## Cause

A `derive newtype` or `derive … via` clause attached to a type derives an instance for the type applied to its parameters, leaving off as many trailing parameters as needed to match the kind the class expects. Here `Functor` expects a type of kind `Type -> Type`, but `Score` has kind `Type` and no parameters to leave off.

## Fix

- Derive classes whose argument has a kind the type can have, or remove the clause.
