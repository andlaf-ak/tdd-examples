# Step 3: After Grace Period — TDD

## Requirement

> "After the grace period, customers get a pro-rata refund based on unused days."

---

## 🔴 RED: Write the Failing Test

```python
def test_should_return_pro_rata_refund_when_cancelled_after_grace_period(self):
    start_date = date(2024, 1, 1)
    cancellation_date = date(2024, 4, 10)  # 100 days later
    policy = Policy("POL-001", 1200.00, start_date)

    result = self.cancellation_service.cancel(policy, cancellation_date)

    # 265 days remaining out of 365 = (265/365) * 1200 = 871.23
    assert result.refund_amount == pytest.approx(871.23, rel=0.01)
```

```
❌ FAILED
   AssertionError: assert 1200.0 == 871.23 ± 8.7e+00
```

The code returns full refund (1200.00) but we expect pro-rata (871.23).

---

## 🟢 GREEN: Hard-Code It

```python
class CancellationService:
    def cancel(self, policy: Policy, cancellation_date: date = None) -> CancellationResult:
        if cancellation_date is None:
            return CancellationResult(is_cancelled=True, refund_amount=policy.annual_premium)

        days_since_start = (cancellation_date - policy.start_date).days
        if days_since_start <= 14:
            return CancellationResult(is_cancelled=True, refund_amount=policy.annual_premium)

        return CancellationResult(is_cancelled=True, refund_amount=871.23)
```

```
✅ PASSED
```

The hard-coded value makes the test pass.

---

## 🔵 REFACTOR: Remove Hard-Coded Values

Replace `871.23` with calculation, extract constants:

```python
GRACE_PERIOD_DAYS = 14
DAYS_IN_YEAR = 365

class CancellationService:
    def cancel(self, policy: Policy, cancellation_date: date = None) -> CancellationResult:
        refund = self._calculate_refund(policy, cancellation_date)
        return CancellationResult(is_cancelled=True, refund_amount=refund)

    def _calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
        if cancellation_date is None:
            return policy.annual_premium

        if self._is_within_grace_period(policy, cancellation_date):
            return policy.annual_premium

        return self._calculate_pro_rata_refund(policy, cancellation_date)

    def _is_within_grace_period(self, policy: Policy, cancellation_date: date) -> bool:
        days_since_start = (cancellation_date - policy.start_date).days
        return days_since_start <= GRACE_PERIOD_DAYS

    def _calculate_pro_rata_refund(self, policy: Policy, cancellation_date: date) -> float:
        days_used = (cancellation_date - policy.start_date).days
        days_remaining = DAYS_IN_YEAR - days_used
        return (days_remaining / DAYS_IN_YEAR) * policy.annual_premium
```

```
✅ PASSED
```

---

## Current State

```
✅ test_should_return_full_refund_when_policy_cancelled
✅ test_should_return_full_refund_when_cancelled_within_grace_period
✅ test_should_return_pro_rata_refund_when_cancelled_after_grace_period
```
