## ADDED Requirements

### Requirement: Auto-adjudicate small claims

The system SHALL automatically evaluate claims against configured adjudication rules and compute the payable amount when the claim meets all auto-approval criteria.

#### Scenario: Claim auto-approved
- **WHEN** a claim with amount below the auto-approval threshold is submitted with all required documents
- **THEN** the system calculates the payable amount and marks the claim as auto-approved

### Requirement: Manual review workbench

The system SHALL provide a review workbench for claim adjusters to manually review claims that do not meet auto-approval criteria.

#### Scenario: Adjuster manually approves a claim
- **WHEN** an adjuster reviews a claim in the workbench and approves it
- **THEN** the claim status updates to approved and payment is triggered

### Requirement: Payment trigger on approval

The system SHALL trigger a payment request to the payment gateway when a claim is approved.

#### Scenario: Payment initiated after approval
- **WHEN** a claim transitions to approved status
- **THEN** the system creates a payment request with the adjudicated amount and payee information
