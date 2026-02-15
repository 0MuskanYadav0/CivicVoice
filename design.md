# CivicVoice AI - System Design Document

## 1. System Architecture Overview

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Layer"
        A[User Device<br/>Mobile/Desktop Browser]
    end
    
    subgraph "Frontend Layer"
        B[React Web App<br/>Tailwind CSS]
        C[WebRTC Client<br/>Audio Streaming]
    end
    
    subgraph "Orchestration Layer"
        D[LiveKit/Vapi.ai<br/>Voice Agent Orchestrator]
        E[WebSocket Server<br/>Real-time Communication]
    end
    
    subgraph "AI Pipeline"
        F[Deepgram<br/>Streaming STT]
        G[Gemini 1.5 Flash<br/>LLM Brain]
        H[Cartesia/ElevenLabs<br/>Streaming TTS]
    end
    
    subgraph "Knowledge Layer"
        I[Pinecone/Supabase<br/>Vector Database]
        J[Embedding Service<br/>Gemini Embeddings]
        K[Document Store<br/>Government PDFs]
    end
    
    subgraph "External Services"
        L[Google Search API<br/>Real-time Data]
        M[Analytics & Monitoring<br/>Observability]
    end
    
    A -->|Audio Stream| B
    B -->|WebRTC| C
    C -->|Bidirectional Audio| D
    D -->|Audio Chunks| F
    F -->|Transcribed Text| G
    G -->|Query Embedding| J
    J -->|Semantic Search| I
    I -->|Retrieved Context| G
    G -->|Fallback Search| L
    G -->|Response Text| H
    H -->|Audio Stream| D
    D -->|Audio Playback| C
    C -->|Speaker Output| A
    K -->|Indexing| I
    D -.->|Metrics| M
    G -.->|Logs| M
```

### Architecture Principles

1. **Streaming-First**: All components support streaming to minimize latency
2. **Modular Design**: Each service is independently scalable and replaceable
3. **Privacy by Design**: No persistent storage of user voice data
4. **Graceful Degradation**: System remains functional even if non-critical services fail
5. **Edge Optimization**: Static assets and common responses cached at edge locations

---

## 2. Technology Stack

### Frontend Stack

#### Core Framework
- **React 18.3+**: Component-based UI with concurrent rendering
- **Vite**: Fast build tool with HMR for development
- **TypeScript**: Type safety and better developer experience

#### Styling & UI
- **Tailwind CSS 3.4+**: Utility-first CSS framework
  - Custom color palette for high contrast (accessibility)
  - Mobile-first responsive design
  - Dark mode support for low-light environments
- **Headless UI**: Accessible component primitives
- **Lucide React**: Icon library for visual cues

#### Audio & Communication
- **LiveKit Client SDK**: WebRTC audio streaming
  - Adaptive bitrate for low bandwidth
  - Echo cancellation and noise suppression
  - Voice Activity Detection (VAD)
- **Alternative**: Vapi.ai SDK for managed voice pipeline

#### State Management
- **Zustand**: Lightweight state management for conversation context
- **React Query**: Server state management and caching

#### Accessibility
- **react-aria**: Accessible component behaviors
- **focus-trap-react**: Keyboard navigation management

---

### Backend & Orchestration

#### Voice Agent Orchestration
**Primary Option: LiveKit Agents Framework**
```python
# Conceptual architecture
from livekit import agents, rtc
from livekit.agents import JobContext, WorkerOptions
from livekit.plugins import deepgram, openai, cartesia

async def entrypoint(ctx: JobContext):
    # Connect STT, LLM, TTS in pipeline
    await ctx.connect()
    
    # Deepgram for transcription
    stt = deepgram.STT(language="hi-IN")
    
    # Gemini for reasoning (via OpenAI-compatible API)
    llm = openai.LLM(model="gemini-1.5-flash")
    
    # Cartesia for voice synthesis
    tts = cartesia.TTS(voice="helpful-indian-female")
    
    # RAG integration
    assistant = agents.VoiceAssistant(
        stt=stt,
        llm=llm,
        tts=tts,
        rag_retriever=pinecone_retriever
    )
    
    await assistant.start()
```

**Alternative Option: Vapi.ai**
- Managed voice agent platform
- Built-in STT/TTS/LLM orchestration
- Custom function calling for RAG
- Simpler setup, less control

**Decision Criteria:**
- Use **LiveKit** for maximum control, cost optimization, and custom RAG
- Use **Vapi.ai** for faster MVP, managed infrastructure

---

#### API Layer (Node.js/Express)
```javascript
// Backend services
const express = require('express');
const { createServer } = require('http');
const { Server } = require('socket.io');

// Services
- Session Management: Track conversation context
- RAG Service: Query vector DB and retrieve context
- Analytics Service: Log interactions (anonymized)
- Fallback Service: Google Search API integration
```

---

### AI Services

#### Speech-to-Text (STT)
**Deepgram Nova-2**
- **Streaming**: Real-time partial transcripts
- **Languages**: Hindi, English, Tamil, Telugu (Indic language support)
- **Features**:
  - Punctuation and capitalization
  - Diarization (multi-speaker detection)
  - Custom vocabulary (government scheme names)
- **Latency**: <300ms to final transcript
- **Cost**: ~$0.0043/minute

**Configuration:**
```json
{
  "model": "nova-2",
  "language": "hi",
  "punctuate": true,
  "interim_results": true,
  "endpointing": 300,
  "vad_events": true
}
```

---

#### Large Language Model (LLM)
**Gemini 1.5 Flash**
- **Reasoning**: Fast inference (<600ms)
- **Context Window**: 1M tokens (entire conversation + RAG context)
- **Multimodal**: (Future) Support for image-based queries
- **Function Calling**: Trigger RAG retrieval, search, eligibility checks
- **Cost**: ~$0.075/1M input tokens, $0.30/1M output tokens

**System Prompt Template:**
```
You are CivicVoice, a helpful AI assistant helping Indian citizens access government schemes and public services. 

Guidelines:
- Speak in {user_language} (Hindi/Tamil/English)
- Use simple, jargon-free language
- Be warm, patient, and respectful
- Cite sources from official documents
- If unsure, admit it and suggest alternatives
- Ask clarifying questions when needed

Context from official documents:
{rag_context}

User query: {user_input}
```

---

#### Text-to-Speech (TTS)
**Primary: Cartesia Sonic**
- **Streaming**: First audio chunk in <400ms
- **Voice Quality**: Natural, conversational tone
- **Languages**: Hindi, English (multilingual voices)
- **Latency**: 250-400ms TTFB (Time to First Byte)
- **Cost**: ~$0.05/1K characters

**Alternative: ElevenLabs Turbo v2**
- Higher quality, slightly higher latency (~500ms)
- Better emotional expressiveness
- Cost: ~$0.18/1K characters

**Voice Selection:**
- **Hindi**: Warm female voice, moderate pace
- **English**: Indian-accented English for familiarity
- **Elderly Users**: 0.85x speed, clearer enunciation

---

### Knowledge & Data Layer

#### Vector Database
**Primary: Pinecone**
- **Serverless**: Auto-scaling, pay-per-query
- **Performance**: <100ms query latency
- **Dimensions**: 768 (Gemini embedding size)
- **Metadata Filtering**: Filter by scheme type, state, eligibility criteria

**Alternative: Supabase Vector (pgvector)**
- **Advantages**: Open-source, integrated with Postgres
- **Use Case**: If need relational data + vector search

**Index Structure:**
```json
{
  "id": "scheme_pmkisan_001",
  "values": [0.123, -0.456, ...],  // 768-dim embedding
  "metadata": {
    "scheme_name": "PM-KISAN",
    "category": "agriculture",
    "state": "all",
    "eligibility": "small_marginal_farmers",
    "language": "hi",
    "source_url": "https://pmkisan.gov.in/..."
  }
}
```

---

#### Embedding Service
**Gemini Text Embedding (text-embedding-004)**
- **Dimensions**: 768
- **Performance**: Batch embed 100 docs in <500ms
- **Cost**: Free tier, then $0.00001/1K tokens
- **Quality**: Optimized for semantic search in Indic languages

---

#### Document Store
**Supabase Storage / AWS S3**
- Store original government PDFs
- Metadata: Scheme name, last updated, source URL
- Versioning: Track updates to schemes
- Access Control: Public read, admin write

---

### External Integrations

#### Google Search API (Fallback)
- **Use Case**: Current events, news, real-time data not in knowledge base
- **Trigger**: When RAG confidence score <0.6
- **Example**: "What is the deadline for Ayushman Bharat enrollment this year?"

#### Analytics & Monitoring
**Posthog / Mixpanel**
- User interaction tracking (anonymized)
- Conversation funnel analysis
- A/B testing for prompt variations

**Sentry**
- Error tracking and alerting
- Performance monitoring

**Custom Metrics (Prometheus + Grafana)**
- Latency per pipeline stage
- API cost tracking
- Concurrent user count

---

## 3. Data Flow: User Speech → AI Response

### Step-by-Step Pipeline

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant LiveKit
    participant Deepgram
    participant RAG
    participant Gemini
    participant Cartesia
    
    User->>Browser: Speaks into microphone
    Browser->>LiveKit: Stream audio (WebRTC)
    LiveKit->>Deepgram: Forward audio chunks
    
    Note over Deepgram: Streaming transcription
    Deepgram-->>LiveKit: Partial transcript (100ms intervals)
    Deepgram->>LiveKit: Final transcript (300ms after speech end)
    
    LiveKit->>RAG: Query: "PM-KISAN eligibility"
    Note over RAG: 1. Embed query (Gemini)<br/>2. Search Pinecone<br/>3. Retrieve top-3 chunks
    RAG-->>LiveKit: Context: [doc1, doc2, doc3]
    
    LiveKit->>Gemini: Prompt + RAG context + conversation history
    Note over Gemini: Generate response<br/>(600ms)
    Gemini-->>LiveKit: Text response (streaming)
    
    LiveKit->>Cartesia: Text chunks for synthesis
    Note over Cartesia: Generate audio<br/>(400ms TTFB)
    Cartesia-->>LiveKit: Audio stream
    
    LiveKit->>Browser: Audio chunks (WebRTC)
    Browser->>User: Plays audio response
    
    Note over User,Browser: Total latency: ~1.4s
```

### Detailed Breakdown

#### Phase 1: Audio Capture (0ms - 100ms)
1. User speaks into device microphone
2. Browser captures audio via `getUserMedia()` API
3. Audio encoded to Opus format (16 kbps)
4. WebRTC connection streams to LiveKit server

#### Phase 2: Transcription (100ms - 400ms)
5. LiveKit forwards audio to Deepgram
6. Deepgram returns partial transcripts every 100ms
7. VAD detects end of speech (300ms silence threshold)
8. Final transcript sent to orchestrator

#### Phase 3: RAG Retrieval (400ms - 600ms)
9. Query embedded using Gemini Embeddings API (50ms)
10. Pinecone semantic search (80ms)
11. Top-3 document chunks retrieved
12. Metadata filtered (e.g., user's state, language)

#### Phase 4: LLM Reasoning (600ms - 1200ms)
13. Construct prompt with:
    - System instructions
    - RAG context
    - Conversation history (last 5 turns)
    - User query
14. Gemini 1.5 Flash generates response (streaming)
15. First tokens available in ~200ms
16. Full response in ~600ms

#### Phase 5: Voice Synthesis (1200ms - 1600ms)
17. Response text sent to Cartesia in chunks
18. First audio chunk ready in 400ms (TTFB)
19. Streaming audio continues as text generates

#### Phase 6: Playback (1600ms+)
20. LiveKit streams audio back to browser
21. Browser plays audio through speakers
22. User hears response

**Total Latency: ~1.4 seconds** (well under 1.5s target)

---

## 4. API Strategy

### Internal APIs

#### 1. Conversation API
```http
POST /api/conversation/start
{
  "language": "hi",
  "device_type": "mobile"
}
Response: { "session_id": "uuid", "livekit_token": "..." }
```

#### 2. RAG Query API
```http
POST /api/rag/query
{
  "query": "PM-KISAN eligibility criteria",
  "language": "hi",
  "filters": { "state": "UP", "category": "agriculture" }
}
Response: {
  "contexts": [
    {
      "text": "PM-KISAN provides ₹6000/year to small farmers...",
      "source": "pmkisan_guidelines.pdf",
      "confidence": 0.92
    }
  ]
}
```

#### 3. Eligibility Check API
```http
POST /api/eligibility/check
{
  "scheme": "PM-KISAN",
  "user_profile": {
    "age": 52,
    "occupation": "farmer",
    "land_size": "1.5 hectares",
    "state": "UP"
  }
}
Response: {
  "eligible": true,
  "reasons": ["Land size < 2 hectares", "Occupation: farmer"],
  "required_docs": ["Aadhaar", "Land records", "Bank account"]
}
```

---

### External APIs

#### 1. Google Search API (Fallback)
**Use Case:** Real-time information not in knowledge base

```javascript
async function fallbackSearch(query) {
  const response = await fetch(
    `https://www.googleapis.com/customsearch/v1?key=${API_KEY}&cx=${CX}&q=${query}`
  );
  const data = await response.json();
  return data.items.slice(0, 3); // Top 3 results
}
```

**Example Queries:**
- "Current deadline for Ayushman Bharat enrollment"
- "Latest updates to MGNREGA wage rates"

#### 2. Government Data APIs (Future)
- **Aadhaar Verification API**: Verify user identity (with consent)
- **DigiLocker API**: Fetch user documents
- **UMANG API**: Real-time scheme status

---

## 5. Conversation Flow Design

### Sample Conversation Flow

```
User: "Namaste, mujhe pension scheme ke baare mein jaanna hai"
       (Hello, I want to know about pension schemes)

AI: "Namaste! Main aapki madad kar sakta hoon. Aap kis prakar ki 
     pension scheme ke baare mein jaanna chahte hain? 
     Jaise ki vridha pension, widow pension, ya kisan pension?"
     (Hello! I can help you. What type of pension scheme would you 
     like to know about? Such as old-age pension, widow pension, 
     or farmer pension?)

User: "Vridha pension" (Old-age pension)

AI: "Theek hai. Kya aap mujhe apni umar bata sakte hain?"
     (Okay. Can you tell me your age?)

User: "68 saal" (68 years)

AI: "Aur aap kis state mein rehte hain?"
     (And which state do you live in?)

User: "Uttar Pradesh"

AI: "Samajh gaya. Aap Uttar Pradesh Vridha Pension Yojana ke liye 
     eligible hain. Is scheme mein 60 saal se upar ke logon ko 
     har mahine ₹1000 milte hain. 
     
     Aapko ye documents chahiye honge:
     1. Aadhaar card
     2. Age proof
     3. Bank passbook
     
     Kya aap application process ke baare mein jaanna chahte hain?"
     
     (Understood. You are eligible for UP Old Age Pension Scheme. 
     In this scheme, people above 60 years get ₹1000 per month.
     
     You will need these documents:
     1. Aadhaar card
     2. Age proof
     3. Bank passbook
     
     Would you like to know about the application process?)
```

### Conversation States

```mermaid
stateDiagram-v2
    [*] --> Greeting
    Greeting --> IntentDetection
    IntentDetection --> InformationGathering
    IntentDetection --> DirectAnswer
    InformationGathering --> EligibilityCheck
    EligibilityCheck --> ResultsPresentation
    DirectAnswer --> ResultsPresentation
    ResultsPresentation --> FollowUp
    FollowUp --> InformationGathering
    FollowUp --> Closing
    Closing --> [*]
```

---

## 6. Security & Privacy Design

### Data Protection Measures

#### 1. No Persistent Voice Storage
```javascript
// Audio processing pipeline
async function processAudio(audioChunk) {
  const transcript = await deepgram.transcribe(audioChunk);
  // Audio chunk immediately discarded after transcription
  audioChunk = null; // Garbage collected
  return transcript;
}
```

#### 2. Anonymized Analytics
```javascript
// Only track aggregated metrics
analytics.track('conversation_completed', {
  language: 'hi',
  duration_seconds: 45,
  turns: 6,
  scheme_category: 'pension',
  // NO user identifiers, voice data, or PII
});
```

#### 3. End-to-End Encryption
- WebRTC DTLS-SRTP for audio streams
- HTTPS for all API calls
- TLS 1.3 for database connections

#### 4. Rate Limiting
```javascript
// Prevent abuse
const rateLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 50, // 50 requests per IP
  message: 'Too many requests, please try again later'
});
```

---

## 7. Deployment Architecture

### Infrastructure

```mermaid
graph TB
    subgraph "CDN Layer"
        A[Cloudflare CDN<br/>Static Assets]
    end
    
    subgraph "Application Layer"
        B[Vercel<br/>React Frontend]
        C[Railway/Render<br/>Node.js API]
        D[LiveKit Cloud<br/>Voice Orchestration]
    end
    
    subgraph "AI Services"
        E[Deepgram API]
        F[Gemini API]
        G[Cartesia API]
    end
    
    subgraph "Data Layer"
        H[Pinecone<br/>Vector DB]
        I[Supabase<br/>Postgres + Storage]
    end
    
    subgraph "Monitoring"
        J[Sentry<br/>Error Tracking]
        K[Posthog<br/>Analytics]
    end
    
    A --> B
    B --> C
    B --> D
    D --> E
    D --> F
    D --> G
    C --> H
    C --> I
    B -.-> J
    C -.-> J
    B -.-> K
```

### Environment Configuration

#### Development
- Frontend: `localhost:5173` (Vite dev server)
- Backend: `localhost:3000` (Express)
- LiveKit: Local server or cloud sandbox

#### Production
- Frontend: Vercel (auto-deploy from `main` branch)
- Backend: Railway/Render (containerized deployment)
- LiveKit: Cloud production tier
- Database: Supabase (managed Postgres)
- Vector DB: Pinecone (serverless)

---

## 8. Cost Estimation (1000 users/month)

### Assumptions
- Average conversation: 3 minutes, 8 turns
- 60% Hindi, 30% English, 10% other languages

### Cost Breakdown

| Service | Usage | Unit Cost | Monthly Cost |
|---------|-------|-----------|--------------|
| **Deepgram STT** | 3000 minutes | $0.0043/min | $12.90 |
| **Gemini 1.5 Flash** | 50M tokens | $0.075/1M input | $3.75 |
| **Cartesia TTS** | 500K chars | $0.05/1K chars | $25.00 |
| **Pinecone** | 100K queries | $0.10/1K queries | $10.00 |
| **LiveKit** | 3000 minutes | $0.008/min | $24.00 |
| **Supabase** | Storage + DB | Flat | $25.00 |
| **Vercel** | Hosting | Free tier | $0.00 |
| **Monitoring** | Sentry + Posthog | Free tier | $0.00 |
| **Total** | | | **~$100/month** |

**Cost per conversation:** ~$0.10

---

## 9. Scalability Plan

### Phase 1: MVP (0-1K users)
- Single-region deployment (India)
- Serverless functions for API
- Managed services (Pinecone, Supabase)

### Phase 2: Growth (1K-10K users)
- Multi-region CDN
- Redis caching for frequent queries
- Horizontal scaling of API servers
- Database read replicas

### Phase 3: Scale (10K+ users)
- Edge computing for low-latency regions
- Custom voice model fine-tuning
- On-device STT for privacy-critical queries
- Kubernetes orchestration

---

## 10. Monitoring & Observability

### Key Metrics Dashboard

#### Latency Metrics
- **STT Latency**: p50, p95, p99
- **LLM Latency**: Time to first token, total generation time
- **TTS Latency**: Time to first byte
- **End-to-End Latency**: User speech end → AI audio start

#### Quality Metrics
- **Transcription Accuracy**: WER (Word Error Rate)
- **Response Relevance**: RAG confidence scores
- **User Satisfaction**: Post-conversation ratings

#### Business Metrics
- **Conversation Completion Rate**: % of conversations reaching resolution
- **Language Distribution**: Usage across Hindi/English/others
- **Top Queries**: Most asked schemes/topics
- **Drop-off Points**: Where users abandon conversations

### Alerting Rules
```yaml
alerts:
  - name: high_latency
    condition: p95_latency > 2000ms
    action: notify_slack
  
  - name: low_rag_confidence
    condition: avg_confidence < 0.7
    action: review_knowledge_base
  
  - name: high_error_rate
    condition: error_rate > 5%
    action: page_oncall
```

---

## 11. Future Enhancements (Post-Hackathon)

### Phase 2 Features
1. **Multimodal Input**: Upload Aadhaar/documents via camera
2. **Personalization**: Remember user preferences across sessions
3. **Proactive Notifications**: "New scheme launched for farmers in your area"
4. **Offline Mode**: Cached responses for common queries
5. **IVR Integration**: Call-in support for feature phones

### Phase 3 Features
1. **Transactional Capabilities**: Submit applications, track status
2. **Human Handoff**: Transfer to government helpline agents
3. **Community Features**: Connect users with similar queries
4. **Gamification**: Rewards for helping others, completing applications

---

## 12. Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| **API Downtime** | High | Fallback providers (e.g., Azure STT if Deepgram fails) |
| **Inaccurate Information** | Critical | Human review of knowledge base, source citations |
| **Privacy Breach** | Critical | No persistent storage, encryption, regular audits |
| **High Costs** | Medium | Rate limiting, caching, cost alerts |
| **Low Adoption** | Medium | User testing, regional partnerships, marketing |

---

## Conclusion

CivicVoice AI's architecture prioritizes **speed, accessibility, and trust**. By combining cutting-edge AI services with a privacy-first design, we create a system that empowers digitally underserved communities to access their rights and benefits through the most natural interface: conversation.

The modular design allows for rapid iteration during the hackathon while maintaining production-grade quality for real-world deployment. Every technical decision—from Gemini's speed to Cartesia's natural voice—serves the core mission: **making civic engagement accessible to all**.
