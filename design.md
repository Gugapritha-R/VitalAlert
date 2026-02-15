# System Design Document

## VitalAlert: Federated Public Health Early Warning Network (FPHEWN)

**Version:** 1.0  
**Date:** February 15, 2026  
**Status:** Design Specification

---

## Document Control

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2026-02-15 | VitalAlert Team | Initial System Design Document |

---

## 1. High-Level Architecture

### 1.1 System Overview

VitalAlert implements a three-tier distributed architecture designed for privacy-preserving early disease outbreak detection. The system operates on the principle of "data stays local, intelligence goes global" through federated learning.

### 1.2 Architectural Layers

#### 1.2.1 Edge Layer (Local Health Node)

The Edge Layer consists of low-cost computing devices deployed at district health centers and rural clinics. Each Local Health Node (LHN) operates semi-autonomously with the following capabilities:

**Hardware Profile:**
- Raspberry Pi 4 (4GB RAM, quad-core ARM processor) or equivalent x86 device
- 64GB SD card or SSD storage
- Network interface (Ethernet/WiFi/4G modem)
- UPS battery backup (4-6 hours runtime)

**Software Stack:**
- Ubuntu Server 22.04 LTS (ARM64 or x86_64)
- Python 3.10+ runtime environment
- TensorFlow Lite or PyTorch Mobile for inference
- SQLite for local data storage
- Nginx for local web interface
- systemd for service management

**Core Responsibilities:**
- Collect anonymized symptom data via web form or API
- Aggregate individual records into hourly statistical summaries
- Perform local anomaly detection using cached ML models
- Compute model gradients for federated learning
- Apply differential privacy noise to gradients
- Encrypt and transmit model updates to cloud
- Receive and validate updated global models
- Generate local alerts for district health officers
- Maintain offline operation capability (24-48 hours)

#### 1.2.2 Federated Aggregation Layer (AWS Cloud)

The Aggregation Layer provides centralized coordination while preserving privacy through secure aggregation protocols.

**Infrastructure:**
- Multi-region AWS deployment (primary + DR region)
- VPC with private subnets for sensitive operations
- Auto-scaling compute resources
- Managed services for reliability

**Core Responsibilities:**
- Receive encrypted model updates from all active nodes
- Perform secure aggregation of gradients
- Compute global model updates using FedAvg algorithm
- Apply additional differential privacy noise
- Validate model quality and detect poisoning attempts
- Distribute updated models to all nodes
- Aggregate anonymized statistics for regional analysis
- Detect spatial and temporal anomaly patterns
- Generate regional alerts
- Monitor node health and system performance
- Maintain audit logs and compliance records

#### 1.2.3 Public Health Dashboard Layer

The Dashboard Layer provides web-based interfaces for public health officials to monitor alerts and analyze trends.

**Technology Stack:**
- React 18+ for frontend UI
- TypeScript for type safety
- D3.js and Mapbox GL for visualizations
- Material-UI component library
- Node.js backend for API gateway
- JWT-based authentication
- WebSocket for real-time updates

**Core Responsibilities:**
- Display real-time alerts with severity indicators
- Provide interactive geographic visualizations
- Show time-series trend analysis
- Support drill-down from national to district level
- Manage user authentication and authorization
- Generate exportable reports
- Configure alert thresholds and notification rules
- Track alert acknowledgment and response

#### 1.2.4 Security & Privacy Layer

The Security Layer is cross-cutting, implementing privacy and security controls across all tiers.

**Privacy Mechanisms:**
- Differential privacy (DP-SGD) with ε ≤ 1.5 total budget
- Secure multi-party computation for aggregation
- K-anonymity (k ≥ 5) for released data
- Data minimization and early deletion

**Security Controls:**
- AES-256-GCM encryption at rest
- TLS 1.3 for all network communication
- Mutual TLS authentication between nodes and cloud
- AWS KMS for key management
- Role-based access control (RBAC)
- Multi-factor authentication (MFA)
- Comprehensive audit logging
- Intrusion detection systems

### 1.3 Layer Interaction Flow

**Data Collection Flow:**
1. Clinic staff enters patient symptoms into LHN web form
2. LHN validates and stores data locally in encrypted SQLite database
3. LHN aggregates individual records into hourly statistical bins
4. Raw individual records are deleted after 24 hours
5. Aggregated statistics remain on LHN for 90 days

**Federated Learning Flow:**
1. Aggregation Layer initiates training round (every 24 hours)
2. LHNs compute gradients using local aggregated data
3. LHNs apply DP noise (ε = 1.0) and encrypt gradients
4. LHNs transmit encrypted gradients via TLS to cloud
5. Aggregation Layer performs secure aggregation
6. Cloud applies additional DP noise (ε = 0.5) and computes global model
7. Cloud signs model and distributes to all LHNs
8. LHNs validate signature and apply model update

**Anomaly Detection Flow:**
1. LHN performs local anomaly detection every hour
2. If local anomaly detected (>2.5 SD), alert district officer
3. LHN transmits anonymized statistics to cloud
4. Cloud aggregates statistics across multiple nodes
5. Cloud detects spatial clusters and temporal trends
6. If regional pattern detected, generate regional alert
7. Dashboard displays alert with geographic visualization
8. Email/SMS notifications sent to relevant officials

**Dashboard Interaction Flow:**
1. User authenticates via OAuth 2.0 with MFA
2. Dashboard queries Aggregation Layer API for alert data
3. API enforces role-based geographic access restrictions
4. Dashboard renders interactive visualizations
5. User actions (acknowledge alert, export report) logged for audit
6. WebSocket connection provides real-time alert updates


---

## 2. Component-Level Design

### 2.1 Local Health Node (LHN) Components

#### 2.1.1 Data Collection Module

**Responsibilities:**
- Provide web-based data entry interface
- Expose REST API for clinic system integration
- Validate data completeness and consistency
- Store validated records in local database

**Internal Components:**
- **Web Form Service:** Flask/FastAPI application serving HTML form
- **API Endpoint:** RESTful API accepting JSON payloads
- **Validation Engine:** Schema validation using Pydantic models
- **Local Database:** SQLite with encrypted storage (SQLCipher)

**Data Flow:**
1. Clinic staff accesses web form at `http://localhost:8080/entry`
2. Form collects: symptom categories, age group, visit type, timestamp
3. JavaScript validates required fields before submission
4. POST request to `/api/v1/data/submit` with JSON payload
5. Validation engine checks schema compliance
6. Record inserted into `raw_encounters` table with UTC timestamp
7. Success response returned to user

**Failure Handling:**
- Invalid data: Return 400 error with specific field errors
- Database unavailable: Queue submission in memory, retry every 30 seconds
- Disk full: Alert administrator, prevent new submissions until resolved

#### 2.1.2 Data Aggregation Module

**Responsibilities:**
- Aggregate individual records into hourly statistical summaries
- Compute symptom prevalence rates by age group
- Delete raw records after aggregation
- Maintain 90-day rolling window of aggregated data

**Internal Components:**
- **Aggregation Scheduler:** Cron job running every hour
- **Statistical Processor:** Computes counts, rates, distributions
- **Data Retention Manager:** Deletes old data per policy

**Data Flow:**
1. Scheduler triggers aggregation at minute 5 of each hour
2. Processor queries `raw_encounters` for previous hour
3. Computes statistics: symptom counts by category, age group distributions
4. Inserts summary into `hourly_aggregates` table
5. Deletes processed raw records from `raw_encounters`
6. Retention manager removes aggregates older than 90 days

**Failure Handling:**
- Aggregation failure: Retry up to 3 times with exponential backoff
- Partial data: Log warning, aggregate available data
- Deletion failure: Log error, retry in next cycle (prevents data accumulation)

#### 2.1.3 Local Anomaly Detection Module

**Responsibilities:**
- Load and maintain current anomaly detection models
- Compute anomaly scores for recent data
- Generate local alerts when thresholds exceeded
- Adapt to seasonal patterns

**Internal Components:**
- **Model Manager:** Loads TensorFlow Lite models from disk
- **Baseline Tracker:** Maintains rolling statistics for comparison
- **Anomaly Detector:** Ensemble of 3 algorithms (Isolation Forest, Autoencoder, Statistical Process Control)
- **Alert Generator:** Creates and stores local alerts

**Data Flow:**
1. Detector runs every hour after aggregation completes
2. Loads last 24 hours of aggregated data
3. Computes features: symptom rates, age distributions, temporal patterns
4. Each algorithm computes anomaly score (0-1 scale)
5. Ensemble combines scores using weighted average
6. If score > 0.75 (2.5 SD threshold), generate alert
7. Alert stored in `local_alerts` table
8. Notification sent to district officer via email

**Failure Handling:**
- Model load failure: Use fallback statistical baseline model
- Computation error: Log error, skip detection cycle, alert admin if persistent
- Alert delivery failure: Queue alert, retry every 15 minutes

#### 2.1.4 Federated Learning Client Module

**Responsibilities:**
- Compute local model gradients
- Apply differential privacy noise
- Encrypt gradients for transmission
- Receive and validate global model updates

**Internal Components:**
- **Gradient Computation Engine:** PyTorch-based training loop
- **DP Noise Generator:** Gaussian mechanism for gradient perturbation
- **Encryption Service:** AES-256-GCM encryption with node-specific key
- **Model Update Handler:** Validates and applies received models

**Data Flow:**
1. Cloud sends training initiation message
2. Client loads current model and last 7 days of aggregated data
3. Performs local training for 5 epochs
4. Computes gradients for each model parameter
5. Clips gradients to L2 norm ≤ 1.0 (sensitivity bounding)
6. Adds Gaussian noise: N(0, σ²) where σ = 1.0 * Δ / ε
7. Encrypts noisy gradients with AES-256-GCM
8. Transmits encrypted payload to cloud via HTTPS
9. Receives updated global model
10. Validates cryptographic signature using cloud's public key
11. Applies model update if signature valid

**Failure Handling:**
- Training failure: Log error, skip this round, participate in next round
- Encryption failure: Abort transmission, alert administrator
- Signature validation failure: Reject model, retain current version, alert admin
- Network failure: Queue update, retry when connectivity restored

#### 2.1.5 Offline Operation Module

**Responsibilities:**
- Detect connectivity loss
- Queue model updates for later transmission
- Continue local operations during outages
- Synchronize when connectivity restored

**Internal Components:**
- **Connectivity Monitor:** Periodic health checks to cloud endpoint
- **Update Queue:** Persistent queue for pending transmissions
- **Sync Manager:** Handles catch-up synchronization

**Data Flow:**
1. Monitor pings cloud health endpoint every 5 minutes
2. If 3 consecutive failures, mark node as offline
3. Continue data collection and local processing
4. Queue model updates in `pending_uploads` table
5. When connectivity restored, authenticate with cloud
6. Upload queued updates in chronological order
7. Download missed global model versions
8. Resume normal operation

**Failure Handling:**
- Queue full (7 days): Drop oldest updates, log warning
- Sync failure: Retry with exponential backoff up to 24 hours
- Version conflict: Request full model resync from cloud

### 2.2 Federated Aggregation Layer Components

#### 2.2.1 Model Aggregation Service

**Responsibilities:**
- Orchestrate federated training rounds
- Collect encrypted gradients from nodes
- Perform secure aggregation
- Compute global model updates

**Internal Components:**
- **Training Coordinator:** Manages training round lifecycle
- **Gradient Collector:** Receives and stores encrypted gradients
- **Secure Aggregation Engine:** Implements secure averaging protocol
- **Model Update Computer:** Applies FedAvg algorithm

**Data Flow:**
1. Coordinator initiates training round every 24 hours
2. Sends training request to all registered nodes via SQS
3. Nodes respond with encrypted gradients within 6-hour window
4. Collector stores gradients in S3 bucket (encrypted at rest)
5. After collection window, aggregation engine processes gradients
6. Decrypts gradients using AWS KMS
7. Validates gradient shapes and ranges (outlier detection)
8. Computes weighted average: w_global = Σ(n_i * w_i) / Σ(n_i)
9. Applies additional DP noise (ε = 0.5)
10. Updates global model parameters
11. Validates model on held-out validation set
12. If performance acceptable, signs model and publishes

**Failure Handling:**
- Insufficient participation (<100 nodes): Extend collection window by 6 hours
- Outlier gradients detected: Exclude suspicious contributions, log for investigation
- Model performance degradation: Rollback to previous version, alert data scientists
- Aggregation computation failure: Retry with reduced batch, escalate if persistent

#### 2.2.2 Regional Anomaly Detection Service

**Responsibilities:**
- Aggregate anonymized statistics across nodes
- Detect spatial clusters of anomalies
- Identify temporal trends
- Generate regional alerts

**Internal Components:**
- **Statistics Aggregator:** Combines node-level statistics
- **Spatial Cluster Detector:** Identifies geographic patterns using DBSCAN
- **Temporal Trend Analyzer:** Detects increasing/decreasing patterns
- **Alert Classification Engine:** Assigns severity levels

**Data Flow:**
1. Nodes transmit hourly aggregated statistics to cloud
2. Aggregator stores statistics in DynamoDB with geographic index
3. Every hour, cluster detector queries last 24 hours of data
4. Applies DBSCAN algorithm to identify spatial clusters (ε = 50km, minPts = 3)
5. Trend analyzer computes 7-day moving averages
6. Detects significant increases (>30% week-over-week)
7. Classification engine combines spatial and temporal signals
8. Assigns severity: Low (<2 nodes), Medium (2-4 nodes), High (5-9 nodes), Critical (10+ nodes)
9. Generates alert record in `regional_alerts` table
10. Publishes alert to SNS topic for notification distribution

**Failure Handling:**
- Missing data from nodes: Interpolate using neighboring nodes, flag data quality issue
- Cluster detection failure: Fall back to simple threshold-based detection
- False positive spike: Implement alert suppression for 6 hours, adjust thresholds

#### 2.2.3 Node Management Service

**Responsibilities:**
- Register and authenticate nodes
- Monitor node health and connectivity
- Track node participation in training rounds
- Manage node credentials and certificates

**Internal Components:**
- **Registration Handler:** Onboards new nodes
- **Health Monitor:** Tracks node status
- **Certificate Authority:** Issues and renews TLS certificates
- **Participation Tracker:** Records training round participation

**Data Flow:**
1. New node sends registration request with public key
2. Admin approves registration via dashboard
3. Service generates unique node ID and TLS certificate
4. Issues AES encryption key via secure channel
5. Stores node metadata in DynamoDB
6. Health monitor expects heartbeat every 15 minutes
7. If heartbeat missed, marks node as "unresponsive"
8. After 48 hours, sends alert to administrator
9. Tracks participation in training rounds
10. Computes participation rate for each node

**Failure Handling:**
- Registration failure: Manual intervention by administrator
- Certificate expiration: Auto-renew 30 days before expiry
- Prolonged unresponsiveness: Exclude from training rounds, investigate

#### 2.2.4 API Gateway Service

**Responsibilities:**
- Expose REST APIs for nodes and dashboard
- Authenticate and authorize requests
- Rate limiting and DDoS protection
- Request/response logging

**Internal Components:**
- **AWS API Gateway:** Managed API endpoint
- **Lambda Authorizer:** Custom authentication logic
- **Rate Limiter:** Token bucket algorithm
- **CloudWatch Logger:** Request/response logging

**Data Flow:**
1. Client sends HTTPS request to API Gateway endpoint
2. Gateway invokes Lambda authorizer with request headers
3. Authorizer validates JWT token or API key
4. Checks user/node permissions for requested resource
5. If authorized, forwards request to backend Lambda function
6. Rate limiter checks request count (1000/hour per client)
7. Backend Lambda processes request, queries DynamoDB/S3
8. Response returned through API Gateway
9. Request logged to CloudWatch with sanitized parameters

**Failure Handling:**
- Authentication failure: Return 401 Unauthorized
- Authorization failure: Return 403 Forbidden
- Rate limit exceeded: Return 429 Too Many Requests with Retry-After header
- Backend failure: Return 503 Service Unavailable, trigger auto-scaling

### 2.3 Public Health Dashboard Components

#### 2.3.1 Alert Dashboard Component

**Responsibilities:**
- Display active alerts in real-time
- Filter and sort alerts by criteria
- Show alert details and context
- Support alert acknowledgment

**Internal Components:**
- **Alert List View:** React component with Material-UI DataGrid
- **Alert Detail Panel:** Expandable panel with full alert information
- **Filter Controls:** Multi-select dropdowns for region, severity, time
- **WebSocket Client:** Real-time alert updates

**Data Flow:**
1. Component mounts, establishes WebSocket connection
2. Fetches initial alert list via GET /api/v1/alerts
3. Renders alerts in sortable, filterable table
4. User clicks alert row to expand detail panel
5. Detail panel shows: affected regions, symptom patterns, confidence score, timeline
6. User clicks "Acknowledge" button
7. Sends POST /api/v1/alerts/{id}/acknowledge
8. Updates alert status locally and in backend
9. WebSocket receives new alert, prepends to list with animation

**Failure Handling:**
- API failure: Show cached data with "Offline" indicator
- WebSocket disconnect: Attempt reconnect with exponential backoff
- Acknowledgment failure: Retry up to 3 times, show error message

#### 2.3.2 Geographic Visualization Component

**Responsibilities:**
- Display interactive map with health data overlay
- Show spatial clusters and hotspots
- Support zoom and pan interactions
- Provide drill-down to district level

**Internal Components:**
- **Mapbox GL Map:** Base map with custom styling
- **Choropleth Layer:** Color-coded regions by anomaly score
- **Cluster Markers:** Circles indicating outbreak clusters
- **Tooltip:** Hover information for regions

**Data Flow:**
1. Component fetches geographic boundaries (GeoJSON) from S3
2. Fetches current anomaly scores via GET /api/v1/analytics/regions
3. Joins scores with geographic features
4. Renders choropleth layer with color scale (green → yellow → red)
5. Adds cluster markers for active alerts
6. User hovers over region, tooltip shows: region name, anomaly score, trend
7. User clicks region, drills down to district-level view
8. Fetches district data and re-renders map

**Failure Handling:**
- Map load failure: Show fallback table view
- Data fetch failure: Show last cached data with timestamp
- Performance issues: Implement clustering for dense markers

#### 2.3.3 Trend Analysis Component

**Responsibilities:**
- Display time-series charts of symptom prevalence
- Show historical comparisons
- Support multiple symptom categories
- Enable date range selection

**Internal Components:**
- **Line Chart:** D3.js multi-series line chart
- **Date Range Picker:** Calendar widget for time selection
- **Symptom Selector:** Checkbox group for symptom categories
- **Export Button:** Download chart data as CSV

**Data Flow:**
1. Component fetches default 30-day trend data
2. Renders line chart with symptom categories as separate series
3. User selects date range (e.g., last 90 days)
4. Fetches updated data via GET /api/v1/analytics/trends?start=X&end=Y
5. Re-renders chart with new data
6. User hovers over data point, shows exact value and date
7. User clicks export, generates CSV and triggers download

**Failure Handling:**
- Data fetch failure: Show error message, retain previous chart
- Large date range: Aggregate data to daily instead of hourly
- No data available: Show "No data for selected period" message

#### 2.3.4 User Management Component

**Responsibilities:**
- Manage user accounts and roles
- Configure access permissions
- Track user activity
- Support MFA enrollment

**Internal Components:**
- **User List:** Table of all user accounts
- **User Form:** Create/edit user details
- **Role Assignment:** Dropdown for role selection
- **MFA Setup:** QR code for authenticator app

**Data Flow:**
1. Admin navigates to user management page
2. Fetches user list via GET /api/v1/admin/users
3. Renders table with username, role, status, last login
4. Admin clicks "Add User" button
5. Form modal opens with fields: email, name, role, regions
6. Admin submits form, sends POST /api/v1/admin/users
7. Backend creates user in Cognito, sends invitation email
8. User logs in, prompted to set up MFA
9. Scans QR code with authenticator app
10. Enters verification code to complete setup

**Failure Handling:**
- User creation failure: Show error message with details
- MFA setup failure: Provide manual entry option
- Permission denied: Redirect to dashboard with error message


---

## 3. Federated Learning Workflow

### 3.1 Workflow Overview

The federated learning workflow implements privacy-preserving collaborative model training across distributed health nodes. The workflow operates on a 24-hour cycle with the following phases:

### 3.2 Phase 1: Local Training

**Step 1: Training Initiation**
- Aggregation Layer publishes training round message to SQS queue at 00:00 UTC
- Message contains: round_id, model_version, training_config (learning_rate, epochs, batch_size)
- Each LHN polls SQS queue every 5 minutes
- LHN receives message and validates round_id is newer than last participated round

**Step 2: Data Preparation**
- LHN queries `hourly_aggregates` table for last 7 days
- Filters out incomplete hours (data quality check)
- Constructs feature vectors: [symptom_counts, age_distributions, temporal_features]
- Normalizes features using stored mean/std statistics
- Creates training dataset with 80/20 train/validation split

**Step 3: Local Model Training**
- Loads current global model from disk (PyTorch .pt file)
- Initializes optimizer (SGD with momentum=0.9, lr=0.01)
- Trains for 5 epochs on local data
- Computes loss using binary cross-entropy (anomaly detection task)
- Performs gradient descent to minimize local loss
- Validates on local validation set after each epoch
- Stores final model parameters in memory

**Step 4: Gradient Computation**
- Computes difference between updated local model and original global model
- Gradient for parameter θ: Δθ = θ_local - θ_global
- Flattens all gradients into single vector
- Computes L2 norm of gradient vector: ||Δθ||₂

### 3.3 Phase 2: Model Encryption

**Step 5: Gradient Clipping**
- Clips gradient vector to maximum L2 norm of 1.0 (sensitivity bounding)
- If ||Δθ||₂ > 1.0: Δθ_clipped = Δθ / ||Δθ||₂
- This ensures bounded sensitivity for differential privacy

**Step 6: Differential Privacy Noise Addition**
- Computes noise scale: σ = (C * √(2 * ln(1.25/δ))) / ε
  - C = 1.0 (clipping threshold)
  - ε = 1.0 (local privacy budget)
  - δ = 10⁻⁵ (privacy parameter)
- Generates Gaussian noise: η ~ N(0, σ²I) for each gradient component
- Adds noise to clipped gradients: Δθ_private = Δθ_clipped + η
- This provides (ε, δ)-differential privacy guarantee

**Step 7: Gradient Encryption**
- Generates random 256-bit AES-GCM key for this transmission
- Encrypts noisy gradients using AES-256-GCM
- Generates 96-bit random nonce (initialization vector)
- Computes authentication tag for integrity verification
- Encrypts AES key using node's RSA public key (2048-bit)
- Packages encrypted payload: {encrypted_gradients, nonce, auth_tag, encrypted_key}

### 3.4 Phase 3: Secure Upload

**Step 8: Payload Preparation**
- Constructs JSON payload:
  ```json
  {
    "node_id": "node_12345",
    "round_id": "round_20260215_001",
    "model_version": "v2.3.4",
    "encrypted_data": "<base64_encoded_encrypted_gradients>",
    "nonce": "<base64_encoded_nonce>",
    "auth_tag": "<base64_encoded_tag>",
    "encrypted_key": "<base64_encoded_encrypted_aes_key>",
    "metadata": {
      "num_samples": 1250,
      "training_loss": 0.234,
      "validation_loss": 0.267
    },
    "timestamp": "2026-02-15T03:45:22Z"
  }
  ```
- Computes SHA-256 hash of payload for integrity check
- Signs hash using node's private key (RSA signature)

**Step 9: HTTPS Transmission**
- Establishes TLS 1.3 connection to API Gateway endpoint
- Presents client certificate for mutual TLS authentication
- Sends POST request to `/api/v1/federated/gradients`
- Includes JWT token in Authorization header
- Transmits encrypted payload (typically 5-10 MB)
- Receives acknowledgment with upload_id

**Step 10: Upload Verification**
- Polls status endpoint: GET `/api/v1/federated/gradients/{upload_id}/status`
- Waits for status: "received" → "validated" → "accepted"
- If status "rejected", logs reason and alerts administrator
- If status "accepted", marks round as completed locally
- Stores upload_id for audit trail

### 3.5 Phase 4: Cloud Aggregation

**Step 11: Gradient Collection**
- Aggregation service monitors S3 bucket for new gradient uploads
- Lambda function triggered on each new object
- Decrypts AES key using node's private key (stored in KMS)
- Decrypts gradient payload using AES key
- Verifies authentication tag for integrity
- Validates gradient shape matches model architecture
- Stores decrypted gradients in memory (not persisted)

**Step 12: Outlier Detection**
- After 6-hour collection window, analyzes all received gradients
- Computes median gradient for each parameter across all nodes
- Identifies outliers using MAD (Median Absolute Deviation)
- Outlier threshold: |Δθ_i - median(Δθ)| > 3 * MAD
- Flags suspicious gradients for review
- Excludes outliers from aggregation (Byzantine-robust)

**Step 13: Secure Aggregation**
- Implements FederatedAveraging (FedAvg) algorithm
- Computes weighted average of gradients:
  - Weight for node i: w_i = n_i / Σn_j (proportional to local dataset size)
  - Aggregated gradient: Δθ_global = Σ(w_i * Δθ_i)
- Applies additional DP noise at server level (ε = 0.5)
- Server noise: η_server ~ N(0, σ_server²I)
- Final gradient: Δθ_final = Δθ_global + η_server
- Total privacy budget: ε_total = ε_local + ε_server = 1.5

### 3.6 Phase 5: Global Model Update

**Step 14: Model Parameter Update**
- Loads current global model parameters: θ_global_old
- Applies aggregated gradient: θ_global_new = θ_global_old + α * Δθ_final
  - α = 0.1 (server learning rate, conservative for stability)
- Validates updated model:
  - Checks for NaN or Inf values
  - Ensures parameter ranges are reasonable
  - Computes model size (should be consistent)

**Step 15: Model Validation**
- Loads held-out validation dataset (synthetic data from multiple regions)
- Performs inference with updated model
- Computes performance metrics:
  - AUROC (target: ≥ 0.85)
  - Recall (target: ≥ 0.80)
  - Precision (target: ≥ 0.60)
  - F1 Score
- Compares with previous model version
- If performance degrades >10%, triggers rollback procedure

**Step 16: Model Signing**
- Serializes model to binary format (PyTorch .pt)
- Computes SHA-256 hash of model file
- Signs hash using server's private key (RSA 4096-bit)
- Creates model metadata:
  ```json
  {
    "model_version": "v2.3.5",
    "round_id": "round_20260215_001",
    "timestamp": "2026-02-15T10:30:00Z",
    "performance_metrics": {
      "auroc": 0.87,
      "recall": 0.82,
      "precision": 0.64
    },
    "participating_nodes": 156,
    "signature": "<base64_encoded_signature>",
    "sha256_hash": "<hex_encoded_hash>"
  }
  ```
- Stores model and metadata in S3 versioned bucket

### 3.7 Phase 6: Redistribution Cycle

**Step 17: Model Publication**
- Publishes model availability message to SNS topic
- Message contains: model_version, download_url, signature, hash
- All subscribed LHNs receive notification via SQS
- Model also available via polling: GET `/api/v1/models/current`

**Step 18: Model Download**
- LHN receives notification or polls for new model
- Checks if model_version is newer than current version
- Downloads model file from S3 via signed URL (expires in 1 hour)
- Downloads model metadata and signature
- Verifies file integrity using SHA-256 hash
- Verifies signature using server's public key (pre-installed on node)

**Step 19: Model Application**
- If signature valid, backs up current model to `models/backup/`
- Replaces current model with new version
- Updates model version in local configuration
- Restarts anomaly detection service to load new model
- Performs test inference on sample data to verify functionality
- Logs model update event with timestamp and version

**Step 20: Cycle Completion**
- LHN reports successful update to cloud: POST `/api/v1/nodes/{id}/model-status`
- Cloud tracks model adoption rate across all nodes
- After 90% adoption, marks round as complete
- Initiates next training round after 24 hours from previous round start
- Cycle repeats continuously for ongoing model improvement

### 3.8 Emergency Retraining Trigger

**Drift-Triggered Retraining:**
- If drift detection service identifies significant concept drift (accuracy drop >10%)
- Immediately initiates emergency training round (bypasses 24-hour schedule)
- Uses shorter collection window (3 hours instead of 6 hours)
- Prioritizes nodes in affected regions for gradient collection
- Follows same workflow but with expedited timeline

**Performance Monitoring:**
- Continuous monitoring of model performance across all nodes
- If multiple nodes report degraded performance, triggers investigation
- Data scientists review model behavior and may adjust training parameters
- Can pause automatic retraining if systematic issues detected

---

## 4. AWS Infrastructure Mapping

### 4.1 Compute Services

#### 4.1.1 Amazon EC2

**Usage:** Federated aggregation service, model training coordination

**Instance Configuration:**
- Instance Type: c6i.2xlarge (8 vCPU, 16 GB RAM, compute-optimized)
- Auto Scaling Group: 2-10 instances based on CPU utilization (target: 70%)
- Placement: Multi-AZ deployment for high availability
- AMI: Amazon Linux 2023 with Python 3.11, PyTorch 2.0

**Why EC2:**
- Requires sustained compute for gradient aggregation (not suitable for Lambda's 15-min limit)
- Needs consistent performance for cryptographic operations
- Requires stateful processing during aggregation window
- Cost-effective for continuous workload vs. serverless

**Security Configuration:**
- Deployed in private subnets (no direct internet access)
- Security group allows inbound only from API Gateway and ALB
- IMDSv2 enforced for instance metadata
- Systems Manager Session Manager for secure SSH alternative

#### 4.1.2 AWS Lambda

**Usage:** API request handlers, data processing, alert generation

**Function Configurations:**

**API Handler Functions:**
- Runtime: Python 3.11
- Memory: 512 MB
- Timeout: 30 seconds
- Concurrency: 100 reserved, 1000 burst
- Functions: `gradient-upload-handler`, `alert-query-handler`, `node-status-handler`

**Data Processing Functions:**
- Runtime: Python 3.11
- Memory: 2048 MB
- Timeout: 5 minutes
- Triggered by: S3 events, SQS messages, EventBridge schedules
- Functions: `statistics-aggregator`, `anomaly-detector`, `alert-generator`

**Why Lambda:**
- Event-driven architecture for API requests and data processing
- Automatic scaling for variable load
- Pay-per-use pricing for intermittent workloads
- No server management overhead
- Built-in fault tolerance and retry logic

**Optimization:**
- Use Lambda layers for shared dependencies (PyTorch, NumPy)
- Implement connection pooling for DynamoDB
- Use provisioned concurrency for latency-sensitive functions
- Enable X-Ray tracing for performance monitoring

### 4.2 Storage Services

#### 4.2.1 Amazon S3

**Usage:** Model storage, encrypted gradients, aggregated statistics, backups

**Bucket Structure:**

**vitalalert-models-{region}:**
- Purpose: Store global model versions
- Versioning: Enabled
- Encryption: SSE-KMS with customer-managed key
- Lifecycle: Retain all versions for 2 years, then archive to Glacier
- Access: Restricted to EC2 aggregation service and authenticated LHNs

**vitalalert-gradients-{region}:**
- Purpose: Temporary storage for encrypted gradients during collection window
- Encryption: SSE-KMS
- Lifecycle: Delete objects after 7 days
- Access: Write-only for LHNs, read-only for aggregation service
- Object Lock: Enabled to prevent tampering

**vitalalert-statistics-{region}:**
- Purpose: Anonymized aggregated statistics for long-term analysis
- Encryption: SSE-S3
- Lifecycle: Standard → Intelligent-Tiering after 30 days → Glacier after 1 year
- Access: Read-only for analytics service and dashboard
- Replication: Cross-region replication to DR region

**vitalalert-backups-{region}:**
- Purpose: System backups, configuration snapshots
- Encryption: SSE-KMS
- Lifecycle: Retain for 7 years per compliance requirements
- Access: Restricted to backup service and administrators

**Why S3:**
- Highly durable (99.999999999%) for critical model and data storage
- Scalable to petabytes without capacity planning
- Native encryption and access control integration
- Lifecycle policies for cost optimization
- Versioning for model history and rollback capability

#### 4.2.2 Amazon DynamoDB

**Usage:** Node metadata, alert records, user sessions, real-time statistics

**Table Designs:**

**nodes_table:**
- Partition Key: node_id (String)
- Attributes: node_name, region, district, status, last_heartbeat, model_version, public_key
- GSI: region-status-index (for querying nodes by region and status)
- Capacity: On-demand (variable load)
- Encryption: AWS-managed KMS key
- Point-in-time recovery: Enabled

**alerts_table:**
- Partition Key: alert_id (String)
- Sort Key: timestamp (Number)
- Attributes: severity, region, symptom_pattern, confidence_score, status, acknowledged_by
- GSI: region-timestamp-index, status-timestamp-index
- Capacity: On-demand
- TTL: Enabled on timestamp (delete after 2 years)
- Streams: Enabled for real-time dashboard updates

**users_table:**
- Partition Key: user_id (String)
- Attributes: email, name, role, regions_access, mfa_enabled, last_login
- Capacity: Provisioned (5 RCU, 2 WCU - low traffic)
- Encryption: Customer-managed KMS key

**statistics_cache:**
- Partition Key: region_id (String)
- Sort Key: hour_timestamp (Number)
- Attributes: symptom_counts, age_distributions, anomaly_score
- Capacity: On-demand
- TTL: Enabled (delete after 7 days, data archived to S3)

**Why DynamoDB:**
- Single-digit millisecond latency for real-time queries
- Automatic scaling for variable load
- Built-in replication for multi-region deployment
- DynamoDB Streams for real-time dashboard updates
- No server management or capacity planning
- Strong consistency option for critical reads

### 4.3 Machine Learning Services

#### 4.3.1 Amazon SageMaker

**Usage:** Model experimentation, hyperparameter tuning, batch inference (optional)

**Use Cases:**

**Model Development:**
- SageMaker Notebooks for data scientists to experiment with new models
- Instance Type: ml.p3.2xlarge (GPU) for training experiments
- Not used for production federated training (custom implementation on EC2)

**Hyperparameter Tuning:**
- SageMaker Hyperparameter Tuning Jobs for optimizing model parameters
- Bayesian optimization to find best learning rate, batch size, architecture
- Results inform federated learning configuration

**Batch Inference (Optional):**
- SageMaker Batch Transform for processing historical data
- Used for retrospective analysis and model validation
- Not in critical path for real-time detection

**Why SageMaker:**
- Managed Jupyter notebooks for data science workflows
- Built-in algorithms and frameworks (PyTorch, TensorFlow)
- Experiment tracking and model registry
- Not used for production federated learning due to custom privacy requirements

**Note:** Core federated learning runs on EC2 for full control over privacy mechanisms. SageMaker is supplementary for research and development.

### 4.4 Networking Services

#### 4.4.1 Amazon API Gateway

**Usage:** REST API endpoints for LHNs and dashboard

**Configuration:**
- Type: REST API (not HTTP API, need advanced features)
- Endpoint Type: Regional
- Authentication: Lambda authorizer (custom JWT validation)
- Throttling: 10,000 requests/second burst, 5,000 steady-state
- Caching: Enabled for GET requests (TTL: 60 seconds)
- Logging: Full request/response logging to CloudWatch

**API Resources:**
- `/api/v1/federated/gradients` - POST (gradient upload)
- `/api/v1/models/current` - GET (model download)
- `/api/v1/nodes/{id}/status` - GET/POST (node health)
- `/api/v1/alerts` - GET (alert list)
- `/api/v1/analytics/trends` - GET (trend data)

**Why API Gateway:**
- Managed service with automatic scaling
- Built-in DDoS protection and throttling
- Request/response transformation
- API key management and usage plans
- Integration with Lambda, CloudWatch, WAF
- Reduces load on backend services

#### 4.4.2 Amazon VPC

**Usage:** Network isolation for all AWS resources

**Architecture:**
- CIDR: 10.0.0.0/16
- Subnets:
  - Public subnets (10.0.1.0/24, 10.0.2.0/24): NAT Gateways, ALB
  - Private subnets (10.0.10.0/24, 10.0.11.0/24): EC2, Lambda
  - Data subnets (10.0.20.0/24, 10.0.21.0/24): DynamoDB VPC endpoints
- Availability Zones: Minimum 2 AZs for high availability
- NAT Gateways: One per AZ for outbound internet access from private subnets
- Internet Gateway: For public subnet internet access

**Security Groups:**
- `sg-api-gateway`: Allows HTTPS (443) from internet
- `sg-aggregation-service`: Allows traffic from API Gateway only
- `sg-lambda`: Allows outbound to DynamoDB, S3 endpoints
- `sg-alb`: Allows HTTPS from internet, forwards to EC2

**Network ACLs:**
- Default allow for intra-VPC traffic
- Deny rules for known malicious IP ranges

**Why VPC:**
- Network isolation for security
- Control over IP addressing and routing
- VPC endpoints for private access to S3, DynamoDB (no internet traversal)
- Supports compliance requirements (HIPAA)

### 4.5 Security Services

#### 4.5.1 AWS KMS

**Usage:** Encryption key management for data at rest and in transit

**Key Configuration:**

**Customer Master Keys (CMKs):**
- `vitalalert-s3-key`: Encrypts S3 buckets (models, gradients, statistics)
- `vitalalert-dynamodb-key`: Encrypts DynamoDB tables
- `vitalalert-node-keys`: Separate key per node for gradient encryption
- Key Policy: Restricts usage to specific IAM roles and services
- Key Rotation: Automatic annual rotation enabled
- Multi-region keys: For cross-region replication

**Key Usage Flow:**
1. LHN encrypts gradients with symmetric AES key
2. AES key encrypted with node's KMS key
3. Cloud decrypts AES key using KMS
4. Cloud decrypts gradients, processes, re-encrypts for storage

**Why KMS:**
- Centralized key management
- Hardware security modules (HSM) backed
- Audit trail of all key usage via CloudTrail
- Integration with all AWS services
- Automatic key rotation
- Compliance with FIPS 140-2 Level 3

#### 4.5.2 AWS IAM

**Usage:** Identity and access management for users, services, and nodes

**IAM Roles:**

**LHNRole:**
- Permissions: s3:PutObject (gradients bucket), dynamodb:PutItem (statistics), kms:Decrypt
- Trust Policy: Allows assumption by authenticated nodes (certificate-based)

**AggregationServiceRole:**
- Permissions: s3:GetObject (gradients), s3:PutObject (models), dynamodb:*, kms:Decrypt, kms:Encrypt
- Trust Policy: EC2 service

**LambdaExecutionRole:**
- Permissions: logs:CreateLogGroup, dynamodb:Query, s3:GetObject
- Trust Policy: Lambda service

**DashboardUserRole:**
- Permissions: dynamodb:Query (alerts, statistics), s3:GetObject (reports)
- Trust Policy: Cognito identity pool

**IAM Policies:**
- Principle of least privilege
- Explicit deny for sensitive operations
- Condition keys for IP restrictions, MFA requirements

**Why IAM:**
- Fine-grained access control
- Temporary credentials via role assumption
- Integration with all AWS services
- Audit trail via CloudTrail
- Supports federated identity (Cognito)

#### 4.5.3 AWS CloudTrail

**Usage:** Audit logging of all API calls and user actions

**Configuration:**
- Trail Name: vitalalert-audit-trail
- Log all management events and data events
- S3 bucket: vitalalert-audit-logs-{region}
- Log file encryption: SSE-KMS
- Log file validation: Enabled (detects tampering)
- CloudWatch Logs integration: Real-time monitoring
- Retention: 7 years per compliance requirements

**Monitored Events:**
- All KMS key usage
- S3 object access (gradients, models)
- DynamoDB table access
- IAM role assumptions
- API Gateway requests
- Lambda function invocations

**Why CloudTrail:**
- Comprehensive audit trail for compliance (HIPAA)
- Forensic analysis capability
- Real-time security monitoring
- Immutable log storage with validation

### 4.6 Monitoring Services

#### 4.6.1 Amazon CloudWatch

**Usage:** Metrics, logs, alarms, dashboards

**Metrics:**
- Custom Metrics:
  - `FederatedLearning/ParticipationRate`: % of nodes participating in training
  - `Anomaly/DetectionLatency`: Time from data collection to alert
  - `Model/PerformanceAUROC`: Model accuracy over time
  - `Node/OfflineCount`: Number of unresponsive nodes
- AWS Service Metrics: EC2 CPU, Lambda duration, API Gateway latency, DynamoDB throttles

**Log Groups:**
- `/aws/lambda/gradient-upload-handler`: Lambda function logs
- `/aws/ec2/aggregation-service`: EC2 application logs
- `/aws/apigateway/vitalalert-api`: API request logs
- Retention: 90 days for operational logs, 7 years for audit logs

**Alarms:**
- `HighAPIErrorRate`: Triggers if API 5xx errors > 1% for 5 minutes
- `LowNodeParticipation`: Triggers if participation < 70% in training round
- `ModelPerformanceDegradation`: Triggers if AUROC < 0.80
- `HighAnomalyDetectionLatency`: Triggers if latency > 30 minutes
- Actions: SNS notifications to operations team, auto-scaling triggers

**Dashboards:**
- Operations Dashboard: System health, API performance, node status
- ML Dashboard: Model performance, training metrics, drift indicators
- Security Dashboard: Failed authentication attempts, unusual access patterns

**Why CloudWatch:**
- Native integration with all AWS services
- Unified monitoring and logging platform
- Real-time alerting and automated responses
- Custom metrics for application-specific monitoring
- Log Insights for ad-hoc querying

### 4.7 Messaging Services

#### 4.7.1 Amazon SQS

**Usage:** Asynchronous communication between services

**Queues:**

**training-initiation-queue:**
- Type: Standard (order not critical)
- Message: Training round initiation for LHNs
- Visibility Timeout: 30 seconds
- Message Retention: 4 days
- Dead Letter Queue: training-dlq (after 3 failed deliveries)

**gradient-processing-queue:**
- Type: FIFO (preserve order for same node)
- Message: Gradient upload notifications
- Visibility Timeout: 5 minutes (processing time)
- Message Retention: 7 days

**alert-notification-queue:**
- Type: Standard
- Message: Alert notifications for distribution
- Visibility Timeout: 1 minute
- Dead Letter Queue: alert-dlq

**Why SQS:**
- Decouples services for resilience
- Automatic scaling and load leveling
- Built-in retry and dead letter queue
- No message loss (durable storage)
- Cost-effective for asynchronous workflows

#### 4.7.2 Amazon SNS

**Usage:** Fan-out notifications to multiple subscribers

**Topics:**

**model-update-topic:**
- Subscribers: All LHN SQS queues (one per node)
- Message: New model version available
- Delivery: Guaranteed to all subscribers

**alert-topic:**
- Subscribers: Email (epidemiologists), SMS (critical alerts), Lambda (dashboard updates)
- Message: New alert generated
- Filtering: Subscribers can filter by severity, region

**system-alerts-topic:**
- Subscribers: Operations team email, PagerDuty integration
- Message: System failures, security events
- Delivery: Immediate

**Why SNS:**
- Fan-out to multiple subscribers simultaneously
- Supports multiple protocols (SQS, email, SMS, Lambda)
- Message filtering for targeted delivery
- Reliable delivery with retries

### 4.8 Cost Optimization Strategy

**Reserved Instances:**
- Purchase 1-year reserved instances for baseline EC2 capacity (2 instances)
- Use on-demand for auto-scaling beyond baseline

**S3 Lifecycle Policies:**
- Transition infrequently accessed data to Intelligent-Tiering
- Archive old data to Glacier for long-term retention

**DynamoDB On-Demand:**
- Use on-demand pricing for variable workloads
- Switch to provisioned capacity if usage becomes predictable

**Lambda Optimization:**
- Use Lambda layers to reduce deployment package size
- Optimize memory allocation based on profiling
- Use provisioned concurrency only for latency-critical functions

**Data Transfer:**
- Use VPC endpoints to avoid data transfer charges for S3, DynamoDB
- Minimize cross-region data transfer

**Estimated Monthly Cost (1000 nodes):**
- EC2: $500 (2 c6i.2xlarge reserved + auto-scaling)
- Lambda: $200 (10M invocations)
- S3: $150 (1TB storage + requests)
- DynamoDB: $100 (on-demand)
- API Gateway: $100 (10M requests)
- Data Transfer: $50
- Other Services: $100
- **Total: ~$1,200/month or $0.04/node/day**


---

## 5. Data Architecture

### 5.1 Data Schema for Symptom Records

#### 5.1.1 Local Node Schema (SQLite)

**raw_encounters table** (temporary, deleted after 24 hours):
```sql
CREATE TABLE raw_encounters (
    encounter_id TEXT PRIMARY KEY,
    timestamp_utc INTEGER NOT NULL,
    age_group TEXT NOT NULL CHECK(age_group IN ('0-5', '6-17', '18-44', '45-64', '65+')),
    visit_type TEXT NOT NULL CHECK(visit_type IN ('new', 'follow_up', 'emergency')),
    fever BOOLEAN,
    fever_temp_range TEXT CHECK(fever_temp_range IN ('37-38', '38-39', '39-40', '40+')),
    respiratory_cough BOOLEAN,
    respiratory_shortness BOOLEAN,
    respiratory_sore_throat BOOLEAN,
    gi_diarrhea BOOLEAN,
    gi_vomiting BOOLEAN,
    gi_nausea BOOLEAN,
    rash BOOLEAN,
    neuro_headache BOOLEAN,
    neuro_confusion BOOLEAN,
    other_symptoms TEXT,
    created_at INTEGER DEFAULT (strftime('%s', 'now'))
);
```

**hourly_aggregates table** (retained for 90 days):
```sql
CREATE TABLE hourly_aggregates (
    aggregate_id TEXT PRIMARY KEY,
    hour_timestamp INTEGER NOT NULL,
    total_encounters INTEGER NOT NULL,
    age_0_5_count INTEGER,
    age_6_17_count INTEGER,
    age_18_44_count INTEGER,
    age_45_64_count INTEGER,
    age_65_plus_count INTEGER,
    fever_count INTEGER,
    fever_high_count INTEGER,
    respiratory_count INTEGER,
    gi_count INTEGER,
    rash_count INTEGER,
    neuro_count INTEGER,
    emergency_count INTEGER,
    created_at INTEGER DEFAULT (strftime('%s', 'now')),
    UNIQUE(hour_timestamp)
);
```

**local_alerts table**:
```sql
CREATE TABLE local_alerts (
    alert_id TEXT PRIMARY KEY,
    timestamp_utc INTEGER NOT NULL,
    anomaly_score REAL NOT NULL,
    primary_symptoms TEXT,
    affected_age_groups TEXT,
    confidence_score REAL,
    status TEXT DEFAULT 'active' CHECK(status IN ('active', 'acknowledged', 'resolved')),
    acknowledged_by TEXT,
    acknowledged_at INTEGER,
    notes TEXT
);
```

#### 5.1.2 Cloud Schema (DynamoDB)

**statistics_cache table**:
```json
{
    "region_id": "DISTRICT_12345",
    "hour_timestamp": 1708012800,
    "node_id": "node_abc123",
    "total_encounters": 45,
    "symptom_distribution": {
        "fever": 12,
        "respiratory": 18,
        "gi": 5,
        "rash": 2,
        "neuro": 8
    },
    "age_distribution": {
        "0-5": 8,
        "6-17": 10,
        "18-44": 15,
        "45-64": 7,
        "65+": 5
    },
    "anomaly_score": 0.23,
    "data_quality_score": 0.95,
    "ttl": 1708617600
}
```

**alerts_table**:
```json
{
    "alert_id": "alert_20260215_001",
    "timestamp": 1708012800,
    "severity": "high",
    "alert_type": "regional_cluster",
    "affected_regions": ["DISTRICT_12345", "DISTRICT_12346", "DISTRICT_12347"],
    "primary_symptoms": ["fever", "respiratory"],
    "symptom_pattern": "influenza_like_illness",
    "confidence_score": 0.87,
    "spatial_cluster_size": 3,
    "temporal_trend": "increasing",
    "population_at_risk": 125000,
    "status": "active",
    "acknowledged_by": null,
    "acknowledged_at": null,
    "investigation_notes": null,
    "created_at": 1708012800,
    "updated_at": 1708012800
}
```

### 5.2 Model Update Format

#### 5.2.1 Model File Structure

**Global Model File** (PyTorch .pt format):
```python
{
    'model_state_dict': OrderedDict([
        ('encoder.layer1.weight', Tensor[128, 64]),
        ('encoder.layer1.bias', Tensor[128]),
        ('encoder.layer2.weight', Tensor[64, 128]),
        ('encoder.layer2.bias', Tensor[64]),
        ('decoder.layer1.weight', Tensor[32, 64]),
        ('decoder.layer1.bias', Tensor[32]),
        ('output.weight', Tensor[1, 32]),
        ('output.bias', Tensor[1])
    ]),
    'optimizer_state_dict': {...},
    'epoch': 245,
    'loss': 0.234
}
```

**Model Metadata** (JSON):
```json
{
    "model_version": "v2.3.5",
    "model_architecture": "autoencoder",
    "input_features": 64,
    "hidden_layers": [128, 64, 32],
    "output_dimension": 1,
    "training_round": "round_20260215_001",
    "timestamp": "2026-02-15T10:30:00Z",
    "participating_nodes": 156,
    "total_samples": 195000,
    "performance_metrics": {
        "auroc": 0.87,
        "recall": 0.82,
        "precision": 0.64,
        "f1_score": 0.72,
        "validation_loss": 0.267
    },
    "privacy_budget": {
        "epsilon_local": 1.0,
        "epsilon_server": 0.5,
        "epsilon_total": 1.5,
        "delta": 0.00001
    },
    "sha256_hash": "a3f5b8c9d2e1f4a7b6c5d8e9f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0",
    "signature": "base64_encoded_rsa_signature",
    "previous_version": "v2.3.4"
}
```

#### 5.2.2 Gradient Update Format

**Encrypted Gradient Payload**:
```json
{
    "node_id": "node_abc123",
    "round_id": "round_20260215_001",
    "model_version": "v2.3.4",
    "encrypted_gradients": "base64_encoded_encrypted_data",
    "encryption_metadata": {
        "algorithm": "AES-256-GCM",
        "nonce": "base64_encoded_96bit_nonce",
        "auth_tag": "base64_encoded_128bit_tag",
        "encrypted_aes_key": "base64_encoded_rsa_encrypted_key"
    },
    "gradient_metadata": {
        "num_parameters": 50432,
        "gradient_norm": 0.87,
        "clipped": true,
        "noise_scale": 1.414,
        "num_local_samples": 1250,
        "local_epochs": 5,
        "training_loss": 0.234,
        "validation_loss": 0.267
    },
    "timestamp": "2026-02-15T03:45:22Z",
    "signature": "base64_encoded_node_signature"
}
```

### 5.3 Storage Separation (Local vs Cloud)

#### 5.3.1 Local Node Storage

**Data Stored Locally:**
- Raw individual symptom records (encrypted, deleted after 24 hours)
- Hourly aggregated statistics (encrypted, retained 90 days)
- Current and previous global models
- Local anomaly detection results
- Node configuration and credentials
- Audit logs of local operations

**Storage Implementation:**
- SQLite database with SQLCipher extension (AES-256 encryption)
- Database file: `/var/lib/vitalalert/data/vitalalert.db`
- Encryption key stored in secure enclave or TPM if available
- Automatic backup to encrypted USB drive (optional)
- Disk space requirement: ~2GB for 90 days of data

**Data Never Stored Locally:**
- Other nodes' data or statistics
- Regional aggregated statistics
- Global alert information (only local alerts)
- Other nodes' model updates

#### 5.3.2 Cloud Storage

**Data Stored in Cloud:**
- Encrypted model gradients (temporary, 7 days)
- Global model versions (all versions, 2 years)
- Anonymized aggregated statistics from all nodes (7 years)
- Regional and national alerts (7 years)
- Node metadata (registration, status, participation)
- User accounts and access logs (7 years)
- System audit logs (7 years)

**Storage Implementation:**
- S3 for large objects (models, gradients, backups)
- DynamoDB for structured data (alerts, statistics, metadata)
- All data encrypted at rest (SSE-KMS)
- Versioning enabled for critical data
- Cross-region replication for disaster recovery

**Data Never Stored in Cloud:**
- Raw individual patient records
- Unencrypted gradients
- Identifiable information about patients
- Exact geographic coordinates (only district-level)

### 5.4 Encryption Strategy

#### 5.4.1 Data at Rest Encryption

**Local Node:**
- Database: SQLCipher with AES-256-CBC
- Model files: AES-256-GCM with node-specific key
- Configuration files: AES-256-GCM
- Key storage: Linux keyring or TPM 2.0
- Key derivation: PBKDF2 with 100,000 iterations

**Cloud Storage:**
- S3 buckets: SSE-KMS with customer-managed keys
- DynamoDB tables: KMS encryption with customer-managed keys
- EBS volumes: KMS encryption
- RDS (if used): KMS encryption with automated backups encrypted
- Key rotation: Automatic annual rotation

#### 5.4.2 Data in Transit Encryption

**Node to Cloud:**
- Protocol: TLS 1.3 only (TLS 1.2 disabled)
- Cipher suites: AES-256-GCM-SHA384, CHACHA20-POLY1305-SHA256
- Certificate validation: Mutual TLS (mTLS)
- Node certificate: Issued by internal CA, 2048-bit RSA
- Certificate rotation: Every 90 days
- Perfect forward secrecy: Enabled (ECDHE key exchange)

**Dashboard to Cloud:**
- Protocol: HTTPS with TLS 1.3
- Certificate: Public CA (Let's Encrypt or AWS Certificate Manager)
- HSTS: Enabled with max-age=31536000
- Certificate pinning: Implemented in mobile apps

**Internal Cloud Communication:**
- VPC endpoints: Private communication to S3, DynamoDB (no internet)
- Service-to-service: TLS 1.3 with AWS-issued certificates
- Lambda to DynamoDB: IAM authentication over HTTPS

#### 5.4.3 Key Management Architecture

**Key Hierarchy:**
```
Root Key (AWS KMS Master Key)
├── Data Encryption Keys (DEK) - per S3 object
├── Node Encryption Keys - per node (2048-bit RSA)
│   └── Gradient Encryption Keys - per transmission (256-bit AES)
├── Database Encryption Keys - per DynamoDB table
└── Backup Encryption Keys - for archived data
```

**Key Lifecycle:**
1. **Generation:** Keys generated using AWS KMS or local secure random
2. **Distribution:** Node keys distributed during registration via secure channel
3. **Usage:** Keys used for encryption/decryption operations
4. **Rotation:** Automatic rotation every 90 days (configurable)
5. **Revocation:** Emergency revocation capability via KMS
6. **Archival:** Old keys retained for decrypting historical data

**Key Access Control:**
- Principle of least privilege
- IAM policies restrict key usage to specific roles
- CloudTrail logs all key usage
- Multi-party authorization for key deletion
- Hardware security module (HSM) backing via KMS

#### 5.4.4 Encryption Performance Optimization

**Local Node:**
- Use hardware AES acceleration (AES-NI on x86, ARM Crypto Extensions)
- Encrypt in chunks to avoid memory overhead
- Cache decrypted models in memory during operation
- Use lightweight encryption for high-frequency operations

**Cloud:**
- Use S3 encryption at rest (no performance impact)
- DynamoDB encryption transparent to application
- Minimize encryption/decryption operations in hot path
- Use envelope encryption for large objects (encrypt data with DEK, encrypt DEK with KMS)

### 5.5 Data Flow Diagram

```
[Clinic Staff] 
    ↓ (HTTPS)
[Local Web Form] 
    ↓ (Encrypted SQLite)
[Raw Encounters Table] 
    ↓ (Hourly Aggregation)
[Hourly Aggregates Table] ← (90-day retention)
    ↓ (Delete after 24h)
[Raw Encounters Deleted]
    ↓ (Local ML Inference)
[Anomaly Detection] → [Local Alerts]
    ↓ (Gradient Computation + DP Noise)
[Encrypted Gradients]
    ↓ (TLS 1.3 + mTLS)
[AWS API Gateway]
    ↓ (Lambda Processing)
[S3 Gradient Storage] ← (7-day retention)
    ↓ (Secure Aggregation)
[EC2 Aggregation Service]
    ↓ (FedAvg + DP Noise)
[Global Model Update]
    ↓ (Model Signing)
[S3 Model Storage] ← (2-year retention)
    ↓ (Distribution)
[Local Nodes] → [Model Update Applied]

[Hourly Aggregates] 
    ↓ (Anonymized Statistics)
[DynamoDB Statistics Cache]
    ↓ (Regional Analysis)
[Anomaly Detection Service]
    ↓ (Alert Generation)
[DynamoDB Alerts Table]
    ↓ (WebSocket + REST API)
[Dashboard] → [Public Health Officials]
```


---

## 6. Anomaly & Drift Detection Design

### 6.1 Statistical Methods Used

#### 6.1.1 Local Anomaly Detection Methods

**Method 1: Statistical Process Control (SPC)**

**Algorithm:**
- Maintains rolling baseline of symptom rates over 90-day window
- Computes mean (μ) and standard deviation (σ) for each symptom category
- For new hourly aggregate, computes z-score: z = (x - μ) / σ
- Flags anomaly if |z| > 2.5 (corresponds to p < 0.012 for normal distribution)

**Implementation:**
```python
def spc_anomaly_score(current_value, baseline_mean, baseline_std):
    z_score = (current_value - baseline_mean) / baseline_std
    # Convert z-score to 0-1 anomaly score
    anomaly_score = 1 / (1 + np.exp(-0.5 * (abs(z_score) - 2.5)))
    return anomaly_score
```

**Advantages:**
- Simple, interpretable, computationally efficient
- Works well for detecting point anomalies
- Adapts to seasonal patterns via rolling window

**Limitations:**
- Assumes normal distribution
- May miss subtle patterns
- Sensitive to outliers in baseline

**Method 2: Isolation Forest**

**Algorithm:**
- Ensemble of random decision trees
- Each tree recursively partitions feature space
- Anomalies are isolated in fewer partitions (shorter path length)
- Anomaly score based on average path length across trees

**Implementation:**
- Features: [fever_rate, respiratory_rate, gi_rate, rash_rate, neuro_rate, age_distribution_entropy, hour_of_day, day_of_week]
- Trees: 100 trees with max depth 8
- Contamination: 0.05 (expect 5% anomalies)
- Training: Weekly retraining on last 90 days of data

**Advantages:**
- Detects multivariate anomalies
- Handles non-linear relationships
- Robust to irrelevant features

**Limitations:**
- Less interpretable than SPC
- Requires sufficient training data
- May miss temporal patterns

**Method 3: Autoencoder-Based Detection**

**Algorithm:**
- Neural network trained to reconstruct normal patterns
- Encoder compresses input to latent representation
- Decoder reconstructs input from latent representation
- Reconstruction error indicates anomaly (high error = anomaly)

**Architecture:**
- Input: 64 features (symptom rates, age distributions, temporal features)
- Encoder: [64 → 128 → 64 → 32] with ReLU activation
- Decoder: [32 → 64 → 128 → 64] with ReLU activation
- Loss: Mean Squared Error (MSE)
- Training: 50 epochs on normal data (anomalies excluded)

**Anomaly Score:**
```python
def autoencoder_anomaly_score(input_data, model):
    reconstruction = model(input_data)
    mse = np.mean((input_data - reconstruction) ** 2)
    # Normalize MSE to 0-1 score using sigmoid
    anomaly_score = 1 / (1 + np.exp(-10 * (mse - threshold)))
    return anomaly_score
```

**Advantages:**
- Captures complex non-linear patterns
- Learns feature interactions automatically
- Effective for contextual anomalies

**Limitations:**
- Requires more computation
- Needs careful threshold tuning
- May overfit to training data

#### 6.1.2 Ensemble Combination

**Weighted Average:**
- SPC weight: 0.3 (baseline method)
- Isolation Forest weight: 0.35 (multivariate patterns)
- Autoencoder weight: 0.35 (complex patterns)

**Final Anomaly Score:**
```python
final_score = 0.3 * spc_score + 0.35 * isolation_score + 0.35 * autoencoder_score
```

**Confidence Score:**
- High confidence: All three methods agree (scores within 0.2)
- Medium confidence: Two methods agree
- Low confidence: Methods disagree significantly

### 6.2 Threshold Logic

#### 6.2.1 Local Alert Thresholds

**Severity Levels:**
- **Low:** Anomaly score 0.60-0.70 (1.5-2.0 SD)
  - Action: Log for monitoring, no immediate alert
- **Medium:** Anomaly score 0.70-0.80 (2.0-2.5 SD)
  - Action: Alert district officer, continue monitoring
- **High:** Anomaly score 0.80-0.90 (2.5-3.0 SD)
  - Action: Immediate alert, recommend investigation
- **Critical:** Anomaly score > 0.90 (>3.0 SD)
  - Action: Urgent alert, immediate response required

**Adaptive Thresholds:**
- Thresholds adjusted based on historical false positive rate
- If FPR > 40% over 30 days, increase thresholds by 0.05
- If FPR < 20% and no missed outbreaks, decrease thresholds by 0.02
- Seasonal adjustments: Higher thresholds during flu season

#### 6.2.2 Regional Alert Thresholds

**Spatial Clustering:**
- Minimum cluster size: 3 nodes within 50km radius
- Cluster density: At least 60% of nodes in region showing anomalies
- Temporal correlation: Anomalies within 48-hour window

**Temporal Trend:**
- Week-over-week increase: >30% increase in symptom rates
- Acceleration: Rate of increase is itself increasing
- Sustained pattern: Anomaly persists for >24 hours

**Regional Severity:**
- **Low:** 2-3 nodes, low confidence, no temporal trend
- **Medium:** 3-5 nodes, medium confidence, weak temporal trend
- **High:** 5-10 nodes, high confidence, strong temporal trend
- **Critical:** >10 nodes, high confidence, rapid acceleration

### 6.3 Alert Triggering Mechanism

#### 6.3.1 Local Alert Generation

**Trigger Conditions:**
1. Anomaly score exceeds threshold for current hour
2. Anomaly persists for 2+ consecutive hours (reduces false positives)
3. Data quality score > 0.8 (sufficient data for reliable detection)
4. Not within suppression window (e.g., known seasonal spike)

**Alert Generation Process:**
```python
def generate_local_alert(hourly_data, anomaly_score, confidence):
    if anomaly_score < 0.70:
        return None  # Below threshold
    
    if not check_persistence(hourly_data, hours=2):
        return None  # Not persistent
    
    if hourly_data['data_quality'] < 0.8:
        return None  # Insufficient data quality
    
    if is_suppressed(hourly_data['timestamp']):
        return None  # In suppression window
    
    alert = {
        'alert_id': generate_uuid(),
        'timestamp': hourly_data['timestamp'],
        'anomaly_score': anomaly_score,
        'confidence': confidence,
        'severity': classify_severity(anomaly_score),
        'primary_symptoms': identify_primary_symptoms(hourly_data),
        'affected_age_groups': identify_affected_ages(hourly_data),
        'status': 'active'
    }
    
    store_alert(alert)
    notify_district_officer(alert)
    return alert
```

#### 6.3.2 Regional Alert Generation

**Trigger Conditions:**
1. Spatial cluster detected (≥3 nodes within 50km)
2. Temporal correlation (anomalies within 48 hours)
3. Statistical significance (p < 0.05 for cluster)
4. Symptom pattern consistency across nodes

**Alert Generation Process:**
```python
def generate_regional_alert(node_alerts, spatial_clusters):
    for cluster in spatial_clusters:
        if len(cluster['nodes']) < 3:
            continue  # Below minimum cluster size
        
        if not check_temporal_correlation(cluster, window_hours=48):
            continue  # No temporal correlation
        
        if not check_symptom_consistency(cluster, threshold=0.7):
            continue  # Inconsistent symptom patterns
        
        # Compute cluster statistics
        cluster_score = compute_cluster_score(cluster)
        confidence = compute_cluster_confidence(cluster)
        severity = classify_regional_severity(cluster)
        
        alert = {
            'alert_id': generate_uuid(),
            'timestamp': current_timestamp(),
            'alert_type': 'regional_cluster',
            'severity': severity,
            'affected_regions': [node['region'] for node in cluster['nodes']],
            'cluster_center': cluster['centroid'],
            'cluster_radius_km': cluster['radius'],
            'primary_symptoms': identify_common_symptoms(cluster),
            'symptom_pattern': classify_pattern(cluster),
            'confidence_score': confidence,
            'spatial_cluster_size': len(cluster['nodes']),
            'temporal_trend': compute_trend(cluster),
            'population_at_risk': estimate_population(cluster),
            'status': 'active'
        }
        
        store_alert(alert)
        notify_regional_officials(alert)
        publish_to_dashboard(alert)
```

#### 6.3.3 Alert Suppression Logic

**Suppression Rules:**
- **Duplicate Suppression:** If similar alert exists within 24 hours for same region, suppress
- **Seasonal Suppression:** During known seasonal peaks (e.g., flu season), increase thresholds
- **Maintenance Suppression:** During system maintenance or data quality issues, suppress alerts
- **User-Defined Suppression:** Officials can temporarily suppress alerts for specific regions (e.g., during mass vaccination campaigns)

**Suppression Implementation:**
```python
def is_suppressed(timestamp, region, symptom_pattern):
    # Check for duplicate recent alert
    recent_alerts = query_alerts(region, last_hours=24)
    if any(similar_pattern(alert, symptom_pattern) for alert in recent_alerts):
        return True
    
    # Check seasonal suppression
    if is_seasonal_period(timestamp) and symptom_pattern in SEASONAL_PATTERNS:
        return True
    
    # Check maintenance window
    if is_maintenance_window(timestamp):
        return True
    
    # Check user-defined suppression
    if check_user_suppression(region, timestamp):
        return True
    
    return False
```

### 6.4 Drift Detection Methods

#### 6.4.1 Concept Drift Detection

**Definition:** Change in relationship between features and target (model performance degradation)

**Detection Method:**
- Monitor model performance metrics continuously
- Compute rolling 7-day average of AUROC, recall, precision
- Compare with baseline performance (from validation set)
- Trigger drift alert if performance drops >10%

**Implementation:**
```python
def detect_concept_drift(recent_performance, baseline_performance):
    auroc_drop = baseline_performance['auroc'] - recent_performance['auroc']
    recall_drop = baseline_performance['recall'] - recent_performance['recall']
    
    if auroc_drop > 0.10 or recall_drop > 0.10:
        return {
            'drift_detected': True,
            'drift_type': 'concept_drift',
            'severity': 'high' if auroc_drop > 0.15 else 'medium',
            'metrics': {
                'auroc_drop': auroc_drop,
                'recall_drop': recall_drop
            },
            'recommendation': 'initiate_retraining'
        }
    return {'drift_detected': False}
```

#### 6.4.2 Data Drift Detection

**Definition:** Change in input data distribution (covariate shift)

**Detection Method: Kolmogorov-Smirnov Test**
- Compare recent data distribution with baseline distribution
- Perform KS test for each feature
- Null hypothesis: Distributions are the same
- Reject if p-value < 0.05

**Implementation:**
```python
from scipy.stats import ks_2samp

def detect_data_drift(recent_data, baseline_data, features):
    drift_detected = False
    drifted_features = []
    
    for feature in features:
        statistic, p_value = ks_2samp(
            recent_data[feature], 
            baseline_data[feature]
        )
        
        if p_value < 0.05:
            drift_detected = True
            drifted_features.append({
                'feature': feature,
                'ks_statistic': statistic,
                'p_value': p_value
            })
    
    if drift_detected:
        return {
            'drift_detected': True,
            'drift_type': 'data_drift',
            'drifted_features': drifted_features,
            'recommendation': 'update_baseline' if len(drifted_features) < 5 else 'initiate_retraining'
        }
    return {'drift_detected': False}
```

**Detection Method: Population Stability Index (PSI)**
- Measures shift in distribution between two datasets
- PSI = Σ (actual% - expected%) * ln(actual% / expected%)
- PSI < 0.1: No significant change
- PSI 0.1-0.2: Moderate change
- PSI > 0.2: Significant change requiring action

**Implementation:**
```python
def compute_psi(expected, actual, bins=10):
    expected_percents = np.histogram(expected, bins=bins)[0] / len(expected)
    actual_percents = np.histogram(actual, bins=bins)[0] / len(actual)
    
    # Avoid division by zero
    expected_percents = np.where(expected_percents == 0, 0.0001, expected_percents)
    actual_percents = np.where(actual_percents == 0, 0.0001, actual_percents)
    
    psi = np.sum((actual_percents - expected_percents) * np.log(actual_percents / expected_percents))
    
    if psi > 0.2:
        return {'drift_detected': True, 'psi': psi, 'severity': 'high'}
    elif psi > 0.1:
        return {'drift_detected': True, 'psi': psi, 'severity': 'medium'}
    else:
        return {'drift_detected': False, 'psi': psi}
```

#### 6.4.3 Drift Response Actions

**Automatic Actions:**
1. **Moderate Drift (PSI 0.1-0.2, performance drop 5-10%):**
   - Update baseline statistics
   - Adjust anomaly detection thresholds
   - Increase monitoring frequency
   - Schedule retraining within 7 days

2. **Significant Drift (PSI > 0.2, performance drop >10%):**
   - Immediate alert to data scientists
   - Initiate emergency federated retraining
   - Temporarily increase alert review by humans
   - Consider model rollback if performance critical

3. **Seasonal Drift:**
   - Detected via calendar and historical patterns
   - Switch to seasonal model variant
   - Adjust baselines for seasonal norms
   - No retraining needed if expected

**Manual Review Triggers:**
- Drift detected in >50% of nodes simultaneously
- Conflicting drift signals (some nodes drift, others stable)
- Drift coincides with known events (vaccination campaigns, holidays)
- Model performance unstable after retraining


---

## 7. API Design

### 7.1 API Overview

All APIs follow RESTful principles with JSON payloads. Base URL: `https://api.vitalalert.health/api/v1`

Authentication: JWT tokens (dashboard users) or API keys (nodes)

Rate Limiting: 1000 requests/hour per client

### 7.2 Model Management APIs

#### 7.2.1 Upload Model Update

**Endpoint:** `POST /federated/gradients`

**Description:** Local health node uploads encrypted model gradients

**Authentication:** Mutual TLS + API Key

**Request Headers:**
```
Content-Type: application/json
Authorization: ApiKey <node_api_key>
X-Node-ID: node_abc123
X-Request-ID: <uuid>
```

**Request Body:**
```json
{
    "node_id": "node_abc123",
    "round_id": "round_20260215_001",
    "model_version": "v2.3.4",
    "encrypted_data": "base64_encoded_encrypted_gradients",
    "nonce": "base64_encoded_nonce",
    "auth_tag": "base64_encoded_tag",
    "encrypted_key": "base64_encoded_encrypted_aes_key",
    "metadata": {
        "num_samples": 1250,
        "training_loss": 0.234,
        "validation_loss": 0.267,
        "gradient_norm": 0.87
    },
    "timestamp": "2026-02-15T03:45:22Z",
    "signature": "base64_encoded_signature"
}
```

**Response (200 OK):**
```json
{
    "status": "accepted",
    "upload_id": "upload_xyz789",
    "message": "Gradient upload received and queued for processing",
    "estimated_processing_time_seconds": 300
}
```

**Response (400 Bad Request):**
```json
{
    "status": "error",
    "error_code": "INVALID_SIGNATURE",
    "message": "Gradient signature validation failed",
    "details": "Signature does not match payload hash"
}
```

**Response (429 Too Many Requests):**
```json
{
    "status": "error",
    "error_code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "retry_after_seconds": 3600
}
```

#### 7.2.2 Fetch Global Model

**Endpoint:** `GET /models/current`

**Description:** Retrieve the latest global model

**Authentication:** API Key

**Request Headers:**
```
Authorization: ApiKey <node_api_key>
X-Node-ID: node_abc123
```

**Query Parameters:**
- `version` (optional): Specific version to retrieve (default: latest)
- `include_metadata` (optional): Include performance metrics (default: true)

**Response (200 OK):**
```json
{
    "model_version": "v2.3.5",
    "download_url": "https://s3.amazonaws.com/vitalalert-models/v2.3.5.pt?signature=...",
    "url_expires_at": "2026-02-15T11:30:00Z",
    "metadata": {
        "model_architecture": "autoencoder",
        "input_features": 64,
        "training_round": "round_20260215_001",
        "timestamp": "2026-02-15T10:30:00Z",
        "participating_nodes": 156,
        "performance_metrics": {
            "auroc": 0.87,
            "recall": 0.82,
            "precision": 0.64
        },
        "sha256_hash": "a3f5b8c9d2e1f4a7b6c5d8e9f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0",
        "signature": "base64_encoded_signature"
    }
}
```

**Response (304 Not Modified):**
```
(Empty body, node already has latest version)
```

#### 7.2.3 Report Model Status

**Endpoint:** `POST /nodes/{node_id}/model-status`

**Description:** Node reports successful model update or issues

**Authentication:** API Key

**Request Body:**
```json
{
    "node_id": "node_abc123",
    "model_version": "v2.3.5",
    "status": "applied",
    "timestamp": "2026-02-15T11:00:00Z",
    "validation_result": {
        "signature_valid": true,
        "hash_valid": true,
        "test_inference_passed": true
    }
}
```

**Response (200 OK):**
```json
{
    "status": "acknowledged",
    "message": "Model status update recorded"
}
```

### 7.3 Data Submission APIs

#### 7.3.1 Submit Aggregated Statistics

**Endpoint:** `POST /nodes/{node_id}/statistics`

**Description:** Node submits hourly aggregated statistics

**Authentication:** API Key

**Request Body:**
```json
{
    "node_id": "node_abc123",
    "region_id": "DISTRICT_12345",
    "hour_timestamp": 1708012800,
    "statistics": {
        "total_encounters": 45,
        "symptom_distribution": {
            "fever": 12,
            "respiratory": 18,
            "gi": 5,
            "rash": 2,
            "neuro": 8
        },
        "age_distribution": {
            "0-5": 8,
            "6-17": 10,
            "18-44": 15,
            "45-64": 7,
            "65+": 5
        },
        "visit_types": {
            "new": 30,
            "follow_up": 10,
            "emergency": 5
        }
    },
    "anomaly_score": 0.23,
    "data_quality_score": 0.95
}
```

**Response (201 Created):**
```json
{
    "status": "created",
    "statistic_id": "stat_abc123",
    "message": "Statistics recorded successfully"
}
```

### 7.4 Alert APIs

#### 7.4.1 Retrieve Alerts

**Endpoint:** `GET /alerts`

**Description:** Fetch active alerts with filtering

**Authentication:** JWT Token

**Query Parameters:**
- `status` (optional): active, acknowledged, resolved (default: active)
- `severity` (optional): low, medium, high, critical
- `region` (optional): Filter by region ID
- `start_date` (optional): ISO 8601 timestamp
- `end_date` (optional): ISO 8601 timestamp
- `limit` (optional): Max results (default: 50, max: 200)
- `offset` (optional): Pagination offset

**Request Headers:**
```
Authorization: Bearer <jwt_token>
```

**Response (200 OK):**
```json
{
    "alerts": [
        {
            "alert_id": "alert_20260215_001",
            "timestamp": "2026-02-15T08:30:00Z",
            "severity": "high",
            "alert_type": "regional_cluster",
            "affected_regions": ["DISTRICT_12345", "DISTRICT_12346"],
            "primary_symptoms": ["fever", "respiratory"],
            "symptom_pattern": "influenza_like_illness",
            "confidence_score": 0.87,
            "spatial_cluster_size": 3,
            "temporal_trend": "increasing",
            "population_at_risk": 125000,
            "status": "active",
            "created_at": "2026-02-15T08:30:00Z",
            "updated_at": "2026-02-15T08:30:00Z"
        }
    ],
    "pagination": {
        "total": 15,
        "limit": 50,
        "offset": 0,
        "has_more": false
    }
}
```

#### 7.4.2 Get Alert Details

**Endpoint:** `GET /alerts/{alert_id}`

**Description:** Retrieve detailed information for specific alert

**Authentication:** JWT Token

**Response (200 OK):**
```json
{
    "alert_id": "alert_20260215_001",
    "timestamp": "2026-02-15T08:30:00Z",
    "severity": "high",
    "alert_type": "regional_cluster",
    "affected_regions": [
        {
            "region_id": "DISTRICT_12345",
            "region_name": "North District",
            "anomaly_score": 0.85,
            "cases_above_baseline": 45
        },
        {
            "region_id": "DISTRICT_12346",
            "region_name": "Central District",
            "anomaly_score": 0.78,
            "cases_above_baseline": 32
        }
    ],
    "primary_symptoms": ["fever", "respiratory"],
    "symptom_pattern": "influenza_like_illness",
    "symptom_details": {
        "fever": {"prevalence": 0.35, "change_from_baseline": 0.15},
        "respiratory": {"prevalence": 0.42, "change_from_baseline": 0.22}
    },
    "confidence_score": 0.87,
    "spatial_cluster": {
        "center_lat": 12.345,
        "center_lon": 78.901,
        "radius_km": 35,
        "node_count": 3
    },
    "temporal_trend": {
        "direction": "increasing",
        "rate_of_change": 0.15,
        "duration_hours": 48
    },
    "population_at_risk": 125000,
    "recommended_actions": [
        "Initiate active surveillance in affected districts",
        "Alert healthcare facilities to monitor for similar cases",
        "Consider laboratory confirmation from sentinel sites"
    ],
    "status": "active",
    "acknowledged_by": null,
    "acknowledged_at": null,
    "investigation_notes": null,
    "created_at": "2026-02-15T08:30:00Z",
    "updated_at": "2026-02-15T08:30:00Z"
}
```

#### 7.4.3 Acknowledge Alert

**Endpoint:** `POST /alerts/{alert_id}/acknowledge`

**Description:** Mark alert as acknowledged by user

**Authentication:** JWT Token

**Request Body:**
```json
{
    "acknowledged_by": "user_id_123",
    "notes": "Investigation initiated. Contacted district health officers in affected areas."
}
```

**Response (200 OK):**
```json
{
    "status": "acknowledged",
    "alert_id": "alert_20260215_001",
    "acknowledged_by": "user_id_123",
    "acknowledged_at": "2026-02-15T09:15:00Z",
    "message": "Alert acknowledged successfully"
}
```

#### 7.4.4 Update Alert Status

**Endpoint:** `PATCH /alerts/{alert_id}`

**Description:** Update alert status and investigation notes

**Authentication:** JWT Token (requires appropriate role)

**Request Body:**
```json
{
    "status": "resolved",
    "investigation_notes": "Lab results confirmed seasonal influenza. Outbreak contained through vaccination campaign.",
    "resolution_actions": [
        "Vaccination campaign in affected districts",
        "Public health advisory issued",
        "Enhanced surveillance for 2 weeks"
    ]
}
```

**Response (200 OK):**
```json
{
    "status": "updated",
    "alert_id": "alert_20260215_001",
    "new_status": "resolved",
    "updated_at": "2026-02-18T14:30:00Z"
}
```

### 7.5 Analytics APIs

#### 7.5.1 Retrieve Trend Data

**Endpoint:** `GET /analytics/trends`

**Description:** Get time-series data for symptom prevalence

**Authentication:** JWT Token

**Query Parameters:**
- `region` (required): Region ID or "national" for aggregated data
- `symptoms` (optional): Comma-separated symptom categories (default: all)
- `start_date` (required): ISO 8601 timestamp
- `end_date` (required): ISO 8601 timestamp
- `granularity` (optional): hourly, daily, weekly (default: daily)

**Response (200 OK):**
```json
{
    "region": "DISTRICT_12345",
    "start_date": "2026-01-15T00:00:00Z",
    "end_date": "2026-02-15T00:00:00Z",
    "granularity": "daily",
    "trends": [
        {
            "date": "2026-01-15",
            "total_encounters": 450,
            "symptom_rates": {
                "fever": 0.25,
                "respiratory": 0.30,
                "gi": 0.10,
                "rash": 0.05,
                "neuro": 0.15
            },
            "anomaly_score": 0.15
        },
        {
            "date": "2026-01-16",
            "total_encounters": 475,
            "symptom_rates": {
                "fever": 0.28,
                "respiratory": 0.35,
                "gi": 0.12,
                "rash": 0.04,
                "neuro": 0.16
            },
            "anomaly_score": 0.32
        }
    ],
    "baseline": {
        "fever": 0.20,
        "respiratory": 0.25,
        "gi": 0.08,
        "rash": 0.03,
        "neuro": 0.12
    }
}
```

#### 7.5.2 Retrieve Regional Statistics

**Endpoint:** `GET /analytics/regions/{region_id}`

**Description:** Get current statistics for specific region

**Authentication:** JWT Token

**Response (200 OK):**
```json
{
    "region_id": "DISTRICT_12345",
    "region_name": "North District",
    "population": 125000,
    "active_nodes": 5,
    "last_updated": "2026-02-15T10:00:00Z",
    "current_statistics": {
        "total_encounters_24h": 450,
        "symptom_distribution": {
            "fever": 112,
            "respiratory": 135,
            "gi": 45,
            "rash": 18,
            "neuro": 67
        },
        "age_distribution": {
            "0-5": 80,
            "6-17": 95,
            "18-44": 150,
            "45-64": 75,
            "65+": 50
        },
        "anomaly_score": 0.65,
        "trend": "stable"
    },
    "active_alerts": 1,
    "data_quality_score": 0.92
}
```

#### 7.5.3 Export Report

**Endpoint:** `POST /analytics/reports/export`

**Description:** Generate and export custom report

**Authentication:** JWT Token

**Request Body:**
```json
{
    "report_type": "outbreak_summary",
    "regions": ["DISTRICT_12345", "DISTRICT_12346"],
    "start_date": "2026-02-01T00:00:00Z",
    "end_date": "2026-02-15T23:59:59Z",
    "format": "pdf",
    "include_sections": ["alerts", "trends", "statistics", "maps"]
}
```

**Response (202 Accepted):**
```json
{
    "status": "processing",
    "report_id": "report_xyz789",
    "estimated_completion_seconds": 60,
    "status_url": "/analytics/reports/report_xyz789/status"
}
```

**Status Check (GET /analytics/reports/{report_id}/status):**
```json
{
    "report_id": "report_xyz789",
    "status": "completed",
    "download_url": "https://s3.amazonaws.com/vitalalert-reports/report_xyz789.pdf?signature=...",
    "url_expires_at": "2026-02-15T12:00:00Z",
    "file_size_bytes": 2457600
}
```

### 7.6 Node Management APIs

#### 7.6.1 Get Node Status

**Endpoint:** `GET /nodes/{node_id}/status`

**Description:** Retrieve health and status of specific node

**Authentication:** API Key or JWT Token (admin)

**Response (200 OK):**
```json
{
    "node_id": "node_abc123",
    "node_name": "North District Health Center",
    "region_id": "DISTRICT_12345",
    "status": "online",
    "last_heartbeat": "2026-02-15T10:55:00Z",
    "model_version": "v2.3.5",
    "uptime_hours": 720,
    "connectivity": {
        "type": "4G",
        "signal_strength": "good",
        "last_offline": "2026-02-10T14:30:00Z",
        "offline_duration_hours": 2
    },
    "data_statistics": {
        "encounters_today": 45,
        "encounters_7days": 315,
        "data_quality_score": 0.95
    },
    "system_health": {
        "cpu_usage_percent": 35,
        "memory_usage_percent": 60,
        "disk_usage_percent": 45,
        "temperature_celsius": 55
    },
    "last_training_participation": "2026-02-14T00:00:00Z"
}
```

### 7.7 Error Responses

**Standard Error Format:**
```json
{
    "status": "error",
    "error_code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": "Additional context or debugging information",
    "request_id": "req_xyz789",
    "timestamp": "2026-02-15T10:30:00Z"
}
```

**Common Error Codes:**
- `AUTHENTICATION_FAILED`: Invalid credentials
- `AUTHORIZATION_DENIED`: Insufficient permissions
- `INVALID_REQUEST`: Malformed request body
- `RESOURCE_NOT_FOUND`: Requested resource doesn't exist
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `INTERNAL_SERVER_ERROR`: Unexpected server error
- `SERVICE_UNAVAILABLE`: Temporary service outage


---

## 8. Deployment Architecture

### 8.1 Local Deployment in Rural Clinic

#### 8.1.1 Hardware Setup

**Physical Installation:**
- Device: Raspberry Pi 4 (4GB RAM) or Intel NUC equivalent
- Storage: 64GB microSD card (Raspberry Pi) or 128GB SSD (NUC)
- Power: 5V/3A power adapter with surge protection
- UPS: 10,000mAh battery backup (4-6 hours runtime)
- Network: Ethernet (preferred) or WiFi adapter, 4G USB modem (backup)
- Enclosure: Fanless case with heat dissipation, lockable for security
- Peripherals: None required (headless operation)

**Physical Location:**
- Secure room within clinic (locked cabinet or server room)
- Climate-controlled environment (avoid extreme heat/humidity)
- Stable power source with grounding
- Network connectivity (wired or wireless)
- Physical access restricted to authorized personnel

#### 8.1.2 Software Installation

**Operating System:**
- Ubuntu Server 22.04 LTS (ARM64 for Raspberry Pi, x86_64 for NUC)
- Minimal installation (no GUI)
- Automatic security updates enabled
- Firewall configured (UFW): Allow only SSH (port 22) and HTTPS (port 443)

**Application Stack:**
```bash
# System dependencies
sudo apt update && sudo apt upgrade -y
sudo apt install python3.10 python3-pip nginx sqlite3 supervisor

# Python dependencies
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
pip3 install flask pydantic cryptography requests numpy pandas scikit-learn

# VitalAlert application
git clone https://github.com/vitalalert/local-node.git /opt/vitalalert
cd /opt/vitalalert
pip3 install -r requirements.txt

# Database setup
sqlite3 /var/lib/vitalalert/vitalalert.db < schema.sql
chmod 600 /var/lib/vitalalert/vitalalert.db
```

**Service Configuration:**
```ini
# /etc/supervisor/conf.d/vitalalert.conf
[program:vitalalert-api]
command=/usr/bin/python3 /opt/vitalalert/api_server.py
directory=/opt/vitalalert
user=vitalalert
autostart=true
autorestart=true
stderr_logfile=/var/log/vitalalert/api.err.log
stdout_logfile=/var/log/vitalalert/api.out.log

[program:vitalalert-aggregator]
command=/usr/bin/python3 /opt/vitalalert/aggregator.py
directory=/opt/vitalalert
user=vitalalert
autostart=true
autorestart=true

[program:vitalalert-federated-client]
command=/usr/bin/python3 /opt/vitalalert/federated_client.py
directory=/opt/vitalalert
user=vitalalert
autostart=true
autorestart=true
```

#### 8.1.3 Network Configuration

**Connectivity Options:**
1. **Primary: Wired Ethernet**
   - Static IP or DHCP reservation
   - Firewall rules: Allow outbound HTTPS (443), block inbound except SSH from admin IPs

2. **Secondary: WiFi**
   - WPA2/WPA3 encryption
   - Automatic failover if Ethernet unavailable

3. **Tertiary: 4G Modem**
   - USB 4G modem with data plan
   - Automatic failover if wired/WiFi unavailable
   - Data usage monitoring (alert if >10MB/day)

**Firewall Rules (UFW):**
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22  # SSH from local network
sudo ufw allow from 192.168.1.0/24 to any port 8080  # Web form from local network
sudo ufw enable
```

**DNS Configuration:**
- Primary DNS: 8.8.8.8 (Google)
- Secondary DNS: 1.1.1.1 (Cloudflare)
- Fallback: Local ISP DNS

#### 8.1.4 Security Hardening

**System Security:**
- Disable root login via SSH
- SSH key-based authentication only (no passwords)
- Automatic security updates: `unattended-upgrades`
- Fail2ban: Block IPs after 3 failed SSH attempts
- AppArmor: Mandatory access control for applications
- Disk encryption: LUKS full-disk encryption (optional, performance impact)

**Application Security:**
- Run services as non-root user (`vitalalert`)
- Database encryption: SQLCipher with AES-256
- TLS certificates: Let's Encrypt or internal CA
- API authentication: API key + client certificate
- Audit logging: All data access logged to `/var/log/vitalalert/audit.log`

**Physical Security:**
- Device in locked enclosure
- Tamper-evident seals
- BIOS/UEFI password
- Disable USB boot
- Secure boot enabled (if supported)

#### 8.1.5 Backup and Recovery

**Automated Backups:**
- Daily backup of database to encrypted USB drive (if available)
- Weekly backup to cloud (encrypted before upload)
- Backup retention: 30 days local, 90 days cloud

**Backup Script:**
```bash
#!/bin/bash
# /opt/vitalalert/scripts/backup.sh
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR=/mnt/backup
DB_FILE=/var/lib/vitalalert/vitalalert.db

# Create encrypted backup
sqlite3 $DB_FILE ".backup /tmp/backup_$DATE.db"
gpg --encrypt --recipient vitalalert@health.gov /tmp/backup_$DATE.db
mv /tmp/backup_$DATE.db.gpg $BACKUP_DIR/
rm /tmp/backup_$DATE.db

# Upload to cloud (optional)
aws s3 cp $BACKUP_DIR/backup_$DATE.db.gpg s3://vitalalert-backups/node_abc123/

# Cleanup old backups
find $BACKUP_DIR -name "backup_*.db.gpg" -mtime +30 -delete
```

**Recovery Procedure:**
1. Boot from recovery USB with VitalAlert image
2. Restore database from latest backup
3. Verify data integrity
4. Restart services
5. Verify connectivity to cloud
6. Resume normal operation

#### 8.1.6 Monitoring and Maintenance

**Local Monitoring:**
- System health checks every 5 minutes (CPU, memory, disk, temperature)
- Connectivity checks every 5 minutes (ping cloud endpoint)
- Service health checks (process running, responding to requests)
- Alerts sent to local administrator via email/SMS if issues detected

**Remote Monitoring:**
- Heartbeat to cloud every 15 minutes
- Cloud dashboard shows node status
- Alerts to central operations if node unresponsive >1 hour

**Maintenance Schedule:**
- Daily: Automated log rotation, backup verification
- Weekly: Security updates, backup to cloud
- Monthly: Manual health check by local IT staff
- Quarterly: On-site inspection, hardware cleaning
- Annually: Hardware replacement if needed

### 8.2 Cloud Deployment on AWS

#### 8.2.1 Infrastructure as Code

**Terraform Configuration:**
```hcl
# main.tf
provider "aws" {
  region = "us-east-1"
}

# VPC
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  name = "vitalalert-vpc"
  cidr = "10.0.0.0/16"
  azs = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.10.0/24", "10.0.11.0/24"]
  public_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  enable_nat_gateway = true
  single_nat_gateway = false
  enable_dns_hostnames = true
}

# EC2 Auto Scaling Group for Aggregation Service
resource "aws_launch_template" "aggregation" {
  name_prefix = "vitalalert-aggregation-"
  image_id = data.aws_ami.amazon_linux_2023.id
  instance_type = "c6i.2xlarge"
  
  iam_instance_profile {
    name = aws_iam_instance_profile.aggregation.name
  }
  
  vpc_security_group_ids = [aws_security_group.aggregation.id]
  
  user_data = base64encode(file("user_data.sh"))
}

resource "aws_autoscaling_group" "aggregation" {
  name = "vitalalert-aggregation-asg"
  vpc_zone_identifier = module.vpc.private_subnets
  min_size = 2
  max_size = 10
  desired_capacity = 2
  health_check_type = "ELB"
  health_check_grace_period = 300
  
  launch_template {
    id = aws_launch_template.aggregation.id
    version = "$Latest"
  }
  
  tag {
    key = "Name"
    value = "vitalalert-aggregation"
    propagate_at_launch = true
  }
}

# S3 Buckets
resource "aws_s3_bucket" "models" {
  bucket = "vitalalert-models-${var.environment}"
  
  versioning {
    enabled = true
  }
  
  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm = "aws:kms"
        kms_master_key_id = aws_kms_key.s3.arn
      }
    }
  }
  
  lifecycle_rule {
    enabled = true
    
    transition {
      days = 90
      storage_class = "GLACIER"
    }
  }
}

# DynamoDB Tables
resource "aws_dynamodb_table" "alerts" {
  name = "vitalalert-alerts"
  billing_mode = "PAY_PER_REQUEST"
  hash_key = "alert_id"
  range_key = "timestamp"
  
  attribute {
    name = "alert_id"
    type = "S"
  }
  
  attribute {
    name = "timestamp"
    type = "N"
  }
  
  attribute {
    name = "region_id"
    type = "S"
  }
  
  global_secondary_index {
    name = "region-timestamp-index"
    hash_key = "region_id"
    range_key = "timestamp"
    projection_type = "ALL"
  }
  
  server_side_encryption {
    enabled = true
    kms_key_arn = aws_kms_key.dynamodb.arn
  }
  
  point_in_time_recovery {
    enabled = true
  }
  
  ttl {
    attribute_name = "ttl"
    enabled = true
  }
}

# Lambda Functions
resource "aws_lambda_function" "gradient_upload_handler" {
  filename = "lambda_functions/gradient_upload_handler.zip"
  function_name = "vitalalert-gradient-upload-handler"
  role = aws_iam_role.lambda_execution.arn
  handler = "index.handler"
  runtime = "python3.11"
  timeout = 30
  memory_size = 512
  
  environment {
    variables = {
      S3_BUCKET = aws_s3_bucket.gradients.id
      KMS_KEY_ID = aws_kms_key.gradients.id
    }
  }
  
  vpc_config {
    subnet_ids = module.vpc.private_subnets
    security_group_ids = [aws_security_group.lambda.id]
  }
}

# API Gateway
resource "aws_api_gateway_rest_api" "vitalalert" {
  name = "vitalalert-api"
  description = "VitalAlert REST API"
  
  endpoint_configuration {
    types = ["REGIONAL"]
  }
}
```

#### 8.2.2 Deployment Pipeline

**CI/CD Workflow (GitHub Actions):**
```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: |
          pip install -r requirements.txt
          pytest tests/
  
  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1
      
      - name: Deploy Lambda functions
        run: |
          cd lambda_functions
          for dir in */; do
            cd $dir
            zip -r ../$(basename $dir).zip .
            aws lambda update-function-code \
              --function-name vitalalert-$(basename $dir) \
              --zip-file fileb://../$(basename $dir).zip
            cd ..
          done
      
      - name: Deploy infrastructure
        run: |
          cd terraform
          terraform init
          terraform plan -out=tfplan
          terraform apply tfplan
      
      - name: Update EC2 instances
        run: |
          aws autoscaling start-instance-refresh \
            --auto-scaling-group-name vitalalert-aggregation-asg \
            --preferences MinHealthyPercentage=50
```

**Deployment Stages:**
1. **Development:** Deploy to dev environment, run integration tests
2. **Staging:** Deploy to staging, run end-to-end tests, performance tests
3. **Production:** Blue-green deployment, gradual traffic shift, monitor metrics
4. **Rollback:** Automatic rollback if error rate >1% or latency >2x baseline

#### 8.2.3 Multi-Region Deployment

**Primary Region:** us-east-1 (N. Virginia)
**DR Region:** us-west-2 (Oregon)

**Replication Strategy:**
- S3: Cross-region replication for models and backups
- DynamoDB: Global tables with active-active replication
- RDS (if used): Read replicas in DR region
- Route 53: Health checks with automatic failover

**Failover Procedure:**
1. Route 53 detects primary region unhealthy (3 consecutive failed health checks)
2. DNS automatically routes traffic to DR region
3. DR region scales up to handle full load
4. Operations team notified of failover
5. Investigate and resolve primary region issues
6. Failback when primary region healthy

**RPO (Recovery Point Objective):** <1 hour (data loss)
**RTO (Recovery Time Objective):** <4 hours (service restoration)

### 8.3 Scalability Strategy

#### 8.3.1 Horizontal Scaling

**Auto-Scaling Policies:**

**EC2 Aggregation Service:**
- Scale out: Add instance when CPU >70% for 5 minutes
- Scale in: Remove instance when CPU <30% for 15 minutes
- Min instances: 2 (high availability)
- Max instances: 10 (cost control)
- Cooldown: 5 minutes between scaling actions

**Lambda Functions:**
- Automatic scaling (AWS-managed)
- Reserved concurrency: 100 for critical functions
- Burst concurrency: 1000 (account limit)

**DynamoDB:**
- On-demand capacity mode (automatic scaling)
- Switch to provisioned capacity if usage predictable
- Auto-scaling for provisioned capacity: 70% utilization target

#### 8.3.2 Vertical Scaling

**Instance Type Progression:**
- Initial: c6i.2xlarge (8 vCPU, 16 GB RAM)
- Medium load: c6i.4xlarge (16 vCPU, 32 GB RAM)
- High load: c6i.8xlarge (32 vCPU, 64 GB RAM)
- Extreme load: c6i.16xlarge (64 vCPU, 128 GB RAM)

**Scaling Triggers:**
- Sustained CPU >80% for 1 hour
- Memory >85% for 1 hour
- Aggregation latency >10 minutes

#### 8.3.3 Database Scaling

**DynamoDB Scaling:**
- Partition key design: Use node_id for even distribution
- Hot partition mitigation: Add random suffix to keys if needed
- Read replicas: Global tables for multi-region read scaling
- Caching: ElastiCache (Redis) for frequently accessed data

**S3 Scaling:**
- Automatic (no limits on storage or requests)
- Use S3 Transfer Acceleration for faster uploads from distant nodes
- CloudFront CDN for model distribution (reduce S3 GET requests)

#### 8.3.4 Network Scaling

**API Gateway:**
- Default limit: 10,000 requests/second
- Request increase from AWS if needed
- Use caching to reduce backend load
- Implement request batching where possible

**VPC:**
- Use VPC endpoints for S3, DynamoDB (no NAT Gateway bottleneck)
- Multiple NAT Gateways (one per AZ) for high availability
- Increase NAT Gateway bandwidth if needed (up to 45 Gbps)

#### 8.3.5 Cost Optimization at Scale

**Reserved Instances:**
- Purchase 1-year reserved instances for baseline capacity (50% cost savings)
- Use on-demand for burst capacity

**Spot Instances:**
- Use spot instances for non-critical batch processing (70% cost savings)
- Not suitable for real-time aggregation service

**S3 Lifecycle Policies:**
- Transition to Intelligent-Tiering after 30 days
- Archive to Glacier after 1 year
- Delete after 7 years (compliance requirement)

**Lambda Optimization:**
- Right-size memory allocation (profile and optimize)
- Use Lambda layers for shared dependencies
- Minimize cold starts with provisioned concurrency (only for critical functions)

**Data Transfer:**
- Use VPC endpoints to avoid data transfer charges
- Minimize cross-region data transfer
- Use CloudFront for content delivery

**Estimated Cost at Scale (10,000 nodes):**
- EC2: $5,000/month (reserved instances + auto-scaling)
- Lambda: $2,000/month (100M invocations)
- S3: $1,500/month (10TB storage + requests)
- DynamoDB: $1,000/month (on-demand)
- Data Transfer: $500/month
- Other Services: $1,000/month
- **Total: ~$11,000/month or $0.037/node/day**

**Scaling Roadmap:**
- **Phase 1 (0-1,000 nodes):** Single region, minimal redundancy, on-demand pricing
- **Phase 2 (1,000-5,000 nodes):** Multi-AZ, reserved instances, caching layer
- **Phase 3 (5,000-10,000 nodes):** Multi-region, CDN, database read replicas
- **Phase 4 (10,000+ nodes):** Global deployment, edge computing, advanced optimization


---

## 9. Security Implementation

### 9.1 Secure Aggregation Protocol

#### 9.1.1 Protocol Overview

VitalAlert implements a secure aggregation protocol based on additive secret sharing, ensuring that the cloud aggregation service cannot inspect individual node gradients, only the aggregated result.

#### 9.1.2 Protocol Steps

**Step 1: Pairwise Key Agreement**
- Each node pair (i, j) establishes a shared secret key: K_ij
- Uses Diffie-Hellman key exchange during node registration
- Keys stored securely on each node
- Keys rotated every 90 days

**Step 2: Mask Generation**
- Node i generates pairwise masks for all other nodes:
  - For j < i: mask_ij = PRF(K_ij, round_id)
  - For j > i: mask_ij = -PRF(K_ji, round_id)
- PRF: Pseudorandom function (HMAC-SHA256)
- Masks sum to zero across all node pairs: Σ mask_ij = 0

**Step 3: Gradient Masking**
- Node i computes masked gradient: g_i_masked = g_i + Σ mask_ij
- Masked gradient reveals nothing about g_i individually
- Only aggregation reveals true sum: Σ g_i_masked = Σ g_i (masks cancel out)

**Step 4: Encrypted Upload**
- Node encrypts masked gradient with AES-256-GCM
- Uploads to cloud aggregation service
- Cloud cannot decrypt individual masks

**Step 5: Secure Aggregation**
- Cloud sums all masked gradients: G_agg = Σ g_i_masked
- Masks cancel out: G_agg = Σ g_i (true aggregate)
- Cloud never sees individual g_i values

**Step 6: Dropout Handling**
- If node j drops out, its masks don't cancel
- Surviving nodes reveal their pairwise keys with j
- Cloud reconstructs and removes j's masks
- Requires >70% node participation for security

#### 9.1.3 Security Properties

**Privacy Guarantee:**
- Cloud learns only aggregate gradient, not individual contributions
- Requires collusion of >50% nodes to break privacy
- Protects against honest-but-curious cloud provider

**Integrity:**
- Cryptographic signatures prevent gradient tampering
- Byzantine-robust aggregation detects malicious contributions
- Outlier detection identifies poisoning attempts

**Availability:**
- Protocol tolerates up to 30% node dropout
- Graceful degradation with reduced participation
- Emergency fallback to encrypted (non-secure-aggregation) mode

#### 9.1.4 Implementation Considerations

**Computational Overhead:**
- Mask generation: O(n) where n = number of nodes
- Acceptable for n < 10,000 nodes
- Optimization: Use hierarchical aggregation for larger deployments

**Communication Overhead:**
- Each node uploads masked gradient (same size as unmasked)
- No additional communication rounds required
- Dropout recovery requires key sharing (rare event)

**Key Management:**
- Pairwise keys stored in encrypted key store on each node
- Key rotation coordinated by cloud (new round_id triggers new masks)
- Key revocation for compromised nodes

### 9.2 Differential Privacy Mechanism

#### 9.2.1 DP-SGD Implementation

**Algorithm: Differentially Private Stochastic Gradient Descent**

**Step 1: Gradient Clipping (Sensitivity Bounding)**
```python
def clip_gradient(gradient, clip_norm=1.0):
    """Clip gradient to bound sensitivity"""
    grad_norm = np.linalg.norm(gradient)
    if grad_norm > clip_norm:
        gradient = gradient * (clip_norm / grad_norm)
    return gradient
```

**Step 2: Noise Addition**
```python
def add_dp_noise(gradient, epsilon, delta, clip_norm=1.0):
    """Add calibrated Gaussian noise for differential privacy"""
    # Compute noise scale using Gaussian mechanism
    sigma = (clip_norm * np.sqrt(2 * np.log(1.25 / delta))) / epsilon
    
    # Generate Gaussian noise
    noise = np.random.normal(0, sigma, size=gradient.shape)
    
    # Add noise to gradient
    noisy_gradient = gradient + noise
    
    return noisy_gradient
```

**Step 3: Privacy Accounting**
```python
class PrivacyAccountant:
    def __init__(self, epsilon_total=1.5, delta=1e-5):
        self.epsilon_total = epsilon_total
        self.delta = delta
        self.epsilon_spent = 0.0
        self.compositions = []
    
    def spend_budget(self, epsilon_step):
        """Track privacy budget consumption"""
        if self.epsilon_spent + epsilon_step > self.epsilon_total:
            raise ValueError("Privacy budget exceeded")
        
        self.epsilon_spent += epsilon_step
        self.compositions.append({
            'epsilon': epsilon_step,
            'timestamp': time.time()
        })
    
    def remaining_budget(self):
        return self.epsilon_total - self.epsilon_spent
```

#### 9.2.2 Privacy Budget Allocation

**Local Node Budget (ε = 1.0):**
- Gradient computation: ε = 0.8
- Local statistics release: ε = 0.2
- Per training round consumption

**Cloud Aggregation Budget (ε = 0.5):**
- Additional noise at aggregation: ε = 0.3
- Regional statistics release: ε = 0.2
- Per training round consumption

**Total Privacy Budget: ε = 1.5, δ = 10⁻⁵**
- Composition over multiple rounds: Use Rényi DP for tighter accounting
- Budget reset: Never (cumulative over system lifetime)
- Budget monitoring: Real-time tracking, alerts if approaching limit

#### 9.2.3 Privacy-Utility Tradeoff

**Tuning Parameters:**
- **Higher ε (less privacy, more utility):** Faster model convergence, better accuracy
- **Lower ε (more privacy, less utility):** Slower convergence, reduced accuracy
- **Optimal ε = 1.5:** Balances privacy guarantee with acceptable model performance

**Empirical Results (from literature):**
- ε = 1.0: ~5% accuracy loss vs. non-private baseline
- ε = 1.5: ~2-3% accuracy loss
- ε = 3.0: ~1% accuracy loss

**VitalAlert Target:**
- AUROC ≥ 0.85 with ε = 1.5
- Acceptable tradeoff for strong privacy guarantee

### 9.3 Role-Based Access Control (RBAC)

#### 9.3.1 Role Definitions

**Role: National Administrator**
- Permissions:
  - View all alerts nationwide
  - Access all regional statistics
  - Manage user accounts
  - Configure system settings
  - Export all data
  - View audit logs
- Geographic Scope: National
- User Count: 5-10

**Role: Regional Epidemiologist**
- Permissions:
  - View alerts in assigned regions
  - Access regional statistics
  - Acknowledge and update alerts
  - Export regional reports
  - View regional audit logs
- Geographic Scope: Assigned regions (e.g., state/province)
- User Count: 50-100

**Role: District Health Officer**
- Permissions:
  - View alerts in assigned district
  - Access district statistics
  - Acknowledge local alerts
  - Export district reports
- Geographic Scope: Assigned district
- User Count: 500-1,000

**Role: Read-Only Observer**
- Permissions:
  - View alerts (no acknowledgment)
  - View statistics (no export)
  - No configuration changes
- Geographic Scope: Assigned regions
- User Count: 100-200

**Role: System Administrator**
- Permissions:
  - Manage infrastructure
  - View system logs
  - Configure nodes
  - No access to health data
- Geographic Scope: System-wide
- User Count: 5-10

#### 9.3.2 Permission Matrix

| Resource | National Admin | Regional Epi | District Officer | Observer | Sys Admin |
|----------|---------------|--------------|------------------|----------|-----------|
| View National Alerts | ✓ | ✗ | ✗ | ✗ | ✗ |
| View Regional Alerts | ✓ | ✓ (own region) | ✗ | ✓ (own region) | ✗ |
| View District Alerts | ✓ | ✓ (own region) | ✓ (own district) | ✓ (own district) | ✗ |
| Acknowledge Alerts | ✓ | ✓ | ✓ | ✗ | ✗ |
| Update Alert Status | ✓ | ✓ | ✗ | ✗ | ✗ |
| Export Reports | ✓ | ✓ | ✓ | ✗ | ✗ |
| Manage Users | ✓ | ✗ | ✗ | ✗ | ✗ |
| Configure System | ✓ | ✗ | ✗ | ✗ | ✓ |
| View Audit Logs | ✓ | ✓ (own region) | ✗ | ✗ | ✓ |
| Manage Nodes | ✓ | ✗ | ✗ | ✗ | ✓ |

#### 9.3.3 Access Control Implementation

**Authentication:**
- AWS Cognito for user identity management
- Multi-factor authentication (MFA) required for all users
- Password policy: Min 12 characters, complexity requirements, 90-day rotation
- Session timeout: 8 hours of inactivity

**Authorization:**
- JWT tokens with embedded role and region claims
- Token validation on every API request
- Fine-grained permissions checked at resource level

**Example JWT Claims:**
```json
{
    "sub": "user_id_123",
    "email": "epidemiologist@health.gov",
    "role": "regional_epidemiologist",
    "regions": ["REGION_01", "REGION_02"],
    "permissions": ["view_alerts", "acknowledge_alerts", "export_reports"],
    "iat": 1708012800,
    "exp": 1708041600
}
```

**API Authorization Check:**
```python
def check_authorization(user_token, resource, action):
    """Verify user has permission for action on resource"""
    # Decode and validate JWT
    claims = jwt.decode(user_token, public_key, algorithms=['RS256'])
    
    # Check permission
    if action not in claims['permissions']:
        raise PermissionDenied(f"User lacks permission: {action}")
    
    # Check geographic scope
    if resource['region'] not in claims['regions'] and claims['role'] != 'national_administrator':
        raise PermissionDenied(f"User lacks access to region: {resource['region']}")
    
    return True
```

### 9.4 Audit Logging

#### 9.4.1 Logged Events

**Authentication Events:**
- Login attempts (success/failure)
- Logout events
- MFA setup/changes
- Password changes
- Session timeouts

**Data Access Events:**
- Alert views
- Statistics queries
- Report exports
- Dashboard page views

**Data Modification Events:**
- Alert acknowledgments
- Alert status updates
- Configuration changes
- User account changes

**System Events:**
- Node registrations
- Model updates
- Training round initiations
- System errors
- Security incidents

#### 9.4.2 Log Format

**Structured JSON Logs:**
```json
{
    "timestamp": "2026-02-15T10:30:45.123Z",
    "event_type": "alert_acknowledged",
    "user_id": "user_123",
    "user_email": "epidemiologist@health.gov",
    "user_role": "regional_epidemiologist",
    "resource_type": "alert",
    "resource_id": "alert_20260215_001",
    "action": "acknowledge",
    "result": "success",
    "ip_address": "203.0.113.45",
    "user_agent": "Mozilla/5.0...",
    "request_id": "req_xyz789",
    "session_id": "sess_abc456",
    "additional_data": {
        "alert_severity": "high",
        "affected_regions": ["DISTRICT_12345"],
        "notes": "Investigation initiated"
    }
}
```

#### 9.4.3 Log Storage and Retention

**Storage:**
- CloudWatch Logs for real-time monitoring
- S3 for long-term archival (encrypted, immutable)
- Elasticsearch for searchable audit trail (optional)

**Retention:**
- CloudWatch: 90 days
- S3 Archive: 7 years (compliance requirement)
- Elasticsearch: 1 year

**Access Control:**
- Audit logs accessible only to administrators and auditors
- Separate IAM role for audit log access
- MFA required for audit log access
- All audit log access is itself logged (meta-audit)

#### 9.4.4 Audit Log Analysis

**Automated Monitoring:**
- Failed login attempts: Alert after 5 failures from same IP
- Unusual access patterns: Alert if user accesses 10x more alerts than usual
- After-hours access: Alert for access outside business hours (configurable)
- Bulk exports: Alert for large data exports
- Configuration changes: Alert for any system configuration changes

**Compliance Reporting:**
- Monthly audit reports for compliance officers
- Quarterly access reviews
- Annual comprehensive audit for HIPAA compliance

**Incident Investigation:**
- Full audit trail for security incident investigation
- Correlation of events across multiple log sources
- Timeline reconstruction for forensic analysis

---

## 10. MVP Simplification Strategy

### 10.1 Hackathon Demo Scope

For the hackathon demonstration, VitalAlert will implement a simplified but functional version that demonstrates core capabilities while being achievable within time constraints.

### 10.2 Simulated 3 District Nodes

#### 10.2.1 Node Simulation Architecture

**Implementation:**
- 3 Docker containers simulating local health nodes
- Each container runs lightweight Python application
- Containers communicate with cloud services via localhost
- No actual Raspberry Pi hardware required

**Docker Compose Configuration:**
```yaml
version: '3.8'
services:
  node-district-1:
    build: ./local-node
    environment:
      - NODE_ID=node_district_1
      - REGION_ID=DISTRICT_001
      - CLOUD_API_URL=http://cloud-api:8000
    volumes:
      - ./data/node1:/data
  
  node-district-2:
    build: ./local-node
    environment:
      - NODE_ID=node_district_2
      - REGION_ID=DISTRICT_002
      - CLOUD_API_URL=http://cloud-api:8000
    volumes:
      - ./data/node2:/data
  
  node-district-3:
    build: ./local-node
    environment:
      - NODE_ID=node_district_3
      - REGION_ID=DISTRICT_003
      - CLOUD_API_URL=http://cloud-api:8000
    volumes:
      - ./data/node3:/data
  
  cloud-api:
    build: ./cloud-service
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=sqlite:///data/vitalalert.db
    volumes:
      - ./data/cloud:/data
  
  dashboard:
    build: ./dashboard
    ports:
      - "3000:3000"
    environment:
      - API_URL=http://cloud-api:8000
```

#### 10.2.2 Simplified Node Features

**Included:**
- Data collection via simple web form
- Hourly aggregation
- Basic anomaly detection (Statistical Process Control only)
- Gradient computation (simplified model)
- Encrypted upload to cloud

**Excluded (for MVP):**
- Offline operation and queuing
- Full secure aggregation protocol (use simple encryption)
- Hardware security features
- Production-grade monitoring

### 10.3 Synthetic Dataset

#### 10.3.1 Dataset Generation

**Baseline Data (Normal Conditions):**
- 30-50 patient encounters per day per district
- Symptom distribution: Fever 20%, Respiratory 25%, GI 10%, Rash 5%, Neuro 15%
- Age distribution: 0-5 (15%), 6-17 (20%), 18-44 (35%), 45-64 (20%), 65+ (10%)
- Random variation: ±20% day-to-day

**Outbreak Scenario (Days 15-25):**
- District 1: Respiratory symptoms increase to 45% (influenza-like)
- District 2: Respiratory symptoms increase to 40% (delayed by 2 days)
- District 3: Respiratory symptoms increase to 35% (delayed by 4 days)
- Spatial cluster forms across 3 districts
- Temporal trend shows increasing pattern

**Data Generation Script:**
```python
import numpy as np
import pandas as pd
from datetime import datetime, timedelta

def generate_synthetic_data(district_id, start_date, num_days=30):
    data = []
    
    for day in range(num_days):
        date = start_date + timedelta(days=day)
        
        # Base encounter count with random variation
        base_encounters = np.random.poisson(40)
        
        # Outbreak effect (days 15-25)
        if 15 <= day <= 25:
            outbreak_delay = {'DISTRICT_001': 0, 'DISTRICT_002': 2, 'DISTRICT_003': 4}
            if day >= 15 + outbreak_delay[district_id]:
                # Increase respiratory symptoms
                respiratory_multiplier = 1.8
            else:
                respiratory_multiplier = 1.0
        else:
            respiratory_multiplier = 1.0
        
        # Generate individual encounters
        for _ in range(base_encounters):
            encounter = {
                'district_id': district_id,
                'timestamp': date + timedelta(hours=np.random.randint(8, 18)),
                'age_group': np.random.choice(['0-5', '6-17', '18-44', '45-64', '65+'], 
                                              p=[0.15, 0.20, 0.35, 0.20, 0.10]),
                'fever': np.random.random() < 0.20,
                'respiratory': np.random.random() < (0.25 * respiratory_multiplier),
                'gi': np.random.random() < 0.10,
                'rash': np.random.random() < 0.05,
                'neuro': np.random.random() < 0.15
            }
            data.append(encounter)
    
    return pd.DataFrame(data)

# Generate data for 3 districts
for district in ['DISTRICT_001', 'DISTRICT_002', 'DISTRICT_003']:
    df = generate_synthetic_data(district, datetime(2026, 2, 1), num_days=30)
    df.to_csv(f'data/{district}_synthetic.csv', index=False)
```

### 10.4 Local Training Simulation

#### 10.4.1 Simplified Model Architecture

**Model: Simple Autoencoder**
- Input: 10 features (5 symptom rates + 5 age group proportions)
- Encoder: [10 → 8 → 4]
- Decoder: [4 → 8 → 10]
- Output: Reconstructed input
- Anomaly score: Reconstruction error (MSE)

**Training:**
- Framework: PyTorch (lightweight)
- Epochs: 5 per training round
- Optimizer: SGD with learning rate 0.01
- Loss: Mean Squared Error
- Training time: <1 minute per node

**Simplified DP:**
- Gradient clipping: L2 norm ≤ 1.0
- Noise addition: Gaussian noise with σ = 1.0
- No formal privacy accounting (for demo)

#### 10.4.2 Training Simulation Script

```python
import torch
import torch.nn as nn
import torch.optim as optim

class SimpleAutoencoder(nn.Module):
    def __init__(self):
        super().__init__()
        self.encoder = nn.Sequential(
            nn.Linear(10, 8),
            nn.ReLU(),
            nn.Linear(8, 4),
            nn.ReLU()
        )
        self.decoder = nn.Sequential(
            nn.Linear(4, 8),
            nn.ReLU(),
            nn.Linear(8, 10),
            nn.Sigmoid()
        )
    
    def forward(self, x):
        encoded = self.encoder(x)
        decoded = self.decoder(encoded)
        return decoded

def train_local_model(data, global_model, epochs=5):
    """Simulate local training on node"""
    model = SimpleAutoencoder()
    model.load_state_dict(global_model.state_dict())
    
    optimizer = optim.SGD(model.parameters(), lr=0.01)
    criterion = nn.MSELoss()
    
    for epoch in range(epochs):
        optimizer.zero_grad()
        output = model(data)
        loss = criterion(output, data)
        loss.backward()
        optimizer.step()
    
    # Compute gradients (difference from global model)
    gradients = {}
    for name, param in model.named_parameters():
        global_param = global_model.state_dict()[name]
        gradients[name] = param.data - global_param
    
    return gradients
```

### 10.5 Cloud Aggregation Logic

#### 10.5.1 Simplified Aggregation

**Implementation:**
- Receive gradients from 3 nodes
- Simple averaging (no secure aggregation for MVP)
- Add minimal DP noise
- Update global model
- Distribute to nodes

**Aggregation Script:**
```python
def aggregate_gradients(gradient_list):
    """Simple federated averaging"""
    aggregated = {}
    
    # Average gradients across nodes
    for key in gradient_list[0].keys():
        gradients = [g[key] for g in gradient_list]
        aggregated[key] = torch.mean(torch.stack(gradients), dim=0)
        
        # Add DP noise (simplified)
        noise = torch.randn_like(aggregated[key]) * 0.1
        aggregated[key] += noise
    
    return aggregated

def update_global_model(global_model, aggregated_gradients, lr=0.1):
    """Apply aggregated gradients to global model"""
    with torch.no_grad():
        for name, param in global_model.named_parameters():
            param.data += lr * aggregated_gradients[name]
    
    return global_model
```

### 10.6 Dashboard Anomaly Visualization

#### 10.6.1 Simplified Dashboard

**Technology:**
- React for frontend
- Recharts for time-series visualization
- Leaflet for map visualization
- Mock data for demo

**Key Features:**
- Real-time alert feed (simulated)
- Time-series chart showing symptom trends
- Map with 3 district markers (color-coded by anomaly score)
- Alert detail panel

**Dashboard Components:**

**Alert Feed:**
```jsx
function AlertFeed({ alerts }) {
    return (
        <div className="alert-feed">
            <h2>Active Alerts</h2>
            {alerts.map(alert => (
                <div key={alert.id} className={`alert alert-${alert.severity}`}>
                    <div className="alert-header">
                        <span className="severity">{alert.severity.toUpperCase()}</span>
                        <span className="timestamp">{alert.timestamp}</span>
                    </div>
                    <div className="alert-body">
                        <p><strong>Regions:</strong> {alert.regions.join(', ')}</p>
                        <p><strong>Symptoms:</strong> {alert.symptoms.join(', ')}</p>
                        <p><strong>Confidence:</strong> {(alert.confidence * 100).toFixed(0)}%</p>
                    </div>
                </div>
            ))}
        </div>
    );
}
```

**Trend Chart:**
```jsx
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend } from 'recharts';

function TrendChart({ data }) {
    return (
        <LineChart width={800} height={400} data={data}>
            <CartesianGrid strokeDasharray="3 3" />
            <XAxis dataKey="date" />
            <YAxis />
            <Tooltip />
            <Legend />
            <Line type="monotone" dataKey="fever" stroke="#ff7300" />
            <Line type="monotone" dataKey="respiratory" stroke="#387908" />
            <Line type="monotone" dataKey="gi" stroke="#8884d8" />
        </LineChart>
    );
}
```

**Map Visualization:**
```jsx
import { MapContainer, TileLayer, CircleMarker, Popup } from 'react-leaflet';

function DistrictMap({ districts }) {
    return (
        <MapContainer center={[12.0, 78.0]} zoom={8} style={{ height: '500px' }}>
            <TileLayer url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png" />
            {districts.map(district => (
                <CircleMarker
                    key={district.id}
                    center={[district.lat, district.lon]}
                    radius={20}
                    fillColor={getColorByAnomalyScore(district.anomaly_score)}
                    color="#000"
                    weight={1}
                    opacity={1}
                    fillOpacity={0.7}
                >
                    <Popup>
                        <div>
                            <h3>{district.name}</h3>
                            <p>Anomaly Score: {district.anomaly_score.toFixed(2)}</p>
                            <p>Cases: {district.cases}</p>
                        </div>
                    </Popup>
                </CircleMarker>
            ))}
        </MapContainer>
    );
}

function getColorByAnomalyScore(score) {
    if (score < 0.5) return '#00ff00';  // Green
    if (score < 0.7) return '#ffff00';  // Yellow
    if (score < 0.85) return '#ff9900';  // Orange
    return '#ff0000';  // Red
}
```

### 10.7 Demo Scenario Script

**Timeline (30-day simulation, accelerated to 5 minutes for demo):**

**Days 1-14 (Minute 0-2):**
- Normal baseline data
- All districts show typical symptom patterns
- No alerts generated
- Dashboard shows stable trends

**Days 15-17 (Minute 2-3):**
- District 1 shows respiratory symptom spike
- Local anomaly detected, alert generated
- Dashboard highlights District 1 in yellow
- Single-district alert (medium severity)

**Days 18-20 (Minute 3-4):**
- District 2 shows similar pattern (delayed)
- Spatial cluster begins to form
- Dashboard shows both districts in orange
- Regional alert generated (high severity)

**Days 21-25 (Minute 4-5):**
- District 3 joins the pattern
- Full spatial cluster confirmed
- Dashboard shows all 3 districts in red
- Critical regional alert
- Federated model retraining triggered
- Updated model distributed to nodes

**Demo Narration:**
"VitalAlert continuously monitors health data from 3 district clinics. For the first two weeks, we see normal baseline patterns. On day 15, District 1 detects an unusual spike in respiratory symptoms - the local AI model flags this as an anomaly. Two days later, District 2 shows a similar pattern. The cloud aggregation service identifies this as a spatial cluster - a potential outbreak spreading across districts. By day 21, all three districts are affected. VitalAlert has detected this outbreak 5-7 days earlier than traditional surveillance would, giving public health officials critical time to respond. The federated learning system automatically retrains the model to adapt to this new pattern, improving future detection."

### 10.8 MVP Limitations and Future Work

**MVP Limitations:**
- Only 3 simulated nodes (production: 10,000+)
- Synthetic data (production: real clinic data)
- Simplified privacy mechanisms (production: full secure aggregation)
- Local deployment only (production: distributed across geography)
- No offline operation (production: 24-48 hour offline capability)
- Simplified model (production: ensemble of advanced models)
- No integration with existing systems (production: API integration)

**Future Enhancements:**
- Full secure aggregation protocol
- Hardware deployment on Raspberry Pi
- Integration with real clinic management systems
- Advanced anomaly detection models
- Multi-disease pattern recognition
- Integration with weather and event data
- Mobile app for field workers
- Automated response recommendations
- Integration with laboratory systems
- Predictive modeling for outbreak trajectory

---

## 11. Conclusion

This design document provides a comprehensive technical blueprint for implementing VitalAlert, a privacy-preserving federated learning system for early disease outbreak detection. The architecture balances the competing demands of privacy, accuracy, scalability, and cost-effectiveness through careful design choices:

- **Privacy-First Architecture:** Federated learning ensures raw patient data never leaves local clinics, while differential privacy and secure aggregation provide mathematical privacy guarantees.

- **Scalable Cloud Infrastructure:** AWS-based architecture supports growth from pilot deployment (100 nodes) to national scale (10,000+ nodes) with predictable costs.

- **Practical Edge Deployment:** Low-cost hardware and offline operation capability enable deployment in resource-constrained rural settings.

- **Actionable Intelligence:** Real-time anomaly detection and intuitive dashboards provide public health officials with early warnings 3-7 days before traditional surveillance.

- **Hackathon-Ready MVP:** Simplified implementation demonstrates core capabilities within time constraints while maintaining architectural fidelity.

The design strictly adheres to all functional and non-functional requirements specified in the requirements document, providing a clear roadmap from MVP to production deployment.

---

**End of System Design Document**

