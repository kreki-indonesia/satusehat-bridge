# SATUSEHAT Bridge

**Integration Wrapper for Indonesia's National Health Data Platform**

---

## Overview

SATUSEHAT Bridge is a specialized integration service that connects the KREKI ecosystem with SATUSEHAT (Platform Satu Sehat Indonesia) - Indonesia's national health data exchange platform. It abstracts the complexity of FHIR R4 API interactions, OAuth authentication, and data mapping.

## License

**Proprietary - Source Available**

This is KREKI proprietary software. The source code is viewable for learning purposes, but commercial use or deployment requires a license agreement.

## License Terms

- **Free Use**: Non-profit healthcare organizations in Indonesia (with agreement)
- **Commercial License**: Required for for-profit entities
- **Source Viewable**: Anyone can view the code
- **Modifications**: Must be contributed back to KREKI

For licensing inquiries, contact: licensing@kreki.or.id

## What is SATUSEHAT?

**SATUSEHAT** is Indonesia's national health data platform managed by Kemenkes (Ministry of Health). It enables:

- **Patient Data Sharing**: Access patient medical records across facilities
- **Location Master**: Standardized location codes (Provinsi, Kota/Kabupaten, Kecamatan, Kelurahan)
- **Practitioner Directory**: Healthcare professional registry
- **Organization Registry**: Healthcare facility directory
- **Observation Data**: Lab results, vital signs, and clinical data

For more information: https://satusehat.kemkes.go.id

## Features

### Authentication Management

**OAuth 2.0 Client Credentials Flow**:
- Automatic token acquisition and refresh
- Token caching and reuse
- Multi-environment support (sandbox, production)
- Secure credential storage

### FHIR Resource Operations

**Supported Resources**:
- **Patient**: Create, read, search patient data
- **Location**: Query location hierarchy
- **Practitioner**: Access practitioner registry
- **Organization**: Healthcare facility directory
- **Observation**: Query and submit clinical observations

**Operations**:
- `create`: Create new FHIR resources
- `read`: Get resource by ID
- `search`: Query resources with parameters
- `update`: Modify existing resources
- `history`: View resource change history

### Data Transformation

**KREKI to SATUSEHAT Mapping**:
- Automatic data format conversion
- Code system translations (LOINC, SNOMED CT)
- Profile validation (Kemenkes FHIR profiles)
- Error handling and retry logic

**Emergency-Specific Extensions**:
- Emergency incident reporting
- Volunteer skill verification
- Clinical data extraction

### Error Handling & Resilience

**Retry Strategy**:
- Exponential backoff
- Max retry attempts
- Circuit breaker pattern
- Request queuing for failures

**Error Monitoring**:
- Detailed error logging
- SATUSEHAT API error tracking
- Alerting for critical failures
- Metrics for monitoring

## Technology Stack

### Backend

- **Language**: Node.js 20.x (TypeScript)
- **Framework**: Express.js / Fastify
- **FHIR Library**: fhir.js + Custom SDK
- **Database**: PostgreSQL 15+ (audit log)
- **Cache**: Redis 7+ (token caching)

### Infrastructure

- **Container**: Docker 24+
- **Orchestration**: Kubernetes
- **Monitoring**: Prometheus, Grafana
- **Logging**: ELK Stack

## Architecture

### System Design

```
┌──────────────────────────────────────────────────────────────┐
│                     KREKI Platform Services                  │
│  (Emergency Core, Auth Service, LMS, etc.)                   │
└───────────────────────────┬──────────────────────────────────┘
                            │
                            │ Internal API Calls
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                      SATUSEHAT Bridge                         │
├──────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Auth      │  │  Resource   │  │   Data              │ │
│  │  Manager    │  │  Mapper     │  │  Transformer        │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────────────┘ │
│         │                │                │                  │
│         └────────────────┼────────────────┘                  │
│                          │                                   │
│                  ┌───────┴───────┐                           │
│                  │   Request    │                           │
│                  │   Queue      │                           │
│                  └───────┬───────┘                           │
└──────────────────────────┼──────────────────────────────────┘
                           │
                           │ HTTPS + FHIR R4
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                    SATUSEHAT API                              │
│           (api-satusehat.kemkes.go.id)                       │
└──────────────────────────────────────────────────────────────┘
```

## Getting Started

### Prerequisites

```bash
# Required software
Node.js >= 20.0.0
Redis >= 7.0.0
Docker >= 24.0.0

# SATUSEHAT Account
- Organization registered with SATUSEHAT
- Client ID and Secret from SATUSEHAT portal
```

### SATUSEHAT Account Setup

1. **Register Organization**:
   - Visit: https://satusehat.kemkes.go.id
   - Submit organization registration
   - Wait for approval (1-2 weeks)

2. **Create OAuth Client**:
   - Login to SATUSEHAT portal
   - Create new OAuth 2.0 client
   - Note Client ID and Secret

3. **Get API Credentials**:
   - Client ID: `your-client-id`
   - Client Secret: `your-client-secret`

### Local Development Setup

```bash
# Clone repository
git clone https://github.com/kreki-indonesia/satusehat-bridge.git
cd satusehat-bridge

# Install dependencies
npm install

# Start Redis (Docker)
docker run -d -p 6379:6379 redis:7-alpine

# Configure environment
cp .env.example .env
# Edit .env with your SATUSEHAT credentials

# Start development server
npm run dev
```

### Environment Configuration

```env
# SATUSEHAT Configuration
SATUSEHAT_ENVIRONMENT=sandbox
SATUSEHAT_API_URL=https://api-satusehat.kemkes.go.id
SATUSEHAT_AUTH_URL=https://api-satusehat.kemkes.go.id/oauth2
SATUSEHAT_CLIENT_ID=your-satusehat-client-id
SATUSEHAT_CLIENT_SECRET=your-satusehat-client-secret

# API Configuration
API_PORT=3006
API_HOST=0.0.0.0
NODE_ENV=development

# Cache Configuration
REDIS_URL=redis://localhost:6379
TOKEN_CACHE_TTL=3600

# Retry Configuration
MAX_RETRIES=3
RETRY_DELAY=1000
REQUEST_TIMEOUT=30000

# Database (Audit Log)
DATABASE_URL=postgresql://kreki:kreki@localhost:5432/satusehat_bridge

# Monitoring
SENTRY_DSN=your-sentry-dsn
```

## API Documentation

### Authentication

The bridge handles SATUSEHAT authentication automatically. All internal calls require KREKI API authentication.

#### Get SATUSEHAT Token (Internal)

```
GET /api/v1/internal/token
```

**Response**:
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "patient/*.read location/*.read"
}
```

### Patient Operations

#### Create Patient

```
POST /api/v1/internal/patients
```

**Request Body** (KREKI format):
```json
{
  "name": "John Doe",
  "birthDate": "1980-01-15",
  "gender": "male",
  "nik": "1234567890123456",
  "phone": "+6281234567890",
  "address": {
    "province": "DKI Jakarta",
    "city": "Jakarta Pusat",
    "district": "Menteng",
    "village": "Kebon Sirih",
    "postalCode": "10310"
  }
}
```

**Response** (FHIR Patient):
```json
{
  "resourceType": "Patient",
  "id": "NUP-123456",
  "meta": {
    "versionId": "1"
  },
  "identifier": [
    {
      "system": "https://fhir.kemkes.go.id/id/nik",
      "value": "1234567890123456"
    }
  ],
  "name": [
    {
      "use": "official",
      "text": "John Doe"
    }
  ],
  "birthDate": "1980-01-15",
  "gender": "male",
  "address": [
    {
      "extension": [
        {
          "url": "https://fhir.kemkes.go.id/StructureDefinition/address-administrative-level",
          "extension": [
            {
              "url": "province",
              "valueCode": "31"
            },
            {
              "url": "city",
              "valueCode": "3171"
            },
            {
              "url": "district",
              "valueCode": "3171010"
            },
            {
              "url": "village",
              "valueCode": "3171010001"
            }
          ]
        }
      ],
      "text": "Jl. Merdeka No. 1, Jakarta Pusat",
      "postalCode": "10310"
    }
  ]
}
```

#### Search Patient

```
GET /api/v1/internal/patients?identifier=1234567890123456
```

**Query Parameters**:
- `identifier`: NIK number
- `name`: Patient name
- `birthdate`: Birth date (YYYY-MM-DD)

**Response**:
```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 1,
  "entry": [
    {
      "resource": {
        "resourceType": "Patient",
        "id": "NUP-123456"
      }
    }
  ]
}
```

### Location Operations

#### Get Location Hierarchy

```
GET /api/v1/internal/locations/hierarchy?province=31&city=3171
```

**Response**:
```json
{
  "province": {
    "code": "31",
    "name": "DKI Jakarta"
  },
  "city": {
    "code": "3171",
    "name": "Jakarta Pusat"
  },
  "districts": [
    {
      "code": "3171010",
      "name": "Menteng"
    }
  ]
}
```

### Observation Operations

#### Create Emergency Observation

```
POST /api/v1/internal/observations
```

**Request Body**:
```json
{
  "patient_id": "NUP-123456",
  "encounter_id": "emergency-456",
  "observations": [
    {
      "code": "8867-4",
      "system": "http://loinc.org",
      "display": "Heart rate",
      "value": 72,
      "unit": "beats/minute",
      "timestamp": "2025-01-09T10:30:00Z"
    },
    {
      "code": "8310-5",
      "system": "http://loinc.org",
      "display": "Body temperature",
      "value": 37.0,
      "unit": "Cel",
      "timestamp": "2025-01-09T10:30:00Z"
    }
  ]
}
```

## SDK Usage

### JavaScript/TypeScript SDK

```javascript
const { SatusehatClient } = require('@kreki/satusehat-sdk');

const client = new SatusehatClient({
  clientId: process.env.SATUSEHAT_CLIENT_ID,
  clientSecret: process.env.SATUSEHAT_CLIENT_SECRET,
  environment: 'sandbox'
});

// Create patient
const patient = await client.patients.create({
  name: 'John Doe',
  birthDate: '1980-01-15',
  gender: 'male',
  nik: '1234567890123456'
});

console.log(patient.id); // NUP-123456

// Search patient
const patients = await client.patients.search({
  identifier: '1234567890123456'
});

// Get location hierarchy
const locations = await client.locations.getHierarchy({
  province: '31',
  city: '3171'
});

// Create observation
const observation = await client.observations.create({
  patientId: 'NUP-123456',
  code: '8867-4',
  value: 72,
  unit: 'beats/minute'
});
```

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_PATIENT_DATA",
    "message": "NIK must be 16 digits",
    "details": {
      "field": "nik",
      "provided": "12345",
      "expected_length": 16
    },
    "timestamp": "2025-01-09T10:30:00Z",
    "request_id": "req-abc123"
  }
}
```

### Retry Strategy

```javascript
// Automatic retry with exponential backoff
const patient = await client.patients.create(data, {
  maxRetries: 3,
  retryDelay: 1000, // Initial delay in ms
  retryMultiplier: 2 // Exponential backoff
});
```

## Monitoring

### SATUSEHAT API Metrics

**Key Metrics**:
- `satusehat_requests_total`: Total API calls
- `satusehat_request_duration_seconds`: Request duration
- `satusehat_token_refresh_total`: Token refresh count
- `satusehat_errors_total`: API error count
- `satusehat_retry_attempts_total`: Retry attempts

### Health Checks

```bash
# Service health
curl http://localhost:3006/health

# SATUSEHAT API health
curl http://localhost:3006/health/satusehat

# Token status
curl http://localhost:3006/health/token
```

## Deployment

### Docker Deployment

```bash
# Build image
docker build -t satusehat-bridge:latest .

# Run container
docker run -d \
  --name satusehat-bridge \
  -p 3006:3006 \
  --env-file .env.production \
  satusehat-bridge:latest
```

### Kubernetes Deployment

```bash
# Deploy to Kubernetes
kubectl apply -f k8s/

# Check deployment
kubectl get pods -l app=satusehat-bridge

# Port forward for testing
kubectl port-forward svc/satusehat-bridge 3006:3006
```

## SATUSEHAT Environment

### Sandbox (Development)

- **URL**: https://api-satusehat.kemkes.go.id (sandbox)
- **Purpose**: Testing and development
- **Data**: Test data only
- **Cost**: Free

### Production

- **URL**: https://api-satusehat.kemkes.go.id (production)
- **Purpose**: Live patient data
- **Requirements**: Organization registration required
- **Data**: Real patient data

## Testing

### Unit Tests

```bash
npm run test
```

### Integration Tests (Sandbox)

```bash
# Run integration tests against sandbox
npm run test:integration
```

### Mock SATUSEHAT Server

For local development without SATUSEHAT access:

```bash
# Start mock server
npm run mock:start

# Run tests with mock
npm run test:mock
```

## Development Guidelines

### Code Style

- **Language**: TypeScript
- **Style Guide**: Airbnb TypeScript Style Guide
- **Linting**: ESLint + Prettier
- **Testing**: Jest

### Git Workflow

1. Create feature branch from `develop`
2. Make changes with clear commit messages
3. Create Pull Request
4. Code review required
5. Merge after approval

## Support

### Documentation
- **SATUSEHAT Official**: https://satusehat.kemkes.go.id
- **FHIR R4 Spec**: http://hl7.org/fhir/R4/
- **KREKI FHIR Guide**: https://fhir.kreki.or.id

### For Developers
- **GitHub Issues**: https://github.com/kreki-indonesia/satusehat-bridge/issues
- **GitHub Discussions**: https://github.com/kreki-indonesia/satusehat-bridge/discussions
- **Email**: dev-support@kreki.or.id

### For SATUSEHAT Support
- **Email**: satusehat@kemkes.go.id
- **Hotline**: +62 21 1234 5678

## Contributing

We welcome contributions!

1. Fork this repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a Pull Request

## Citation

If you use SATUSEHAT Bridge in your research or publication, please cite:

```bibtex
@misc{satusehat-bridge-2025,
  title={SATUSEHAT Bridge: Integration Wrapper for Indonesia's National Health Data Platform},
  author={{KREKI Development Team}},
  year={2025},
  publisher={Komunitas Relawan Emergensi Kesehatan Indonesia},
  url={https://github.com/kreki-indonesia/satusehat-bridge}
}
```

## Acknowledgments

- **Kemenkes RI**: For developing and maintaining SATUSEHAT
- **SATUSEHAT Team**: For technical support and guidance

## License

```
KREKI Source Available License (KSAL)

Copyright (c) 2025 Komunitas Relawan Emergensi Kesehatan Indonesia (KREKI)

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice,
   this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of KREKI nor the names of its contributors may be used
   to endorse or promote products derived from this software without specific
   prior written permission.

4. Commercial use or deployment requires a license agreement from KREKI.
   Contact: licensing@kreki.or.id

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED
AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

**Official Website**: https://kreki.or.id

**SATUSEHAT Integration**: https://satusehat.kreki.or.id

**Repository**: https://github.com/kreki-indonesia/satusehat-bridge

**License**: https://kreki.or.id/license
