## Should try

- Debug flag for compiler
  - Dump log with logger
- Unified and better error handling
  - Similar interface as `errors` (enable to wrap other error)
  - Contains position and show the code snippet where error occurred
- AST Definition
  - Should not define `Add`, `Sub`, ... They can be gathered into `BinaryOp` node and `BinOpKind` enum
- Tracing type inference when unification failed
  - To show better error (at least user should know what happened)