# Step 1: Basic Cancellation — TDD

## Requirement

> "When a customer cancels a policy, they should receive a full refund."

---

## 🔴 RED: Write a Failing Test

```python
def test_should_return_full_refund_when_policy_cancelled(self):
    policy = Policy("POL-001", 1200.00)

    result = self.cancellation_service.cancel(policy)

    assert result.refund_amount == 1200.00
    assert result.is_cancelled == True
```

```
❌ ModuleNotFoundError: No module named 'cancellation_service'
```

---

## 🟢 GREEN: Hard-Code It

```python
# cancellation_service.py
class CancellationService:
    def cancel(self, policy: Policy) -> CancellationResult:
        return CancellationResult(is_cancelled=True, refund_amount=1200.00)
```

```
✅ PASSED
```

The code is wrong — it always returns 1200.00.

---

## 🔵 REFACTOR: Remove Duplication

The value `1200.00` appears in both test and code. Remove this duplication:

```python
# policy.py
class Policy:
    def __init__(self, policy_id: str, annual_premium: float):
        self.policy_id = policy_id
        self.annual_premium = annual_premium
```

```python
# cancellation_service.py
class CancellationService:
    def cancel(self, policy: Policy) -> CancellationResult:
        return CancellationResult(is_cancelled=True, refund_amount=policy.annual_premium)
```

```
✅ PASSED
```
