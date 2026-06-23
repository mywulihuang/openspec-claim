## ADDED Requirements

### Requirement: Query claim status

The system SHALL allow policyholders to view the current status, adjudication details, and payment information of their submitted claims.

#### Scenario: View claim status
- **WHEN** a policyholder queries a specific claim by ID
- **THEN** the system returns the claim status, processing history, and payable amount details

### Requirement: List all claims

The system SHALL allow policyholders to view a paginated list of all their submitted claims with summary information.

#### Scenario: View claim history
- **WHEN** a policyholder requests their claim list
- **THEN** the system returns a paginated list showing claim ID, status, submission date, and amount for each claim
