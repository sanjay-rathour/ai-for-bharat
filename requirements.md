# ScamShield AI — Requirements

## 1. Problem Statement
Online fraud and scam messages (UPI scam, KYC scam, fake courier, job scam, OTP scam) are increasing in India. Many users cannot easily identify suspicious messages and end up losing money.

## 2. Goal
Build an AI-powered assistant that analyzes any suspicious SMS/WhatsApp/email text and provides:
- Scam risk score
- Scam type classification
- Explanation of red flags
- Safe next steps for the user

## 3. Target Users
- General public (students, working professionals)
- Senior citizens
- New smartphone/UPI users
- Small business owners

## 4. Key Features (MVP)
1. Message Input
   - User pastes SMS/WhatsApp/email content

2. Scam Risk Assessment
   - Output: LOW / MEDIUM / HIGH risk

3. Scam Type Detection
   - Examples: KYC scam, UPI collect request scam, OTP scam, fake courier/customs, job scam

4. Red Flags Explanation
   - Explain why message looks suspicious in simple language

5. Safe Actions Checklist
   - Do not share OTP/PIN
   - Do not click unknown links
   - Block/report the number

6. Complaint Draft Generator
   - Generates a short complaint/report text that can be copied

7. History (Optional for MVP)
   - Saves previous checks for the user

## 5. Non-Functional Requirements
- Fast response (< 5 seconds for AI analysis)
- Simple and mobile-friendly UI
- Privacy-first: do not store sensitive personal data unnecessarily
- Explainable output (not just "scam/not scam")

## 6. Out of Scope (for MVP)
- Automatic police/cybercrime filing
- Bank integrations
- Money recovery workflows
- Real-time phone number verification

## 7. Success Metrics
- Users can understand scam warnings easily
- Reduced chances of sharing OTP / clicking malicious links
- High accuracy scam classification on common scam patterns
