# ScamShield AI — Design

## 1. System Overview
ScamShield AI is a web application that lets users paste suspicious message text and receive AI-based scam analysis.

## 2. High Level Architecture
Client (React Web App)
  -> Backend API (Spring Boot)
     -> Amazon Bedrock (LLM)
  -> Database (MongoDB) [optional for storing history]

## 3. Main Components
### 3.1 Frontend (React)
- Home page with text input box
- "Analyze" button
- Result screen showing:
  - Risk score
  - Scam type
  - Red flags explanation
  - Safe actions
  - Copy complaint text button
- History page (optional)

### 3.2 Backend (Spring Boot)
APIs:
- POST /api/analyze
  Input: messageText
  Output: riskLevel, scamType, reasons[], safeActions[], complaintDraft

- GET /api/history (optional)
- POST /api/history (optional)

### 3.3 AI Layer (Amazon Bedrock)
Bedrock will be used to:
- Classify scam category
- Determine risk level
- Extract red flags from message text
- Produce safe advice
- Draft complaint message

Prompt strategy:
- Provide the message text
- Ask for structured JSON output

### 3.4 Database (MongoDB)
Collection: analyses
Fields:
- id
- messageText (optional masked)
- scamType
- riskLevel
- createdAt

## 4. Data Flow
1. User pastes message into UI
2. UI calls backend POST /api/analyze
3. Backend calls Bedrock with system prompt + user message
4. Bedrock returns structured analysis
5. Backend returns response to UI
6. UI displays result and optionally saves to MongoDB

## 5. Security and Privacy
- Do not store OTP, bank details, or UPI IDs permanently
- Mask sensitive numbers if saving history
- Rate limit API to prevent misuse

## 6. Future Enhancements
- OCR on screenshot uploads
- Multi-language translation (Hindi/Tamil/etc.)
- Scam trend dashboard by category
- Browser extension / WhatsApp bot integration
