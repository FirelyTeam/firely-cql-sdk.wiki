Here we document any nonconformity in the [specification tests](https://cql.hl7.org/tests.html).

## Arithmetic Functions
### DecimalMinValue
**Expression:**

`minimum Decimal`

**Expected result:**

`-99999999999999999999.99999999`

**Actual output:**

`-79228162514264337593543950335`

**Rationale:**

Per the [spec](https://cql.hl7.org/09-b-cqlreference.html#minimum):

> Note that if implementations support larger and/or more precise values than the minimum required precision and scale for Decimal, DateTime, and Time values, they will return the minimum representable decimal for the implementation.

Since the SDK uses the [C# decimal type](https://learn.microsoft.com/en-us/dotnet/api/system.decimal?view=net-8.0) to represent the ELM System.Decimal type, we can represent smaller decimals than the minimum required by the specification.

**Action:**

Test skipped

**Recommendation:**

Change the expression in the test to be `minimum Decimal <= -99999999999999999999.99999999` with an expected output of `true`

### DecimalMaxValue
**Expression:**

`maximum Decimal`

**Expected result:**

`99999999999999999999.99999999`

**Actual output:**

`79228162514264337593543950335`

**Rationale:**

Per the [spec](https://cql.hl7.org/09-b-cqlreference.html#minimum):

> Note that if implementations support larger and/or more precise values than the minimum required precision and scale for Decimal, DateTime, and Time values, they will return the minimum representable decimal for the implementation.

Since the SDK uses the [C# decimal type](https://learn.microsoft.com/en-us/dotnet/api/system.decimal?view=net-8.0) to represent the ELM System.Decimal type, we can represent larger decimals than the maximum required by the specification.

**Action:**

Test skipped

**Recommendation:**

Change the expression in the test to be `maximum Decimal >= 99999999999999999999.99999999` with an expected output of `true`

### Multiply1CMBy2CM
**Expression:**

`1.0 'cm' * 2.0 'cm'`

**Expected result:**

`2.0'cm2'`

**Actual output:**

[Runtime error](https://learn.microsoft.com/en-us/dotnet/api/system.notsupportedexception?view=net-8.0)

**Rationale:**

Unit arithmetic is not yet supported.  Quantities used in arithmetic expressions must have the default UCUM unit of `1`.

**Action:**

Test skipped

### Power2ToNeg2

**Expression:**

`Power(2, -2)`

**Expected result:**

`0.25`

**Actual output:**

`0`

**Rationale:**

As converted to ELM, the result type of this expression is defined to be `System.Integer`.  Obeying this result type requires that we truncate from `0.25`, the mathematically correct result, to `0`.

**Action:**

Test skipped

**Recommendation:**

The [spec](https://cql.hl7.org/09-b-cqlreference.html#power) discusses behavior for mixed argument types, but does not explicitly state that when `Power` is used with two `Integer` arguments that the result type should also be an `Integer` and decimal portions will be truncated.  Given the behavior of the cql-to-elm reference implementation, that behavior is established.  This contradicts the expected result of the test.  Either the translator has to be updated to match the test, or the test should have an expected outcome of `0`.  In both cases, the spec should be updated to clarify this.

### RoundNeg0D5

**Expression:**

`Round(-0.5)`

**Expected result:**

`0.0`

**Actual output:**

`0.0`

**Rationale:**

The [spec](https://cql.hl7.org/09-b-cqlreference.html#round) uses the language "traditional round" to describe the rounding method.  .NET defines [five rounding strategies](https://learn.microsoft.com/en-us/dotnet/api/system.midpointrounding?view=net-8.0#fields), none of which is named "traditional".  Based on the expectations of the cumulative rounding tests, "traditional" round is the "to zero" strategy.

> The strategy of directed rounding toward zero, with the result closest to and no greater in magnitude than the infinitely precise result.

**Recommendation:**

Clarify the rounding strategy in the specification and include an example with negative numbers.

### Exp1

**Expression:**

`Round(Exp(1), 8)`

**Expected result:**

`2.71828183`

**Actual output:**

`2.71828182`

**Rationale:**

This test contradicts the rounding strategy of "to zero" that must be be employed for all other tests involving the `Round` keyword to pass.

**Action**

Test skipped

**Recommendation:**

Clarify the rounding strategy in the specification and update the expected result of this, and other tests involving `Round`, to be consistent.

### Ln1000

See **Exp1**

### Ln1000.0

See **Exp1**