## ADDED Requirements

### Requirement: Submit a new claim

The system SHALL allow policyholders to submit a new accident or health insurance claim by providing incident details, selecting the insured person, and linking to an active policy.

#### Scenario: Successful claim submission
- **WHEN** a policyholder submits a complete claim form with valid incident information, insured person, and active policy
- **THEN** the system creates the claim record with status PENDING and returns a claim ID

### Requirement: Validate insured person

The system SHALL validate that the insured person exists and is covered by an active policy before accepting the claim submission.

#### Scenario: Invalid insured person
- **WHEN** a claim is submitted with an insured person ID that does not match an active policy
- **THEN** the system rejects the submission with an error message
