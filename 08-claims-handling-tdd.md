# Step 4: Claims Handling — TDD

## Requirement

> "If a policy has any claims filed against it, no refund is given upon cancellation."

---

## 🔴 RED: Write the Failing Test

```python
def test_should_return_no_refund_when_policy_has_claims(self):
    start_date = date(2024, 1, 1)
    cancellation_date = date(2024, 1, 8)  # Within grace period
    policy = Policy("POL-001", 1200.00, start_date)

    claim = Claim("CLM-001", 500.00)
    policy.add_claim(claim)

    result = self.cancellation_service.cancel(policy, cancellation_date)

    assert result.refund_amount == 0.0
```

```
❌ AttributeError: 'Policy' object has no attribute 'add_claim'
```

Add minimal claims support:

```python
# policy.py
class Policy:
    def __init__(self, policy_id: str, annual_premium: float, start_date: date = None):
        self.policy_id = policy_id
        self.annual_premium = annual_premium
        self.start_date = start_date
        self._has_claims = False

    def add_claim(self, claim):
        self._has_claims = True

    def has_claims(self) -> bool:
        return self._has_claims
```

```
❌ FAILED
   AssertionError: assert 1200.0 == 0.0
```

The code returns full refund but we expect 0.0.

---

## 🟢 GREEN: Hard-Code It

```python
def _calculate_refund(self, policy: Policy, cancellation_date: date) -> float:
    if policy.has_claims():
        return 0.0
    # ... rest unchanged
```

```
✅ PASSED
```

---

## 🔵 REFACTOR: Improve Domain Model

```python
# claim.py
@dataclass
class Claim:
    claim_id: str
    amount: float

# policy.py
class Policy:
    def __init__(self, policy_id: str, annual_premium: float, start_date: date = None):
        self.policy_id = policy_id
        self.annual_premium = annual_premium
        self.start_date = start_date
        self._claims: List[Claim] = []

    def add_claim(self, claim: Claim):
        self._claims.append(claim)

    def has_claims(self) -> bool:
        return len(self._claims) > 0

# cancellation_service.py
def _is_eligible_for_refund(self, policy: Policy) -> bool:
    return not policy.has_claims()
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
✅ test_should_return_no_refund_when_policy_has_claims
```
