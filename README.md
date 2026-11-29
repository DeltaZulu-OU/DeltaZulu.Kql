# DeltaZulu.Kql

[![Unit Tests](https://github.com/DeltaZulu-OU/DeltaZulu.Kql/actions/workflows/unit-tests.yml/badge.svg)](https://github.com/DeltaZulu-OU/DeltaZulu.Kql/actions/workflows/unit-tests.yml)

The estate's KQL type contract. Wraps `Microsoft.Azure.Kusto.Language` and adds
only what that package does not answer.

## The whole public surface

```csharp
public static IReadOnlyList<ScalarSymbol> All { get; }
public static ScalarSymbol? FromName(string typeName);
public static Type ClrCarrier(ScalarSymbol type);
public static bool TryNormalize(object? value, ScalarSymbol target,
                                out KqlValue result, out KqlLossReason reason);
```

That is deliberately small. Aliases, `IsWiderThan` and the `Is*` predicates are
**not** re-exposed — `ScalarSymbol` already answers them, and a second way to ask
is a second answer waiting to disagree.

## Two rules that decide most questions

**The type is declared, never inspected.** Deriving a KQL type by examining a CLR
value's runtime type is a defect. `KqlValue` carries its declared type alongside
the value so nothing downstream has to guess.

**`TryNormalize` never throws and never rounds.** A value that does not fit its
declared type is rejected *as that field* — a typed null plus a `KqlLossReason` —
leaving the rest of the record intact. This refines reject-not-coerce rather than
reversing it: failing a batch and failing a field both refuse to coerce, and
differ only in blast radius.

## Dependency alignment

Version 2.0.0 requires exact Kusto.Language 12.4.1. Rebuild typed consumers against this package; the previous 1.x assembly referenced signed Kusto.Language 9.2.0. The scalar surface, carrier mapping and alias policy remain unchanged. Historical cross-version evidence is retained in CON-0006 and CON-0021.

## Testing

The conformance suite runs against the actual library using a project reference. Packed-consumer qualification is separately required for dependency changes.

A single hostile-matrix test crosses every value in a deliberately nasty set
against every surfaced type and asserts only that nothing throws and every
produced value matches its declared carrier. It found a real defect on first run
— `Math.Abs(long.MinValue)` throws `OverflowException` — which is the argument for
keeping the fixture hostile rather than representative.

## Governance

Governed by `DEC-0003` and constrained by `CON-0001` through `CON-0016` in
[`DeltaZulu-OU/docs`](https://github.com/DeltaZulu-OU/docs). Historical version-span verification is in
`reports/2026-08-15-kusto-language-preflight.md`.
