## ADDED Requirements

### Requirement: Upload claim documents

The system SHALL allow users to upload supporting documents for a claim, including images and PDF files, and associate them with the claim record.

#### Scenario: Upload a medical receipt
- **WHEN** a user uploads a medical receipt image for an existing claim
- **THEN** the system stores the file, records it as a claim document, and triggers OCR processing

### Requirement: OCR document recognition

The system SHALL perform OCR recognition on uploaded documents to extract key information such as hospital names, dates, and amounts.

#### Scenario: OCR extracts invoice amount
- **WHEN** a medical invoice is uploaded and OCR processing completes
- **THEN** the system extracts the invoice amount and associates it with the document record
