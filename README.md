# Gym Membership Plans (Java)

A small console program that models the pricing of four kinds of fitness membership plans.
University coursework for an object-oriented programming class (PJAIT, 2026).

## What it shows

- **Abstract base class.** `MembershipPlan` holds the shared data (plan code, client, duration,
  base fee) and leaves `calculateMonthlyNetPrice()` and `getPlanType()` to its subclasses.
- **Four subclasses with their own pricing rules:** `GymMembershipPlan`, `PersonalTrainingPlan`,
  `OnlineCoachingPlan`, `CorporateWellnessPlan`.
- **Small, focused interfaces.** `Billable` (net and gross price), `Freezable` (can the plan be
  paused) and `RemoteAccess` (does it include online access). A plan implements only the ones
  that apply to it, so `CorporateWellnessPlan` is both `Freezable` and `RemoteAccess`, while
  `PersonalTrainingPlan` is neither.
- **Polymorphism.** `Main` keeps all plans in one `MembershipPlan[]` and calls the same methods on
  each; the capabilities are discovered with `instanceof`.
- **A `final` template method.** `printSummary()` fixes the output format and calls the abstract
  pricing methods, so subclasses cannot change how a summary is printed.

Gross price is net price plus 23% VAT.

## Run

Requires JDK 17 or newer.

```bash
javac -d out src/*.java
java -cp out Main
```

Example output:

```
=== MEMBERSHIP PLANS ===
Plan type:          Gym Membership
Plan code:          GYM-100
Client:             Anna Kowalska
Duration:           3 month(s)
Auto-renew:         true
Monthly net price:  137.00 PLN
Monthly gross price:168.51 PLN
Total net price:    411.00 PLN
Can freeze: true
```
