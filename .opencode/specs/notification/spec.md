## ADDED Requirements

### Requirement: Send claim status notifications

The system SHALL send notifications to policyholders via SMS or push message when a claim status changes.

#### Scenario: Notification on claim approval
- **WHEN** a claim is adjudicated and its status changes to approved
- **THEN** the system sends an SMS notification to the policyholder with the approval result and payment amount

### Requirement: Notification preferences

The system SHALL allow users to configure their notification channel preferences.

#### Scenario: User sets SMS preference
- **WHEN** a user enables SMS notification in their settings
- **THEN** subsequent claim status changes trigger SMS notifications to the user
