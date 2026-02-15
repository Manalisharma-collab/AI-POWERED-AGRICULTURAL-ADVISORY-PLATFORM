# Design Document: AI-Powered Agricultural Advisory Platform

## Overview

The AI-Powered Agricultural Advisory Platform is a white-label, multi-tenant SaaS system that enables governments to deploy AI-powered agricultural chatbots for their farmers within 30 minutes. The platform uses a microservices architecture with shared AI/NLP services, isolated tenant data stores, and continuous data pipelines for real-time agricultural information.

The system consists of three primary user-facing interfaces:
1. **Government Data Upload Portal** - For initial platform configuration
2. **Farmer Chat Interface** - For conversational agricultural advice
3. **Government Admin Dashboard** - For content management and analytics

The platform integrates with external APIs for weather, soil, satellite, and market data, and uses machine learning models for crop recommendations, irrigation scheduling, nutrient management, and government scheme matching.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        FarmerWeb[Farmer Web Interface]
        AdminWeb[Admin Dashboard]
        UploadPortal[Data Upload Portal]
    end
    
    subgraph "API Gateway Layer"
        APIGateway[API Gateway + Load Balancer]
        Auth[Authentication Service]
    end
    
    subgraph "Application Services"
        ChatService[Chat Service]
        RecommendationService[Recommendation Engine]
        SchemeService[Scheme Matcher]
        DataIngestion[Data Ingestion Service]
        AdminService[Admin Service]
    end
    
    subgraph "Shared AI/NLP Services"
        NLPService[Multi-Language NLP Service]
        MLModels[ML Model Service]
        VoiceService[Voice Transcription Service]
    end
    
    subgraph "Data Pipeline"
        WeatherPipeline[Weather Data Pipeline]
        SoilPipeline[Soil/Satellite Pipeline]
        DataValidator[Data Validation Service]
    end
    
    subgraph "External APIs"
        WeatherAPI[Weather APIs]
        SoilAPI[Soil Data APIs]
        SatelliteAPI[Satellite APIs]
        MarketAPI[Market Price APIs]
    end
    
    subgraph "Data Layer"
        TenantDB[(Tenant Databases)]
        SharedCache[(Shared Cache)]
        KnowledgeBase[(Knowledge Base)]
        AuditLog[(Audit Logs)]
    end
    
    FarmerWeb --> APIGateway
    AdminWeb --> APIGateway
    UploadPortal --> APIGateway
    
    APIGateway --> Auth
    APIGateway --> ChatService
    APIGateway --> AdminService
    APIGateway --> DataIngestion
    
    ChatService --> NLPService
    ChatService --> RecommendationService
    ChatService --> SchemeService
    
    RecommendationService --> MLModels
    SchemeService --> MLModels
    
    DataIngestion --> DataValidator
    DataValidator --> KnowledgeBase
    
    WeatherPipeline --> WeatherAPI
    SoilPipeline --> SoilAPI
    SoilPipeline --> SatelliteAPI
    
    WeatherPipeline --> DataValidator
    SoilPipeline --> DataValidator
    
    ChatService --> TenantDB
    AdminService --> TenantDB
    RecommendationService --> KnowledgeBase
    SchemeService --> KnowledgeBase
    
    Auth --> AuditLog
    AdminService --> AuditLog
```

### Multi-Tenant Architecture

The platform uses a **hybrid multi-tenant model**:
- **Isolated tenant databases** for government-specific data (schemes, farmers, configurations)
- **Shared services** for AI/NLP, ML models, and data pipelines
- **Tenant context propagation** through all service calls via JWT tokens
- **Resource isolation** using Kubernetes namespaces and resource quotas

Each government tenant has:
- Dedicated database schema or database instance
- Isolated file storage for uploaded data
- Tenant-specific configuration (languages, branding, regional settings)
- Separate encryption keys for data at rest

### Technology Stack Recommendations

**Frontend:**
- React or Vue.js for web interfaces
- Progressive Web App (PWA) for offline support
- WebSocket for real-time chat
- Web Speech API for voice input

**Backend:**
- Node.js or Python for microservices
- GraphQL or REST APIs
- Redis for caching and session management
- Message queue (RabbitMQ or Kafka) for async processing

**AI/ML:**
- TensorFlow or PyTorch for ML models
- Hugging Face Transformers for NLP
- Google Cloud Speech-to-Text or AWS Transcribe for voice
- scikit-learn for recommendation algorithms

**Data Storage:**
- PostgreSQL for tenant data (with row-level security)
- MongoDB for unstructured knowledge base
- Redis for caching and real-time data
- S3 or equivalent for file storage

**Infrastructure:**
- Kubernetes for container orchestration
- Docker for containerization
- Terraform for infrastructure as code
- Prometheus + Grafana for monitoring

## Components and Interfaces

### 1. API Gateway and Authentication

**Responsibilities:**
- Route requests to appropriate services
- Enforce rate limiting and throttling
- Handle authentication and authorization
- Propagate tenant context to downstream services

**Authentication Flow:**
```
1. User submits credentials
2. Auth service validates against tenant database
3. Generate JWT with tenant_id, user_id, role
4. Return JWT to client
5. Client includes JWT in all subsequent requests
6. API Gateway validates JWT and extracts tenant context
```

**Interface:**
```typescript
interface AuthRequest {
  username: string;
  password: string;
  tenant_id: string;
}

interface AuthResponse {
  token: string;
  expires_at: number;
  user: {
    id: string;
    role: 'farmer' | 'admin';
    tenant_id: string;
  };
}

interface TenantContext {
  tenant_id: string;
  user_id: string;
  role: string;
  permissions: string[];
}
```

### 2. Data Ingestion Service

**Responsibilities:**
- Accept file uploads (Excel, CSV) from government admins
- Validate file structure and data quality
- Parse and transform data into internal format
- Trigger platform configuration workflow
- Track upload progress and report errors

**Data Upload Workflow:**
```
1. Admin uploads files (schemes, crops, regional data, config)
2. Service validates file formats and required fields
3. Service parses data and performs semantic validation
4. Service stores raw data in tenant storage
5. Service triggers Knowledge Base creation
6. Service triggers ML model training
7. Service runs automated tests
8. Service notifies admin of completion or errors
```

**Interface:**
```typescript
interface DataUploadRequest {
  file_type: 'schemes' | 'crops' | 'regional_data' | 'config';
  file: Buffer;
  filename: string;
  tenant_id: string;
}

interface DataUploadResponse {
  upload_id: string;
  status: 'validating' | 'processing' | 'completed' | 'failed';
  progress: number;
  errors: ValidationError[];
}

interface ValidationError {
  row: number;
  column: string;
  message: string;
  severity: 'error' | 'warning';
}

interface SchemeData {
  scheme_id: string;
  name: string;
  description: string;
  eligibility_criteria: {
    min_farm_size?: number;
    max_farm_size?: number;
    crop_types?: string[];
    farmer_category?: string[];
    location?: string[];
  };
  benefits: string;
  application_process: string;
}

interface CropData {
  crop_id: string;
  name: string;
  local_names: { [language: string]: string };
  suitable_soil_types: string[];
  suitable_climate_zones: string[];
  water_requirements: string;
  growing_duration_days: number;
  expected_yield: string;
}

interface RegionalData {
  region_id: string;
  name: string;
  soil_types: string[];
  climate_zone: string;
  average_rainfall_mm: number;
  temperature_range: { min: number; max: number };
}
```

### 3. Knowledge Base Service

**Responsibilities:**
- Store and index agricultural knowledge
- Provide fast retrieval for chat queries
- Support semantic search across multiple languages
- Update knowledge base with new data from pipelines

**Knowledge Base Structure:**
```typescript
interface KnowledgeBase {
  tenant_id: string;
  schemes: SchemeData[];
  crops: CropData[];
  regional_data: RegionalData[];
  advisories: Advisory[];
  faqs: FAQ[];
  metadata: {
    last_updated: Date;
    version: string;
  };
}

interface Advisory {
  advisory_id: string;
  title: string;
  content: string;
  category: string;
  applicable_regions: string[];
  applicable_crops: string[];
  valid_from: Date;
  valid_until: Date;
}
```

**Indexing Strategy:**
- Use vector embeddings for semantic search
- Create language-specific indexes for each supported language
- Index by crop, region, season, and topic
- Cache frequently accessed knowledge

### 4. Chat Service

**Responsibilities:**
- Handle real-time chat connections (WebSocket)
- Process incoming farmer queries
- Coordinate with NLP service for intent detection
- Route queries to appropriate recommendation services
- Format and return responses
- Maintain conversation context

**Chat Flow:**
```
1. Farmer sends message (text or voice)
2. If voice, transcribe to text
3. Detect language
4. Extract intent and entities (NLP service)
5. Route to appropriate handler:
   - Crop recommendation → Recommendation Engine
   - Irrigation advice → Recommendation Engine
   - Nutrient advice → Recommendation Engine
   - Scheme query → Scheme Matcher
   - General query → Knowledge Base search
6. Format response in farmer's language
7. Return response within 4 seconds
8. Store conversation in database
```

**Interface:**
```typescript
interface ChatMessage {
  message_id: string;
  farmer_id: string;
  tenant_id: string;
  content: string;
  type: 'text' | 'voice';
  language: string;
  timestamp: Date;
}

interface ChatResponse {
  response_id: string;
  content: string;
  type: 'text' | 'structured';
  structured_data?: CropRecommendation | IrrigationSchedule | SchemeMatch[];
  follow_up_questions?: string[];
  timestamp: Date;
}

interface Intent {
  intent_type: 'crop_recommendation' | 'irrigation' | 'nutrient' | 'scheme' | 'general';
  confidence: number;
  entities: { [key: string]: string };
}
```

### 5. NLP Service

**Responsibilities:**
- Detect language from text
- Perform intent classification
- Extract entities (crops, locations, dates, quantities)
- Translate between languages
- Handle agricultural terminology

**NLP Pipeline:**
```
1. Language detection (fastText or langdetect)
2. Tokenization and normalization
3. Intent classification (fine-tuned BERT or similar)
4. Named entity recognition (custom agricultural NER model)
5. Sentiment analysis (optional, for feedback)
6. Translation (if needed, using mBART or similar)
```

**Interface:**
```typescript
interface NLPRequest {
  text: string;
  tenant_id: string;
  context?: ConversationContext;
}

interface NLPResponse {
  language: string;
  intent: Intent;
  entities: Entity[];
  sentiment?: 'positive' | 'neutral' | 'negative';
  translated_text?: string;
}

interface Entity {
  type: 'crop' | 'location' | 'date' | 'quantity' | 'soil_type' | 'season';
  value: string;
  normalized_value: string;
  confidence: number;
}

interface ConversationContext {
  previous_intents: string[];
  farmer_profile: FarmerProfile;
  current_topic?: string;
}
```

### 6. Recommendation Engine

**Responsibilities:**
- Generate crop recommendations based on multiple factors
- Calculate irrigation schedules dynamically
- Provide nutrient management advice
- Integrate real-time weather and soil data
- Personalize recommendations based on farmer profile

**Crop Recommendation Algorithm:**
```
1. Load farmer profile (location, soil type, farm size, resources)
2. Load regional data (climate, rainfall, temperature)
3. Load current weather forecast
4. Filter crops suitable for soil type and climate
5. Filter crops suitable for current season
6. Score each crop based on:
   - Soil suitability (0-1)
   - Climate suitability (0-1)
   - Water availability vs requirements (0-1)
   - Market price trends (0-1)
   - Historical yield in region (0-1)
   - Farmer resources vs crop requirements (0-1)
7. Calculate weighted score: 
   score = w1*soil + w2*climate + w3*water + w4*market + w5*yield + w6*resources
8. Rank crops by score
9. Return top N recommendations with explanations
```

**Irrigation Scheduling Algorithm:**
```
1. Load crop type and current growth stage
2. Load base water requirements for crop and stage
3. Load soil type and water retention capacity
4. Load current soil moisture (if available)
5. Load weather forecast (rainfall, temperature, humidity)
6. Calculate daily water requirement:
   ETc = ETo * Kc
   where ETc = crop evapotranspiration
         ETo = reference evapotranspiration (from weather)
         Kc = crop coefficient (varies by growth stage)
7. Adjust for rainfall:
   irrigation_needed = ETc - effective_rainfall
8. Adjust for soil moisture:
   if soil_moisture > threshold: reduce irrigation
9. Generate schedule with dates, times, and volumes
10. Update schedule daily based on new weather data
```

**Nutrient Management Algorithm:**
```
1. Load crop type and growth stage
2. Load soil test data (if available) or use regional defaults
3. Load crop nutrient requirements (N, P, K) by stage
4. Calculate nutrient deficit:
   deficit = crop_requirement - soil_available
5. Recommend fertilizer type and quantity:
   - If soil data available: precise recommendations
   - If no soil data: conservative recommendations
6. Generate application schedule based on growth stages
7. Provide both organic and synthetic options
8. Include application methods and precautions
```

**Interface:**
```typescript
interface CropRecommendationRequest {
  farmer_id: string;
  tenant_id: string;
  season?: string;
  preferences?: {
    max_water_requirement?: string;
    max_investment?: number;
    preferred_crops?: string[];
  };
}

interface CropRecommendation {
  crop_id: string;
  crop_name: string;
  suitability_score: number;
  reasons: string[];
  expected_yield: string;
  water_requirement: string;
  growing_duration_days: number;
  estimated_investment: number;
  estimated_revenue: number;
  risks: string[];
}

interface IrrigationScheduleRequest {
  farmer_id: string;
  tenant_id: string;
  crop_id: string;
  planting_date: Date;
  farm_size: number;
}

interface IrrigationSchedule {
  crop_name: string;
  current_stage: string;
  schedule: IrrigationEvent[];
  total_water_requirement: number;
  notes: string[];
}

interface IrrigationEvent {
  date: Date;
  time_of_day: string;
  water_volume_liters: number;
  duration_minutes: number;
  reason: string;
}

interface NutrientRecommendationRequest {
  farmer_id: string;
  tenant_id: string;
  crop_id: string;
  planting_date: Date;
  soil_test_data?: SoilTestData;
}

interface NutrientRecommendation {
  crop_name: string;
  current_stage: string;
  npk_requirements: {
    nitrogen_kg: number;
    phosphorus_kg: number;
    potassium_kg: number;
  };
  fertilizer_options: FertilizerOption[];
  application_schedule: ApplicationEvent[];
}

interface FertilizerOption {
  type: 'organic' | 'synthetic';
  name: string;
  quantity: string;
  npk_ratio: string;
  estimated_cost: number;
}

interface ApplicationEvent {
  date: Date;
  growth_stage: string;
  fertilizer: string;
  quantity: string;
  method: string;
  precautions: string[];
}
```

### 7. Scheme Matcher Service

**Responsibilities:**
- Match farmers with eligible government schemes
- Filter schemes based on eligibility criteria
- Rank schemes by relevance and benefit
- Provide application guidance

**Matching Algorithm:**
```
1. Load farmer profile
2. Load all schemes for tenant
3. For each scheme:
   a. Check farm size eligibility
   b. Check crop type eligibility
   c. Check location eligibility
   d. Check farmer category eligibility
   e. Check any custom criteria
4. Filter schemes where all criteria match
5. Calculate relevance score:
   - Benefit amount (higher = better)
   - Application complexity (lower = better)
   - Success rate (higher = better)
   - Deadline proximity (sooner = higher priority)
6. Rank schemes by relevance score
7. Return top matches with explanations
```

**Interface:**
```typescript
interface SchemeMatchRequest {
  farmer_id: string;
  tenant_id: string;
  filters?: {
    scheme_category?: string;
    min_benefit?: number;
  };
}

interface SchemeMatch {
  scheme_id: string;
  scheme_name: string;
  relevance_score: number;
  eligibility_status: 'eligible' | 'partially_eligible' | 'not_eligible';
  match_reasons: string[];
  benefits: string;
  estimated_benefit_amount?: number;
  application_deadline?: Date;
  application_process: string;
  required_documents: string[];
}
```

### 8. Data Pipeline Services

**Responsibilities:**
- Continuously fetch data from external APIs
- Validate and transform external data
- Update knowledge base with new data
- Handle API failures and retries
- Monitor data freshness

**Weather Data Pipeline:**
```
1. Every hour:
   a. Fetch current weather for all regions
   b. Fetch 7-day forecast
   c. Calculate ETo (reference evapotranspiration)
2. Validate data quality
3. Store in cache with timestamp
4. Update affected irrigation schedules
5. Notify farmers of significant weather changes
```

**Soil/Satellite Data Pipeline:**
```
1. Every 15-20 days:
   a. Fetch satellite imagery for regions
   b. Fetch soil moisture data
   c. Process imagery for vegetation indices (NDVI)
2. Validate data quality
3. Store in knowledge base
4. Update crop health assessments
5. Trigger alerts for anomalies
```

**Interface:**
```typescript
interface WeatherData {
  region_id: string;
  timestamp: Date;
  temperature_celsius: number;
  humidity_percent: number;
  rainfall_mm: number;
  wind_speed_kmh: number;
  forecast: WeatherForecast[];
  eto_mm: number; // Reference evapotranspiration
}

interface WeatherForecast {
  date: Date;
  temperature_min: number;
  temperature_max: number;
  rainfall_probability: number;
  expected_rainfall_mm: number;
}

interface SoilSatelliteData {
  region_id: string;
  timestamp: Date;
  soil_moisture_percent: number;
  ndvi: number; // Normalized Difference Vegetation Index
  surface_temperature: number;
  anomalies: string[];
}
```

### 9. Admin Service

**Responsibilities:**
- Manage government schemes and advisories
- Provide analytics and reporting
- Manage farmer profiles
- Send broadcast messages
- Export data

**Interface:**
```typescript
interface AdminAnalytics {
  tenant_id: string;
  period: { start: Date; end: Date };
  metrics: {
    total_farmers: number;
    active_farmers: number;
    total_queries: number;
    queries_by_category: { [category: string]: number };
    average_response_time_ms: number;
    scheme_applications: number;
    top_crops_recommended: { crop: string; count: number }[];
    farmer_satisfaction_score: number;
  };
}

interface BroadcastMessage {
  tenant_id: string;
  target_audience: {
    regions?: string[];
    crops?: string[];
    all_farmers?: boolean;
  };
  message: string;
  language: string;
  priority: 'low' | 'medium' | 'high';
  scheduled_time?: Date;
}
```

## Data Models

### Farmer Profile

```typescript
interface FarmerProfile {
  farmer_id: string;
  tenant_id: string;
  personal_info: {
    name: string;
    phone: string;
    language_preference: string;
  };
  farm_info: {
    location: {
      region_id: string;
      latitude?: number;
      longitude?: number;
    };
    farm_size_hectares: number;
    soil_type: string;
    irrigation_type: 'rainfed' | 'drip' | 'sprinkler' | 'flood';
    current_crops: string[];
  };
  resources: {
    has_electricity: boolean;
    has_water_access: boolean;
    equipment: string[];
  };
  preferences: {
    preferred_crops: string[];
    risk_tolerance: 'low' | 'medium' | 'high';
  };
  created_at: Date;
  updated_at: Date;
}
```

### Conversation History

```typescript
interface Conversation {
  conversation_id: string;
  farmer_id: string;
  tenant_id: string;
  messages: ConversationMessage[];
  started_at: Date;
  last_message_at: Date;
  status: 'active' | 'closed';
}

interface ConversationMessage {
  message_id: string;
  sender: 'farmer' | 'system';
  content: string;
  language: string;
  intent?: Intent;
  structured_data?: any;
  timestamp: Date;
}
```

### Tenant Configuration

```typescript
interface TenantConfig {
  tenant_id: string;
  government_info: {
    country: string;
    department: string;
    contact_email: string;
  };
  branding: {
    logo_url: string;
    primary_color: string;
    platform_name: string;
  };
  languages: {
    supported: string[];
    default: string;
  };
  features: {
    voice_input_enabled: boolean;
    satellite_data_enabled: boolean;
    market_prices_enabled: boolean;
  };
  api_keys: {
    weather_api: string;
    soil_api?: string;
    satellite_api?: string;
    market_api?: string;
  };
  created_at: Date;
  status: 'active' | 'suspended' | 'trial';
}
```

