# DeltaZulu.Kql

The DeltaZulu KQL type contract. Wraps `Microsoft.Azure.Kusto.Language` and adds
only what that package does not answer.

- `KqlTypes.All` — the ten surfaced scalar types
- `KqlTypes.FromName` — name and alias resolution
- `KqlTypes.ClrCarrier` — the CLR type carrying each scalar
- `KqlTypes.TryNormalize` — per-field normalisation that never throws, never rounds

The type is **declared, never inspected**. Deriving a KQL type by examining a CLR
value's runtime type is a defect.

Version 2.0.0 requires exact Kusto.Language 12.4.1. Rebuild typed consumers against the aligned assembly; this is a dependency-identity breaking change from 1.x. Scalar semantics are unchanged.
