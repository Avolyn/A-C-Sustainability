# Product Requirements Document
## Carbon-Aware AI Development & Deployment Platform - Proof of Concept

**Version:** 1.0  
**Date:** December 18, 2025  
**Document Owner:** Enterprise Architecture Team  
**Status:** Draft for Review

---

## 1. Executive Summary

### 1.1 Purpose
This PRD defines the technical requirements for a Proof of Concept (POC) that integrates carbon tracking and optimization capabilities into enterprise AI development and deployment workflows. The solution leverages Carbon Aware SDK and CodeCarbon to provide real-time carbon footprint monitoring, historical analysis, and intelligent workload scheduling for AI/ML operations.

### 1.2 Business Objectives
- Establish baseline carbon emissions metrics for AI/ML workloads across the enterprise
- Enable carbon-aware scheduling of training jobs and inference workloads
- Provide visibility into carbon costs alongside traditional operational metrics
- Support corporate sustainability reporting requirements (Scope 2 emissions)
- Demonstrate ROI through reduced energy costs and improved resource utilization

### 1.3 Success Criteria
- Successfully track carbon emissions for 3+ representative AI workloads
- Demonstrate 15-25% reduction in carbon emissions through intelligent scheduling
- Integration with existing CI/CD pipelines with <5% overhead
- Dashboard providing real-time and historical carbon metrics
- Executive-ready sustainability reporting capability

---

## 2. Background & Context

### 2.1 Problem Statement
Enterprise AI workloads consume significant computational resources, resulting in substantial carbon emissions. Current development and deployment practices lack:
- Visibility into carbon costs of AI operations
- Mechanisms to optimize workload scheduling based on grid carbon intensity
- Integrated carbon tracking in ML pipelines
- Standardized carbon accounting for AI/ML initiatives

### 2.2 Current State
- AI/ML teams use heterogeneous tooling (Kubernetes, Azure ML, AWS SageMaker, on-prem clusters)
- No unified carbon tracking across platforms
- Training jobs scheduled based on resource availability, not carbon efficiency
- Manual, quarterly carbon reporting with high estimation errors
- Lack of developer awareness regarding carbon impact of their work

### 2.3 Strategic Alignment
- Corporate Net Zero commitment by 2040
- ESG reporting requirements (CDP, TCFD)
- Cloud FinOps initiatives
- Green Software Foundation principles adoption

---

## 3. Scope

### 3.1 In-Scope for POC

**Phase 1 - Foundation (Weeks 1-4)**
- Integration of CodeCarbon library into ML training pipelines
- Carbon Aware SDK deployment for grid intensity data
- Basic carbon metrics collection and storage
- Proof-of-concept dashboard for carbon visualization

**Phase 2 - Intelligence (Weeks 5-8)**
- Carbon-aware job scheduling implementation
- Integration with Kubernetes/container orchestration
- Historical carbon analysis and reporting
- Developer tooling and IDE plugins

**Phase 3 - Scale & Reporting (Weeks 9-12)**
- Multi-cloud carbon tracking aggregation
- Executive dashboard and reporting templates
- API layer for downstream integrations
- Documentation and best practices guide

### 3.2 Out-of-Scope
- Full Scope 3 (supply chain) emissions tracking
- Hardware lifecycle carbon accounting
- Non-AI workload carbon tracking
- Production rollout (deferred to post-POC phase)
- Integration with financial systems

### 3.3 Target Workloads
1. **LLM Fine-tuning Jobs** - High compute, batch processing
2. **Computer Vision Model Training** - GPU-intensive, scheduled
3. **Real-time Inference Services** - Continuous, latency-sensitive
4. **Data Processing Pipelines** - Variable compute, deferrable

---

## 4. Technical Architecture

### 4.1 System Components

#### 4.1.1 CodeCarbon Integration Layer
**Purpose:** Instrument ML code to track energy consumption and carbon emissions

**Technical Specifications:**
```
Component: CodeCarbon Tracker
Version: ≥2.3.0
Integration Method: Python decorator/context manager
Deployment: Embedded in training scripts and inference services
```

**Key Features:**
- Automatic GPU/CPU energy measurement
- CO2 emissions calculation based on location and grid intensity
- Emission data export (JSON, CSV, API)
- Support for multi-GPU configurations
- Offline mode for air-gapped environments

**Integration Points:**
- PyTorch training loops
- TensorFlow/Keras callbacks
- Jupyter notebooks
- CI/CD pipeline steps
- Container initialization hooks

#### 4.1.2 Carbon Aware SDK Layer
**Purpose:** Provide real-time and forecasted grid carbon intensity data

**Technical Specifications:**
```
Component: Carbon Aware SDK
Version: ≥1.0.0
Deployment: Containerized microservice (Kubernetes)
API: RESTful endpoints + WebSocket for real-time updates
Data Sources: WattTime API, ElectricityMap API, ISO grid data
```

**Key Features:**
- Current carbon intensity by region/zone
- 24-hour forecast carbon intensity
- Historical carbon intensity data
- Multi-region support (Azure regions, AWS regions, on-prem DCs)
- Caching layer for API optimization

**API Endpoints:**
```
GET /emissions/current/{location}
GET /emissions/forecast/{location}?window=24h
GET /emissions/best-time/{location}?duration=4h&window=48h
GET /emissions/average/{location}?start={ISO8601}&end={ISO8601}
```

#### 4.1.3 Carbon Orchestration Engine
**Purpose:** Intelligent workload scheduling based on carbon intensity

**Technical Specifications:**
```
Component: Custom Carbon Scheduler
Runtime: Golang microservice
Integration: Kubernetes Scheduler Extender / Slurm plugin
Decision Engine: Rule-based + ML optimization
```

**Scheduling Logic:**
1. Query Carbon Aware SDK for current and forecasted intensity
2. Evaluate job characteristics (priority, deadline, carbon budget)
3. Calculate optimal execution window
4. Submit job to appropriate execution queue
5. Monitor and adjust based on actual vs. predicted intensity

**Configuration Parameters:**
- `carbon_threshold`: Maximum acceptable gCO2eq/kWh
- `scheduling_flexibility`: Time window for job deferral (hours)
- `priority_override`: Allow high-priority jobs to bypass carbon constraints
- `region_preference`: Preferred datacenter/region for workload placement

#### 4.1.4 Data Storage Layer
**Purpose:** Centralized storage for carbon metrics and metadata

**Technical Specifications:**
```
Time-Series DB: InfluxDB 2.x or TimescaleDB
Schema:
  - emissions_tracking
    - timestamp, job_id, duration, energy_kwh, emissions_co2, location, 
      hardware_config, model_type, framework, cost_usd
  - grid_intensity
    - timestamp, location, intensity_gco2_kwh, source, forecast_flag
  - job_metadata
    - job_id, user, team, project, git_commit, model_architecture
```

**Retention Policy:**
- Real-time data: 90 days full resolution
- Aggregated data: 2 years (hourly rollups)
- Historical archive: S3/Azure Blob (indefinite)

#### 4.1.5 Visualization & Reporting Layer
**Purpose:** Dashboards and reports for developers and executives

**Technical Specifications:**
```
Framework: Grafana 10.x + Custom React dashboard
Deployment: Kubernetes service with persistent storage
Authentication: SSO integration (SAML 2.0)
```

**Dashboard Views:**
1. **Developer Dashboard**
   - Personal carbon footprint by job
   - Model comparison (carbon per epoch, per accuracy point)
   - Real-time training emissions
   - Carbon budget tracking

2. **Team Dashboard**
   - Team aggregate emissions (daily, weekly, monthly)
   - Leaderboard (most carbon-efficient models)
   - Scheduling recommendations
   - Cost vs. carbon trade-offs

3. **Executive Dashboard**
   - Enterprise-wide AI carbon footprint trends
   - Carbon intensity by business unit/project
   - ROI metrics (carbon reduced, cost saved)
   - Regulatory reporting exports (CSV, PDF)

### 4.2 Integration Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Developer Workstation                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ IDE Plugin   │  │ CLI Tool     │  │ Jupyter      │      │
│  │ (VS Code)    │  │ (carbon-cli) │  │ Extension    │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
└─────────┼──────────────────┼──────────────────┼─────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
                    ┌────────▼──────────┐
                    │   CI/CD Pipeline   │
                    │   (GitLab/GitHub)  │
                    └────────┬───────────┘
                             │
          ┌──────────────────┴──────────────────┐
          │                                     │
┌─────────▼────────┐                 ┌──────────▼─────────┐
│  Training Jobs    │                 │  Inference Services │
│  (Kubernetes)     │                 │  (Kubernetes)       │
│                   │                 │                     │
│  ┌─────────────┐  │                 │  ┌──────────────┐  │
│  │ CodeCarbon  │  │                 │  │ CodeCarbon   │  │
│  │ Decorator   │  │                 │  │ Tracker      │  │
│  └──────┬──────┘  │                 │  └──────┬───────┘  │
└─────────┼─────────┘                 └─────────┼──────────┘
          │                                     │
          └──────────────────┬──────────────────┘
                             │
                    ┌────────▼──────────┐
                    │ Carbon Metrics API │
                    │  (FastAPI/Flask)   │
                    └────────┬───────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
┌─────────▼────────┐ ┌───────▼────────┐ ┌──────▼─────────┐
│ Carbon Aware SDK │ │ Time-Series DB │ │ Object Storage │
│  (Microservice)  │ │  (InfluxDB)    │ │  (S3/Azure)    │
└─────────┬────────┘ └───────┬────────┘ └────────────────┘
          │                  │
          │         ┌────────▼──────────┐
          │         │ Carbon Scheduler  │
          │         │    (Go Service)   │
          │         └────────┬──────────┘
          │                  │
┌─────────▼──────────────────▼───────────┐
│       Visualization Layer               │
│  ┌──────────┐      ┌─────────────┐     │
│  │ Grafana  │      │ Custom React│     │
│  │ Dashboards│      │ Dashboard   │     │
│  └──────────┘      └─────────────┘     │
└─────────────────────────────────────────┘
```

### 4.3 Data Flow

**Training Job Flow:**
1. Developer commits code with CodeCarbon decorators
2. CI/CD pipeline triggers training job
3. Carbon Scheduler queries Carbon Aware SDK for optimal execution time
4. Job scheduled based on carbon intensity forecast
5. CodeCarbon tracks energy consumption during execution
6. Emissions data posted to Carbon Metrics API
7. Data stored in InfluxDB and visualized in dashboards
8. Post-job report sent to developer

**Real-time Inference Flow:**
1. Inference service initializes with CodeCarbon tracker
2. Periodic emissions snapshots (every 5 minutes)
3. Data aggregated and pushed to Carbon Metrics API
4. Real-time dashboard updates via WebSocket
5. Alerting if carbon intensity exceeds thresholds

---

## 5. Technical Requirements

### 5.1 Functional Requirements

#### FR-1: Carbon Tracking
- **FR-1.1:** System SHALL track energy consumption (kWh) for all instrumented workloads
- **FR-1.2:** System SHALL calculate CO2 emissions using location-based grid intensity
- **FR-1.3:** System SHALL support multi-GPU and distributed training configurations
- **FR-1.4:** System SHALL capture workload metadata (model type, dataset, hardware, duration)
- **FR-1.5:** System SHALL provide APIs for programmatic access to carbon metrics

#### FR-2: Carbon-Aware Scheduling
- **FR-2.1:** System SHALL query real-time grid carbon intensity data
- **FR-2.2:** System SHALL provide 24-hour carbon intensity forecasts
- **FR-2.3:** System SHALL recommend optimal execution windows for batch jobs
- **FR-2.4:** System SHALL support configurable carbon budgets per team/project
- **FR-2.5:** System SHALL enable manual override for high-priority workloads

#### FR-3: Visualization & Reporting
- **FR-3.1:** System SHALL provide real-time dashboards for individual developers
- **FR-3.2:** System SHALL aggregate team and enterprise-level carbon metrics
- **FR-3.3:** System SHALL generate historical carbon reports (daily, weekly, monthly)
- **FR-3.4:** System SHALL export data in standard formats (CSV, JSON, PDF)
- **FR-3.5:** System SHALL support role-based access control for dashboard views

#### FR-4: Developer Integration
- **FR-4.1:** System SHALL provide Python libraries for training script instrumentation
- **FR-4.2:** System SHALL offer CLI tools for carbon impact estimation
- **FR-4.3:** System SHALL integrate with Jupyter notebooks
- **FR-4.4:** System SHALL provide VS Code extension for inline carbon feedback
- **FR-4.5:** System SHALL support CI/CD pipeline integration

### 5.2 Non-Functional Requirements

#### NFR-1: Performance
- **NFR-1.1:** CodeCarbon instrumentation SHALL add <2% overhead to training time
- **NFR-1.2:** Carbon Aware SDK SHALL respond to API requests within 200ms (p95)
- **NFR-1.3:** Dashboard SHALL load initial view within 3 seconds
- **NFR-1.4:** System SHALL support 100+ concurrent training jobs

#### NFR-2: Scalability
- **NFR-2.1:** System SHALL handle 1000+ jobs per day
- **NFR-2.2:** Time-series database SHALL store 90 days of minute-level data
- **NFR-2.3:** System SHALL support multi-region deployment
- **NFR-2.4:** Architecture SHALL be horizontally scalable

#### NFR-3: Reliability
- **NFR-3.1:** Core services SHALL maintain 99.5% uptime
- **NFR-3.2:** System SHALL gracefully degrade if Carbon Aware SDK is unavailable
- **NFR-3.3:** Data collection SHALL continue during network partitions (offline mode)
- **NFR-3.4:** System SHALL implement automatic retry logic for API failures

#### NFR-4: Security
- **NFR-4.1:** All APIs SHALL require authentication (OAuth 2.0 or API keys)
- **NFR-4.2:** Dashboard SHALL integrate with enterprise SSO
- **NFR-4.3:** Sensitive data SHALL be encrypted at rest and in transit (TLS 1.3)
- **NFR-4.4:** System SHALL implement audit logging for all carbon data access

#### NFR-5: Maintainability
- **NFR-5.1:** All components SHALL use containerized deployment (Docker)
- **NFR-5.2:** Infrastructure SHALL be defined as code (Terraform/Helm)
- **NFR-5.3:** System SHALL include comprehensive monitoring (Prometheus/Grafana)
- **NFR-5.4:** Documentation SHALL cover API specs, deployment, and troubleshooting

---

## 6. Implementation Phases

### Phase 1: Foundation (Weeks 1-4)

**Objectives:**
- Deploy core infrastructure
- Integrate CodeCarbon into sample workloads
- Establish baseline carbon metrics

**Deliverables:**
1. **Week 1-2: Infrastructure Setup**
   - Kubernetes namespace provisioning
   - InfluxDB deployment and schema configuration
   - Carbon Aware SDK containerized deployment
   - CI/CD pipeline scaffolding

2. **Week 3: CodeCarbon Integration**
   - Python library integration in 3 reference workloads
   - Emission data collection validation
   - API endpoint development for data ingestion

3. **Week 4: Basic Visualization**
   - Grafana dashboard installation
   - Basic carbon metrics dashboards (job-level)
   - Data validation and quality checks

**Exit Criteria:**
- [ ] All infrastructure components deployed and healthy
- [ ] Carbon emissions tracked for 3+ workloads
- [ ] Basic dashboard displaying carbon metrics
- [ ] Technical documentation completed

### Phase 2: Intelligence (Weeks 5-8)

**Objectives:**
- Implement carbon-aware scheduling
- Develop developer tooling
- Enhance reporting capabilities

**Deliverables:**
1. **Week 5-6: Carbon Scheduler Development**
   - Scheduler service implementation
   - Kubernetes scheduler extender integration
   - Forecasting logic and optimization algorithms
   - Configuration management (carbon budgets, thresholds)

2. **Week 7: Developer Tooling**
   - CLI tool for carbon estimation (pre-training)
   - VS Code extension (beta)
   - Jupyter notebook widget
   - CI/CD pipeline carbon gates

3. **Week 8: Enhanced Dashboards**
   - Team-level aggregation dashboards
   - Carbon efficiency leaderboards
   - Scheduling recommendation UI
   - Historical trend analysis views

**Exit Criteria:**
- [ ] Carbon scheduler successfully defers 50%+ of eligible jobs
- [ ] Developer tools installed by 10+ users
- [ ] Enhanced dashboards deployed
- [ ] Demonstrated 15%+ carbon reduction from scheduling

### Phase 3: Scale & Reporting (Weeks 9-12)

**Objectives:**
- Multi-cloud support
- Executive reporting
- Production readiness assessment

**Deliverables:**
1. **Week 9-10: Multi-Cloud Integration**
   - Azure ML carbon tracking integration
   - AWS SageMaker integration (if applicable)
   - On-premise datacenter carbon intensity data
   - Cross-platform aggregation

2. **Week 11: Executive Reporting**
   - Executive dashboard with KPIs
   - Automated monthly carbon reports
   - CSV/PDF export functionality
   - API documentation for downstream integrations

3. **Week 12: Production Readiness**
   - Load testing and performance optimization
   - Security audit and remediation
   - Runbook and operational procedures
   - Final POC demonstration and ROI analysis

**Exit Criteria:**
- [ ] Multi-cloud carbon tracking operational
- [ ] Executive dashboard approved by stakeholders
- [ ] System passes security review
- [ ] POC success metrics achieved
- [ ] Production rollout plan approved

---

## 7. Success Metrics

### 7.1 Technical Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Carbon emissions tracked | 95%+ of AI workloads | Job coverage report |
| Scheduling overhead | <5% increase in queue time | Kubernetes metrics |
| API response time | <200ms (p95) | Prometheus monitoring |
| Dashboard load time | <3 seconds | Browser performance API |
| System uptime | >99.5% | Uptime monitoring |

### 7.2 Business Metrics
| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Carbon reduction (from scheduling) | 15-25% | Pre/post comparison |
| Developer adoption | 50+ active users | Usage analytics |
| Energy cost savings | 10-15% reduction | Cloud billing analysis |
| Reporting time reduction | 80% faster | Time tracking |
| Executive satisfaction | 8/10 score | Stakeholder survey |

### 7.3 Sustainability Metrics
| Metric | Baseline | Target Reduction |
|--------|----------|------------------|
| Monthly AI carbon footprint | TBD (Week 4) | 20% by Week 12 |
| Carbon per model trained | TBD (Week 4) | 15% by Week 12 |
| Carbon per inference request | TBD (Week 4) | 10% by Week 12 |

---

## 8. Technical Risks & Mitigations

### 8.1 Integration Risks

**Risk:** CodeCarbon overhead impacts training performance  
**Likelihood:** Medium | **Impact:** High  
**Mitigation:**
- Implement sampling mode (measure every Nth iteration)
- Provide configuration to disable in latency-critical scenarios
- Benchmark overhead across different hardware configurations

**Risk:** Carbon Aware SDK data source unavailability  
**Likelihood:** Medium | **Impact:** Medium  
**Mitigation:**
- Implement multiple data source fallbacks (WattTime → ElectricityMap → static averages)
- Cache historical data locally
- Graceful degradation to estimation mode

**Risk:** Kubernetes scheduler conflicts  
**Likelihood:** Low | **Impact:** High  
**Mitigation:**
- Use scheduler extender pattern (non-intrusive)
- Implement feature flags for gradual rollout
- Maintain fallback to standard scheduling

### 8.2 Data Quality Risks

**Risk:** Inaccurate grid carbon intensity data  
**Likelihood:** Medium | **Impact:** Medium  
**Mitigation:**
- Validate data sources against multiple providers
- Implement anomaly detection for suspicious values
- Document data quality limitations in reports

**Risk:** Incomplete emissions tracking (GPU vs CPU)  
**Likelihood:** Medium | **Impact:** Medium  
**Mitigation:**
- Leverage CodeCarbon's built-in hardware detection
- Supplement with NVIDIA DCGM for GPU-specific metrics
- Clear documentation of measurement boundaries

### 8.3 Adoption Risks

**Risk:** Developer resistance to instrumentation  
**Likelihood:** Medium | **Impact:** High  
**Mitigation:**
- Minimize code changes (decorator pattern)
- Provide clear value proposition (cost savings)
- Gamification (leaderboards, badges)
- Executive sponsorship and mandate

**Risk:** Perceived job execution delays  
**Likelihood:** High | **Impact:** Medium  
**Mitigation:**
- Make carbon-aware scheduling opt-in initially
- Provide flexibility parameters (max delay tolerance)
- Demonstrate time-to-result is maintained through off-peak scheduling

---

## 9. Dependencies & Assumptions

### 9.1 External Dependencies
- **WattTime API** or **ElectricityMap API** subscription for grid intensity data
- Kubernetes cluster (v1.27+) with resource quotas configured
- InfluxDB or TimescaleDB license (for production scale)
- Grafana Enterprise license (optional, for SSO and advanced features)

### 9.2 Internal Dependencies
- Enterprise Architecture approval for new infrastructure components
- Security team approval for external API integrations
- Cloud FinOps team collaboration for cost/carbon correlation
- AI Platform team collaboration for integration points

### 9.3 Assumptions
- Target workloads are instrumented with CodeCarbon (95% coverage achievable)
- Grid carbon intensity data available for all datacenter regions
- Developers have Python 3.9+ environments
- Kubernetes is primary orchestration platform (future: Slurm, Azure ML)
- Network connectivity to Carbon Aware SDK from all compute environments
- At least 30% of training workloads are deferrable by 4-12 hours

---

## 10. Budget & Resources

### 10.1 Infrastructure Costs (Annual, Estimated)

| Component | Cost | Notes |
|-----------|------|-------|
| WattTime API | $5,000 | Pro tier for enterprise |
| InfluxDB Cloud | $12,000 | 90-day retention, high cardinality |
| Kubernetes Resources | $8,000 | 3 nodes, 16 vCPU, 64GB RAM |
| Object Storage | $1,200 | Long-term archive |
| **Total Infrastructure** | **$26,200** | |

### 10.2 Human Resources (POC Phase)

| Role | Allocation | Duration |
|------|-----------|----------|
| Enterprise Architect | 50% | 12 weeks |
| DevOps Engineer | 75% | 12 weeks |
| Backend Developer | 100% | 8 weeks |
| Frontend Developer | 50% | 4 weeks |
| ML Engineer (Integration) | 25% | 12 weeks |
| Product Manager | 25% | 12 weeks |

### 10.3 Third-Party Software

| Software | License Type | Cost |
|----------|-------------|------|
| CodeCarbon | Open Source (MIT) | $0 |
| Carbon Aware SDK | Open Source (MIT) | $0 |
| Grafana Enterprise | Optional | $0 (POC), $15k (prod) |

---

## 11. Post-POC Roadmap

### 11.1 Production Rollout (Q2 2026)
- Scale to 100% of AI/ML workloads enterprise-wide
- Multi-tenant architecture for business units
- Advanced carbon optimization (model compression, quantization)
- Integration with Scope 3 emissions tracking

### 11.2 Advanced Features (Q3-Q4 2026)
- Reinforcement learning-based scheduler optimization
- Carbon cost allocation and chargeback
- Automated model carbon profiling
- Integration with sustainability reporting platforms (Watershed, Persefoni)

### 11.3 Ecosystem Expansion
- Open-source contributions to CodeCarbon and Carbon Aware SDK
- Industry benchmarking partnerships
- Green Software Foundation collaboration
- Customer-facing carbon transparency (API carbon labels)

---

## 12. Stakeholder Sign-off

| Role | Name | Approval Date |
|------|------|---------------|
| VP Engineering | [Name] | |
| Head of Sustainability | [Name] | |
| CTO | [Name] | |
| Enterprise Architect | [Name] | |
| Head of AI/ML | [Name] | |

---

## 13. Appendices

### Appendix A: CodeCarbon Configuration Example
```python
from codecarbon import EmissionsTracker
import torch

# Initialize tracker with enterprise config
tracker = EmissionsTracker(
    project_name="vision-model-training",
    measure_power_secs=30,
    save_to_api=True,
    api_endpoint="https://carbon-api.company.com",
    api_key=os.getenv("CARBON_API_KEY"),
    output_dir="./emissions",
    log_level="info",
    country_iso_code="USA",
    region="us-east-1"
)

tracker.start()

# Training loop
model = VisionTransformer()
for epoch in range(epochs):
    train_one_epoch(model, dataloader)
    
emissions = tracker.stop()
print(f"Total emissions: {emissions:.4f} kg CO2eq")
```

### Appendix B: Carbon Aware SDK API Example
```bash
# Get current carbon intensity for Azure East US
curl -X GET "https://carbon-sdk.company.com/emissions/current/eastus" \
  -H "Authorization: Bearer $TOKEN"

# Response:
{
  "location": "eastus",
  "timestamp": "2025-12-18T14:30:00Z",
  "intensity": 425.3,
  "unit": "gCO2eq/kWh",
  "source": "watttime",
  "rating": "moderate"
}

# Get best execution time for 4-hour job in next 48 hours
curl -X GET "https://carbon-sdk.company.com/emissions/best-time/eastus?duration=4h&window=48h" \
  -H "Authorization: Bearer $TOKEN"

# Response:
{
  "optimal_start": "2025-12-19T03:00:00Z",
  "optimal_end": "2025-12-19T07:00:00Z",
  "avg_intensity": 312.7,
  "potential_savings": "18.4%",
  "confidence": 0.87
}
```

### Appendix C: Glossary
- **Carbon Intensity**: Grams of CO2 equivalent emitted per kilowatt-hour (gCO2eq/kWh)
- **Grid Intensity**: Real-time carbon intensity of the electrical grid in a specific region
- **Scope 2 Emissions**: Indirect emissions from purchased electricity
- **Carbon Budget**: Maximum allowable carbon emissions for a project or time period
- **Deferrable Workload**: Job that can be delayed without impacting business outcomes
- **Carbon-Aware Scheduling**: Scheduling jobs during periods of low grid carbon intensity

### Appendix D: Reference Architecture Diagram
[Detailed Kubernetes architecture diagram would be included here]

### Appendix E: Data Schema Documentation
[Complete database schema definitions would be included here]

---

**Document End**