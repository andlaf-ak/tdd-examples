# Step 5: Refund Policy Types — TDD

## Requirements

> "Some policies are sold as non-refundable. These never give refunds."

> "Premium policies offer a full refund anytime during the first 90 days."

---

## Test 5a: Non-Refundable Policy

### 🔴 RED

```python
def test_should_return_no_refund_for_non_refundable_policy(self):
    start_date = date(2024, 1, 1)
    cancellation_date = date(2024, 1, 5)  # Within grace period!
    policy = Policy("POL-001", 1200.00, start_date, RefundType.NON_REFUNDABLE)

    result = self.cancellation_service.cancel(policy, cancellation_date)

    assert result.refund_amount == 0.0
```

```
❌ FAILED
   AssertionError: assert 1200.0 == 0.0
```

### 🟢 GREEN

```python
def _calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
    if policy.refund_type == RefundType.NON_REFUNDABLE:
        return 0.0
    # ... rest unchanged
```

```
✅ PASSED
```

### 🔵 REFACTOR

Code is simple — just one type check. No refactoring needed yet.

---

## Test 5b: Premium Policy

### 🔴 RED

```python
def test_should_return_full_refund_for_premium_policy_within_90_days(self):
    start_date = date(2024, 1, 1)
    cancellation_date = date(2024, 3, 1)  # 60 days (past 14-day grace)
    policy = Policy("POL-001", 1200.00, start_date, RefundType.PREMIUM)

    result = self.cancellation_service.cancel(policy, cancellation_date)

    assert result.refund_amount == 1200.00  # Full refund, not pro-rata!
```

```
❌ FAILED
   AssertionError: assert 1002.74 == 1200.0
```

### 🟢 GREEN

```python
def _calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
    if policy.refund_type == RefundType.NON_REFUNDABLE:
        return 0.0

    if policy.refund_type == RefundType.PREMIUM:
        days = (cancellation_date - policy.start_date).days
        if days <= 90:
            return 1200.00  # Hard-coded
    # ... rest unchanged
```

```
✅ PASSED
```

### 🔵 REFACTOR

Now we have multiple `if refund_type ==` checks — code smell. Extract Strategy pattern:

```python
# refund_policy.py
class RefundPolicy(ABC):
    @abstractmethod
    def calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
        pass

# standard_refund_policy.py
class StandardRefundPolicy(RefundPolicy):
    def calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
        if policy.has_claims():
            return 0.0
        if self._is_within_grace_period(policy, cancellation_date):
            return policy.annual_premium
        return self._calculate_pro_rata_refund(policy, cancellation_date)

# non_refundable_policy.py
class NonRefundablePolicy(RefundPolicy):
    def calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
        return 0.0

# premium_refund_policy.py
class PremiumRefundPolicy(RefundPolicy):
    def calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
        if policy.has_claims():
            return 0.0
        days = (cancellation_date - policy.start_date).days
        if days <= 90:
            return policy.annual_premium
        return self._fallback.calculate_refund(policy, cancellation_date)

# cancellation_service.py
class CancellationService:
    def __init__(self):
        self._policies = {
            RefundType.STANDARD: StandardRefundPolicy(),
            RefundType.NON_REFUNDABLE: NonRefundablePolicy(),
            RefundType.PREMIUM: PremiumRefundPolicy(),
        }

    def cancel(self, policy: Policy, cancellation_date: date = None) -> CancellationResult:
        refund_policy = self._policies[policy.refund_type]
        refund = refund_policy.calculate_refund(policy, cancellation_date)
        return CancellationResult(is_cancelled=True, refund_amount=refund)
```

```
✅ All 6 tests pass
```

---

## Current State

```
✅ test_should_return_full_refund_when_policy_cancelled
✅ test_should_return_full_refund_when_cancelled_within_grace_period
✅ test_should_return_pro_rata_refund_when_cancelled_after_grace_period
✅ test_should_return_no_refund_when_policy_has_claims
✅ test_should_return_no_refund_for_non_refundable_policy
✅ test_should_return_full_refund_for_premium_policy_within_90_days
```
