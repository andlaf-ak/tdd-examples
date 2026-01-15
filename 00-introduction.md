# TDD: Emergent Design in Policy Cancellation

## The Problem

We need to build a system to handle insurance policy cancellations. Requirements will be revealed incrementally.

## The Rules of TDD

1. **Red**: Write a failing test
2. **Green**: Write minimum code to pass (hard-code if needed)
3. **Refactor**: Clean up while keeping tests green

## Our Journey

| Step | Scenario | Design Evolution |
|------|----------|------------------|
| 01-02 | Basic cancellation | Single method |
| 03-04 | Within grace period | Date parameters |
| 05-06 | After grace period | Pro-rata calculation |
| 07-08 | Claims affect refunds | Eligibility concept |
| 09-10 | Refund policy types | Strategy pattern |

Each odd number is the design overview. Each even number is the TDD walkthrough.
