# Capability Pack Registry

> Version: 1.0 — 2026-04-28
> Read-only reference. Do not edit during a project session.
> To activate packs for a project, copy `ACTIVE_PACKS_TEMPLATE.md` → `project/.claude/ACTIVE_PACKS.md`.

---

## How to Use

1. Run `/pack-audit` or `pack-advisor` to get recommendations for your project.
2. Copy `ACTIVE_PACKS_TEMPLATE.md` to your project's `.claude/ACTIVE_PACKS.md`.
3. Check the packs recommended for your work.
4. When prompting Claude, say: "Active packs: [list]" or reference your `ACTIVE_PACKS.md`.

---

## Pack Index

| # | Pack Name | Purpose | Default |
|---|-----------|---------|---------|
| 1 | Orchestration | Multi-domain workflow coordination | ✅ On |
| 2 | Data + Quality | Data trustworthiness before analysis | ✅ On |
| 3 | Quant / Math / Stats | Statistical and mathematical analysis | Optional |
| 4 | Modeling + ML | Prediction, pattern discovery, explainability | Optional |
| 5 | Computer Vision + 3D | Camera/video/depth/3D perception | Optional |
| 6 | Insight Engine | Ranked, explainable business insights | Optional |
| 7 | Decision + Simulation | Recommended actions from insights | Optional |
| 8 | Product / SaaS UX | Analytics embedded in usable product | Optional |
| 9 | Reporting + Executive Output | Business-facing summaries and outputs | Optional |
| 10 | Governance / Validation / Red-Team | Prevent false confidence and unsafe actions | ✅ On with any quant/ML/CV |
| 11 | Automation + Deployment | Ship, test, and maintain safely | Optional |
| 12 | Memory + Learning Loop | Product improvement over time | Optional |
| E | Experimental / Research | Cutting-edge research techniques | Off by default — explicit only |

---

## Pack Definitions

---

### 1. Orchestration Pack

**Purpose**: Coordinate complex multi-domain workflows across agents, phases, and packs.

**When to activate**: Any project with multiple analysis stages, multiple data sources, or multiple output types.

**Capabilities**:
- Master orchestration across pack boundaries
- Task planning and phase sequencing
- Agent routing and handoff
- Workflow state management
- Project phase detection (exploration / modeling / validation / shipping)
- Pack selection and activation recommendations
- Dependency graph for analysis steps
- Resumable workflow checkpointing

**Pairs well with**: All packs. This is the coordination layer.

**Do not use if**: Single-purpose script or one-off analysis.

---

### 2. Data + Quality Pack

**Purpose**: Establish data trustworthiness before any analysis, modeling, or reporting.

**When to activate**: Any project that ingests, transforms, or analyzes data. Should always precede ML or Quant packs.

**Capabilities**:
- Multi-source data ingestion patterns
- Schema detection and drift alerting
- Missingness analysis (MCAR / MAR / MNAR classification)
- Duplicate record detection and deduplication
- Grain detection (what does one row represent?)
- Join validation (fan-out detection, key integrity)
- Metric definition audits (is "revenue" the same everywhere?)
- Tracking taxonomy audits (event names, properties, gaps)
- Data lineage tracing
- Aggregation validation (pre/post aggregate consistency)
- Outlier and distribution shift detection
- Data freshness and staleness checks

**Risk flag**: If ML or Quant work is proceeding without this pack active, treat that as a high-priority risk. Garbage in, garbage out applies at every sophistication level.

**Pairs well with**: Quant, Modeling + ML, Governance.

---

### 3. Quant / Math / Stats Pack

**Purpose**: Rigorous statistical and mathematical analysis.

**When to activate**: Hypothesis testing, causal claims, time series, forecasting, experimental design, optimization.

**Capabilities**:
- Linear and logistic regression; regression diagnostics
- Generalized Linear Models (GLMs) — Poisson, negative binomial, gamma
- Hierarchical / multilevel models
- Bayesian modeling and posterior inference
- Causal inference: DiD, RDD, IV, PSM, synthetic control
- Econometric frameworks
- Experimental design: power analysis, randomization, stratification
- A/B and multivariate testing with correction for multiple comparisons
- Time series: ARIMA, SARIMA, ETS, STL decomposition
- Forecasting: probabilistic forecasts, prediction intervals
- Mathematical optimization: LP, ILP, convex, gradient-based
- Linear algebra: matrix decompositions, eigenanalysis
- Numerical methods: root-finding, integration, differentiation
- Monte Carlo simulation and variance reduction techniques
- Uncertainty estimation and propagation
- Signal processing: FFT, filtering, spectral analysis
- Differential equations and system dynamics
- Sensitivity analysis

**Hard rule**: Always pair with Governance/Validation pack. Quantitative results without validation are liabilities.

---

### 4. Modeling + ML Pack

**Purpose**: Prediction, pattern discovery, latent structure, and explainable ML.

**When to activate**: Supervised prediction tasks, unsupervised exploration, segmentation, anomaly detection, feature analysis.

**Capabilities**:
- Supervised ML: classification and regression (tree-based, linear, neural)
- Unsupervised ML: dimensionality reduction (PCA, UMAP, t-SNE)
- Clustering: k-means, HDBSCAN, hierarchical, Gaussian mixture
- Embedding generation and management
- Feature engineering: encoding, interaction terms, binning, target encoding
- Model comparison and selection frameworks
- Cross-validation: stratified, time-series-aware, grouped
- Leakage detection: temporal leakage, target leakage, proxy features
- Explainability: SHAP values, LIME, partial dependence, ICE plots
- Latent variable discovery
- Anomaly detection: isolation forests, autoencoders, statistical baselines
- Behavioral segmentation and persona modeling
- Model calibration and reliability

**Hard rule**: Leakage detection is not optional. Always run it. Always pair with Governance.

---

### 5. Computer Vision + 3D Pack

**Purpose**: Camera and video intelligence, depth perception, real-world measurement, and 3D spatial reasoning.

**When to activate**: Any project involving images, video, cameras, spatial data, or physical measurement.

**Capabilities**:
- Object detection: YOLO family (v8/v9/v10/v11), RT-DETR, DINO variants
- Transformer-based detection: RF-DETR and successors
- Instance segmentation: Mask R-CNN, SAM, SAM2
- Semantic segmentation: DeepLab, SegFormer
- Pose estimation: 2D (OpenPose, ViTPose), 3D body
- Multi-object tracking: ByteTrack, StrongSORT, BoT-SORT
- Monocular and stereo depth estimation
- Camera calibration: intrinsics (checkerboard, ArUco), extrinsics
- Real-world measurement from single camera via homography
- Homography estimation, perspective geometry, bird's-eye-view projection
- SLAM and visual odometry
- 3D reconstruction: NeRF, 3D Gaussian Splatting
- Point cloud processing: segmentation, registration, filtering
- Synthetic data generation for CV training
- CV model evaluation: mAP, mAR, confusion matrices, failure mode analysis
- Edge deployment: ONNX, TensorRT, OpenVINO INT8 quantization
- Browser/WebGL deployment for CV inference

**Domain context**: The Janus Demo project (visual line counter, zone editor, 3D world-space model) is a primary consumer of this pack.

---

### 6. Insight Engine Pack

**Purpose**: Turn analysis outputs into ranked, explainable, actionable business insights.

**When to activate**: Any project where the goal is to surface *what matters* from data, not just produce metrics.

**Capabilities**:
- Automated insight generation from analysis outputs
- Anomaly explanation: not just "what" but "why this is surprising"
- Root-cause hypothesis generation with confidence scoring
- Driver decomposition: which factors drove a metric change
- Segment contribution analysis: which cohorts explain aggregate movement
- Metric relationship mapping (correlation, lead/lag, directionality)
- Metric contradiction detection: conflicting signals flagged proactively
- Latent signal detection: patterns not explicitly queried
- Alternative explanation generation to avoid confirmation bias
- Evidence summarization for each insight
- Insight scoring and ranking by business impact
- Insight deduplication and clustering

**Pairs well with**: Decision + Simulation, Reporting + Executive Output.

---

### 7. Decision + Simulation Pack

**Purpose**: Turn insights into recommended actions, with uncertainty and constraint awareness.

**When to activate**: When the project needs to recommend actions, not just describe findings.

**Capabilities**:
- What-if simulation for business levers
- Counterfactual analysis: "What would have happened if..."
- Scenario modeling: best/base/worst with probability weighting
- Business constraint modeling (budget, capacity, regulatory)
- Budget and resource allocation optimization
- Risk/reward modeling and expected value calculation
- ROI estimation with confidence bounds
- Action ranking by expected impact under constraints
- Policy simulation across time horizons
- Bayesian decision analysis and value of information
- Reinforcement-learning-inspired allocation (only when appropriate — not a default)
- Decision audit trail generation

**Hard rule**: Always include uncertainty bounds. Never present a single-point estimate as a decision.

---

### 8. Product / SaaS UX Pack

**Purpose**: Translate advanced analytics capabilities into a product humans can actually use.

**When to activate**: When building or designing the user-facing layer of an analytics or AI product.

**Capabilities**:
- Insight Feed design: ranked, filterable, dismissible
- Insight Detail View: evidence, alternatives, confidence, actions
- What-if Simulator UI: lever controls, outcome preview, constraint display
- Metric Graph Explorer: interactive relationship visualization
- Executive Mode: simplified, high-signal-only view
- Dashboard UX: information hierarchy, progressive disclosure
- Investigation workflow design: guided root-cause exploration
- Onboarding design: first-session value demonstration
- User trust UX: uncertainty display, data freshness, source transparency
- Feature prioritization frameworks (MoSCoW, RICE, ICE for analytics features)
- Pricing and packaging analysis for analytics SaaS

**Pairs well with**: Insight Engine, Reporting.

---

### 9. Reporting + Executive Output Pack

**Purpose**: Convert complex analysis into polished, business-facing written and visual outputs.

**When to activate**: When findings must be communicated to non-technical stakeholders.

**Capabilities**:
- Executive summary generation: 1-page, metric-led, action-oriented
- Monthly business review (MBR) frameworks and templates
- Board and investor-style summaries
- Automated narrative commentary on metric movements
- Deck and report generation with structured sections
- Chart annotation: title, subtitle, callouts, annotations for key events
- Recommended action memos: structured reasoning + ask
- Plain-English narrative from quantitative findings
- Audience calibration: analyst vs. VP vs. board

---

### 10. Governance / Validation / Red-Team Pack

**Purpose**: Prevent false confidence, bad conclusions, and unsafe actions from entering production.

**When to activate**: Always alongside Quant, ML, or CV packs. Non-negotiable.

**Capabilities**:
- Model validation: held-out test sets, temporal validation, distribution shift checks
- Assumption auditing for statistical models
- Sample size adequacy checks and power warnings
- Multiple comparisons correction (Bonferroni, BH, permutation)
- P-hacking and HARKing detection
- Causal claim warnings (correlation ≠ causation gates)
- Data leakage checks at train/test boundary
- Tracking artifact detection (self-referential metrics, instrumentation bias)
- Uncertainty quantification and propagation
- CV calibration uncertainty (camera, homography, measurement error bounds)
- Physical measurement uncertainty (lens distortion, pixel resolution limits)
- Model red-team review: adversarial input testing, edge case probing
- Trust scoring for insight outputs
- Rollback and safety review before deploying model-driven decisions

**Hard rule**: This pack is never optional when Quant, ML, or CV packs are active.

---

### 11. Automation + Deployment Pack

**Purpose**: Ship, test, and maintain the system safely.

**When to activate**: Any project approaching production deployment.

**Capabilities**:
- GitHub Actions workflow design (CI/CD pipelines)
- Vercel deployment patterns (see Vercel knowledge base)
- Multi-stage CI/CD: build → test → staging → production
- Playwright E2E test automation
- Unit and integration test scaffolding
- Smoke test suites for post-deploy validation
- Security checks: dependency audits, secret scanning, OWASP basics
- Environment variable management (`.env`, Vercel env, secrets managers)
- Rollback planning and feature flagging
- Release notes generation from git history
- Production monitoring: health checks, alerting, uptime

---

### 12. Memory + Learning Loop Pack

**Purpose**: Make the product improve over time through structured feedback and performance tracking.

**When to activate**: When the product makes recommendations, predictions, or surfaces insights that should be validated against real outcomes.

**Capabilities**:
- Decision memory: log what was recommended and why
- Insight history: track what was surfaced, when, and to whom
- Recommendation tracking: was the recommendation acted on?
- Expected vs. actual impact measurement
- User feedback capture and structuring
- Ignored insight tracking: signals that were dismissed repeatedly
- Successful action memory: what interventions worked, in what contexts
- Model performance drift tracking over time
- Organizational knowledge capture: domain facts that improve future analysis

---

### E. Experimental / Research Pack

**Default: OFF. Activate explicitly only.**

**Purpose**: Advanced research-grade techniques for projects with clear scientific computing or research requirements.

**When to activate**: Only when the project explicitly requires research-grade methods that have no practical alternative. Do not activate because it sounds impressive or because a technique is mentioned in passing.

**Strong activation signals**:
- Causal discovery from observational data (not just causal inference)
- Graph-structured data that standard ML cannot model
- Simulation of physical or economic systems with differential equations
- Probabilistic programming for custom generative models
- Reinforcement learning for sequential decision-making (not just allocation heuristics)

**Capabilities**:
- Quantum-inspired optimization (annealing heuristics, QAOA approximations)
- Advanced MCMC sampling: HMC, NUTS, SMC
- Graph neural networks: GCN, GAT, GraphSAGE, heterogeneous graphs
- Causal discovery algorithms: PC, FCI, LiNGAM, NOTEARS
- Reinforcement learning: policy gradient, Q-learning, actor-critic
- Agent council architectures for multi-agent decision systems
- Digital twin modeling and system emulation
- Physics-inspired simulation: agent-based models, cellular automata
- Differentiable simulation for gradient-based physical optimization
- Probabilistic programming: Stan, Pyro, NumPyro

**Warning**: Each technique in this pack carries significant complexity, data requirements, and interpretation risk. Governance/Validation pack is mandatory if this pack is active. Never combine with premature projects.
