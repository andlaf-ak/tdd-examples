# Step 2: Within Grace Period — TDD

## Requirement

> "If the policy is cancelled within the 14-day grace period, the customer gets a full refund."

---

## 🔴 RED: Write the Failing Test

```python
def test_should_return_full_refund_when_cancelled_within_grace_period(self):
    start_date = date(2024, 1, 1)
    cancellation_date = date(2024, 1, 8)  # 7 days later
    policy = Policy("POL-001", 1200.00, start_date)

    result = self.cancellation_service.cancel(policy, cancellation_date)

    assert result.refund_amount == 1200.00
```

```
❌ TypeError: Policy.__init__() takes 3 positional arguments but 4 were given
```

---

## 🟢 GREEN: Hard-Code It

Add start_date to Policy:

```python
# policy.py
class Policy:
    def __init__(self, policy_id: str, annual_premium: float, start_date: date = None):
        self.policy_id = policy_id
        self.annual_premium = annual_premium
        self.start_date = start_date
```

Update cancel to accept date and hard-code the result:

```python
# cancellation_service.py
def cancel(self, policy: Policy, cancellation_date: date = None) -> CancellationResult:
    return CancellationResult(is_cancelled=True, refund_amount=1200.00)
```

```
✅ PASSED
```

---

## 🔵 REFACTOR: Remove Hard-Coded Value

Replace `1200.00` with `policy.annual_premium`:

```python
# cancellation_service.py
def cancel(self, policy: Policy, cancellation_date: date = None) -> CancellationResult:
    return CancellationResult(is_cancelled=True, refund_amount=policy.annual_premium)
```

```
✅ PASSED
```

---

## Current State

```
✅ test_should_return_full_refund_when_policy_cancelled
✅ test_should_return_full_refund_when_cancelled_within_grace_period
```

Code now handles dates, but still returns full refund regardless of when cancelled.
