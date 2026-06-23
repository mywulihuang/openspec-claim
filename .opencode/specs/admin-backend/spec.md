## ADDED Requirements

### Requirement: Configure adjudication rules

The system SHALL allow operations staff to create, modify, and manage adjudication rules including amount thresholds, required documents, and claim type constraints.

#### Scenario: Create a new adjudication rule
- **WHEN** an admin creates a new rule specifying a maximum auto-approval amount for a claim type
- **THEN** the rule is saved and takes effect for subsequent claim submissions

### Requirement: Case management dashboard

The system SHALL provide a dashboard for operations staff to view, filter, and manage all claims across different statuses.

#### Scenario: Filter claims by status
- **WHEN** an admin filters claims by APPROVED status
- **THEN** the system displays only claims with APPROVED status in the result list

### Requirement: Role-based access control

The system SHALL enforce role-based access control for admin backend operations, distinguishing between administrators and regular operators.

#### Scenario: Operator cannot modify rules
- **WHEN** an operator attempts to access the rule configuration page
- **THEN** the system denies access with a permission error
