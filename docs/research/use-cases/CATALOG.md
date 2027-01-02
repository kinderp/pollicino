# PollicinoNet use-case catalog

Current compact index of the concrete PollicinoNet use cases. The detailed per-use-case files are authoritative for scenario, privacy/security and validation constraints.

Core rules remain unchanged:

- do not modify the frozen LoRa PHY as part of use-case work;
- keep `DISCOVERY`, `EXACT` and `SEMANTIC` as information contracts, not radio technologies;
- prefer LoRa for compact discovery/control and richer bearers for bulk data;
- do not claim physical range, reliability, airtime, energy or coverage results without real measurements;
- treat emergency/safety scenarios as controlled experiments until independently validated;
- protect identity, location, content metadata and authorization at the application layer.

Last synchronized: **2027-01-02** (UC-001–UC-456 contiguous on this research branch; documentation proposals, not implemented claims).

| ID | Use case | Short purpose |
|---|---|---|
| [UC-001](uc-001-student-knowledge-ferry.md) | Student Knowledge Ferry | move knowledge between disconnected school/home/town islands |
| [UC-002](uc-002-signed-community-bulletin.md) | Signed Community Bulletin / civil-protection drill | resilient small authoritative messages |
| [UC-003](uc-003-rural-sensor-courier.md) | Rural Sensor Courier | collect sensor data without permanent backhaul |
| [UC-004](uc-004-offline-ai-artifact-distribution.md) | Offline AI Artifact Distribution | move models/datasets across intermittent links |
| [UC-005](uc-005-mobile-gateway-uav-vehicle.md) | Mobile Gateway / UAV / vehicle | use moving nodes when fixed nodes have no end-to-end path |
| [UC-006](uc-006-raiatea-document-capsules.md) | Raiatea Document Capsules | exact versioned document distribution |
| [UC-007](uc-007-edge-ai-event-scout.md) | Edge AI Event Scout | send interesting events rather than raw streams |
| [UC-008](uc-008-network-observatory-contact-graph.md) | Privacy-Preserving Network Observatory | learn real contact opportunities and relay value |
| [UC-009](uc-009-signed-firmware-config-ferry.md) | Signed Firmware and Configuration Ferry | maintain isolated sensors/robots safely |
| [UC-010](uc-010-robot-mission-mailbox.md) | Robot Mission Mailbox | asynchronous jobs for intermittently connected robots |
| [UC-011](uc-011-dnatrace-encounter-capsules.md) | DNATrace Encounter Capsules | pseudonymous offline discovery with later consent |
| [UC-012](uc-012-opportunistic-backup-restore.md) | Opportunistic Backup and Restore | exact P2P recovery across intermittent nodes |
| [UC-013](uc-013-field-report-evidence-capsules.md) | Field Report and Evidence Capsules | return signed observations/evidence from disconnected teams |
| [UC-014](uc-014-opportunistic-capability-compute-exchange.md) | Opportunistic Capability and Compute Exchange | discover/use compute, storage and connectivity across partitions |
| [UC-015](uc-015-partition-tolerant-resource-ledger.md) | Partition-Tolerant Resource Ledger | reconcile inventory, requests and reservations offline |
| [UC-016](uc-016-federated-adapter-round-courier.md) | Federated Adapter Round Courier | coordinate AI updates across intermittent clients |
| [UC-017](uc-017-offline-map-tile-ferry.md) | Offline Map and Route Tile Ferry | keep useful map subsets available without Internet |
| [UC-018](uc-018-erasure-coded-content-swarm.md) | Erasure-Coded Content Swarm | reconstruct content from partial carriers |
| [UC-019](uc-019-offline-trust-revocation-ferry.md) | Offline Trust Epoch and Revocation Ferry | propagate revocation/key-rotation state |
| [UC-020](uc-020-trusted-time-checkpoint-ferry.md) | Trusted Time Checkpoint Ferry | carry freshness/expiry evidence without permanent time service |
| [UC-021](uc-021-threshold-sealed-sensitive-courier.md) | Threshold-Sealed Sensitive Courier | transport sensitive content without giving carriers plaintext authority |
| [UC-022](uc-022-multi-witness-event-corroboration.md) | Multi-Witness Event Corroboration | corroborate noisy sensor/edge claims |
| [UC-023](uc-023-delay-tolerant-private-mailbox.md) | Delay-Tolerant Private Mailbox | private asynchronous messaging across disconnected groups |
| [UC-024](uc-024-content-need-rendezvous.md) | Content-Need Rendezvous / Interest Ferry | request content without knowing its current holder |
| [UC-025](uc-025-scheduled-mobility-backbone.md) | Scheduled Mobility Backbone | exploit recurring contact opportunities |
| [UC-026](uc-026-delegated-offline-action-ticket.md) | Delegated Offline Action Ticket | authorize one narrow offline action |
| [UC-027](uc-027-post-event-vibration-log-courier.md) | Post-Event Vibration / Structural Log Courier | announce events now and retrieve high-rate evidence later |
| [UC-028](uc-028-offline-collaborative-notebook.md) | Offline Collaborative Notebook | converge concurrent human edits after partitions |
| [UC-029](uc-029-opportunistic-software-dependency-cache.md) | Opportunistic Software Dependency Cache | reconstruct dev environments from nearby caches |
| [UC-030](uc-030-privacy-preserving-muster-checkin.md) | Privacy-Preserving Muster / Safety Check-In | delayed checkpoint presence without continuous tracking |
| [UC-031](uc-031-sensor-calibration-provenance-ferry.md) | Sensor Calibration and Provenance Ferry | keep calibration/evidence bound to sensor measurements |
| [UC-032](uc-032-active-learning-label-courier.md) | Active-Learning Label Courier | spend annotation/network effort on informative samples |
| [UC-033](uc-033-secure-rich-bearer-handoff-bootstrap.md) | Secure Rich-Bearer Handoff Bootstrap | securely switch from LoRa discovery to BLE/Wi-Fi/LAN transfer |
| [UC-034](uc-034-raiatea-query-to-data-search-courier.md) | Raiatea Query-to-Data Search Courier | move queries to corpora instead of moving whole corpora |
| [UC-035](uc-035-federated-sketch-aggregate-courier.md) | Federated Sketch / Aggregate Courier | compute useful aggregates without forwarding every raw record |
| [UC-036](uc-036-proactive-integrity-scrub-repair-swarm.md) | Proactive Integrity Scrub and Repair Swarm | find and repair latent corruption before restore time |
| [UC-037](uc-037-privacy-safe-mobile-environmental-transect.md) | Privacy-Safe Mobile Environmental Transect | gain coarse spatial sensor coverage without retaining trajectories |
| [UC-038](uc-038-edge-model-evaluation-round.md) | Edge Model Evaluation Round | compare exact model/runtime behavior across intermittent devices |
| [UC-039](uc-039-offline-vulnerability-advisory-exposure-census.md) | Offline Vulnerability Advisory and Exposure Census | propagate advisories and learn which offline nodes are affected |
| [UC-040](uc-040-mobility-aware-prefetch-replica-placement.md) | Mobility-Aware Prefetch and Replica Placement | place replicas before likely future demand/contacts |
| [UC-041](uc-041-pop-up-offline-classroom-hotspot.md) | Pop-Up Offline Classroom Hotspot | expose nearby cached knowledge as a temporary local service |
| [UC-042](uc-042-physical-asset-chain-of-custody.md) | Physical Asset Chain-of-Custody Courier | preserve signed custody events while assets move physically |
| [UC-043](uc-043-opportunistic-local-exchange-reuse-marketplace.md) | Opportunistic Local Exchange and Reuse Marketplace | match needs/offers for reusable physical goods |
| [UC-044](uc-044-offline-git-repository-patch-ferry.md) | Offline Git Repository and Patch Ferry | move exact source-control history without a live forge |
| [UC-045](uc-045-buffer-aware-mobile-data-harvester.md) | Buffer-Aware Mobile Data Harvester | choose what to collect first during short contacts |
| [UC-046](uc-046-raiatea-answer-capsule-edge-rag.md) | Raiatea Answer Capsule / Offline Edge RAG | return compact source-bound answers with exact evidence refs |
| [UC-047](uc-047-digital-to-physical-fabrication-job-courier.md) | Digital-to-Physical Fabrication Job Courier | discover/queue safe fabrication and later receive physical output |
| [UC-048](uc-048-offline-verifiable-credential-entitlement-ferry.md) | Offline Verifiable Credential and Entitlement Ferry | verify narrow entitlements while disconnected |
| [UC-049](uc-049-dynamic-route-condition-access-map.md) | Dynamic Route Condition and Access Map | propagate fresh/conflicting passability state |
| [UC-050](uc-050-pseudonymous-lost-found-encounter-trail.md) | Pseudonymous Lost-and-Found Encounter Trail | recover tagged objects without continuous tracking |
| [UC-051](uc-051-delay-tolerant-anonymous-classroom-ballot.md) | Delay-Tolerant Anonymous Classroom Survey / Ballot | converge a low-stakes private poll across partitions |
| [UC-052](uc-052-islanded-microgrid-energy-budget-coordination.md) | Islanded Microgrid Energy Budget and Flexible-Load Coordination | coordinate harmless flexible loads under intermittent energy/connectivity |
| [UC-053](uc-053-delay-tolerant-sensor-tasking-sampling-campaign.md) | Delay-Tolerant Sensor Tasking and Sampling Campaign | send bounded observation requests to disconnected sensors |
| [UC-054](uc-054-offline-assignment-submission-feedback-courier.md) | Offline Assignment Submission and Feedback Courier | preserve submission/receipt/feedback state across partitions |
| [UC-055](uc-055-opportunistic-transit-disruption-arrival-relay.md) | Opportunistic Transit Disruption and Arrival Relay | propagate fresh transit status without continuous connectivity |
| [UC-056](uc-056-consent-bound-data-donation-dataset-provenance.md) | Consent-Bound Data Donation and Dataset Provenance Courier | keep consent/purpose/provenance attached to delayed contributions |
| [UC-057](uc-057-model-to-data-edge-inference-courier.md) | Model-to-Data Edge Inference Courier | move approved analysis toward private/local data |
| [UC-058](uc-058-floating-local-service-state-handoff.md) | Floating Local Service and State Handoff | migrate a small local service and exact state between hosts |
| [UC-059](uc-059-mutual-aid-skill-service-rendezvous.md) | Mutual-Aid Skill and Service Rendezvous | match human skills/help needs without a permanent directory |
| [UC-060](uc-060-visual-survey-imagery-evidence-ferry.md) | Visual Survey and Imagery Evidence Ferry | announce visual evidence now and retrieve large imagery later |
| [UC-061](uc-061-named-computation-result-cache.md) | Named Computation and Result Cache | reuse exact deterministic results across sparse edge nodes |
| [UC-062](uc-062-offline-diagnostics-crash-capsule.md) | Offline Diagnostics and Crash Capsule | debug distributed nodes without continuous telemetry |
| [UC-063](uc-063-spectrum-occupancy-interference-survey-ferry.md) | Spectrum Occupancy and Interference Survey Ferry | collect delay-tolerant RF-environment observations separate from contact traces |
| [UC-064](uc-064-offline-transparency-gossip-equivocation-detection.md) | Offline Transparency Gossip and Equivocation Detection | detect inconsistent signed histories through delayed checkpoint gossip |
| [UC-065](uc-065-federated-multi-corpus-search-rank-merge-courier.md) | Federated Multi-Corpus Search and Rank-Merge Courier | query multiple disconnected corpora and merge provenance-preserving results |
| [UC-066](uc-066-pseudonymous-separated-group-reunification-drill.md) | Pseudonymous Separated-Group Reunification Drill | reconcile synthetic separated-group status with strict privacy |
| [UC-067](uc-067-signed-offline-service-name-directory-ferry.md) | Signed Offline Service Name Directory Ferry | map stable service names to exact authenticated identities while disconnected |
| [UC-068](uc-068-offline-device-enrollment-identity-bootstrap.md) | Offline Device Enrollment and Identity Bootstrap | securely introduce/reset student boards without a live registrar path |
| [UC-069](uc-069-staged-firmware-rollout-health-evidence-ferry.md) | Staged Firmware Rollout and Health-Evidence Ferry | phase updates, collect health evidence and propagate pause/abort state |
| [UC-070](uc-070-physical-energy-mule-charging-rendezvous.md) | Physical Energy Mule and Charging Rendezvous | coordinate safe low-voltage energy delivery by human/vehicle carriers |
| [UC-071](uc-071-multi-party-quorum-approval-courier.md) | Multi-Party Quorum Approval Courier | collect M-of-N or ordered approvals for one exact offline action |
| [UC-072](uc-072-edge-model-drift-distribution-shift-scout.md) | Edge Model Drift and Distribution-Shift Scout | ferry compact drift warnings before requesting raw evidence |
| [UC-073](uc-073-demand-aware-mobile-courier-route-planner.md) | Demand-Aware Mobile Courier Route Planner | choose the next useful checkpoint from current needs, backlog and expected contacts |
| [UC-074](uc-074-adaptive-sensor-duty-cycle-sampling-policy-ferry.md) | Adaptive Sensor Duty-Cycle and Sampling Policy Ferry | adapt safe sensing profiles as energy, backlog and signal dynamics change |
| [UC-075](uc-075-offline-multi-robot-task-auction-mission-handoff.md) | Offline Multi-Robot Task Auction and Mission Handoff | allocate tasks among intermittent workers and re-auction failed assignments |
| [UC-076](uc-076-artifact-usage-policy-license-envelope-ferry.md) | Artifact Usage-Policy and License Envelope Ferry | bind exact cached artifacts to versioned usage-policy decisions |
| [UC-077](uc-077-deletion-tombstone-retention-expiry-ferry.md) | Deletion Tombstone and Retention-Expiry Ferry | propagate deletion/expiry so stale replicas cannot resurrect old content |
| [UC-078](uc-078-deadline-aware-opportunistic-edge-task-offloading.md) | Deadline-Aware Opportunistic Edge Task Offloading | choose local execution versus delayed edge offload under deadline/contact uncertainty |
| [UC-079](uc-079-intermittent-computation-checkpoint-resume-courier.md) | Intermittent Computation Checkpoint and Resume Courier | preserve in-progress compute across reboot, power loss and delayed migration |
| [UC-080](uc-080-condition-bound-physical-asset-history-courier.md) | Condition-Bound Physical Asset History Courier | keep temperature/humidity/shock evidence attached to a moving asset across partitions |
| [UC-081](uc-081-offline-distributed-ci-test-farm-courier.md) | Offline Distributed CI / Test Farm Courier | run exact commit/test jobs on intermittently connected heterogeneous workers |
| [UC-082](uc-082-threshold-guardian-offline-identity-recovery.md) | Threshold Guardian Offline Identity Recovery | recover a lost device identity through delayed M-of-N guardian approvals and explicit old-key revocation |
| [UC-083](uc-083-delay-tolerant-topic-subscription-change-notification-ferry.md) | Delay-Tolerant Topic Subscription and Change-Notification Ferry | deliver future topic updates across partitions without a permanent broker |
| [UC-084](uc-084-multi-robot-map-fragment-pose-graph-ferry.md) | Multi-Robot Map Fragment and Pose-Graph Ferry | discover and selectively exchange exact mapping fragments across intermittent robot contacts |
| [UC-085](uc-085-compatible-ai-model-variant-negotiation-distribution.md) | Compatible AI Model Variant Negotiation and Distribution | resolve a capability request to one exact runnable model variant under device/policy constraints |
| [UC-086](uc-086-delay-tolerant-multi-sensor-event-localization.md) | Delay-Tolerant Multi-Sensor Event Localization | combine delayed sensor observations to estimate a coarse event origin with explicit uncertainty |
| [UC-087](uc-087-offline-device-attestation-evidence-ferry.md) | Offline Device Attestation Evidence Ferry | carry measured-state evidence/results between attesters, verifiers and relying parties while disconnected |
| [UC-088](uc-088-delay-tolerant-web-api-fetch-courier.md) | Delay-Tolerant Web / API Fetch Courier | let an offline node request one bounded public Internet resource through a later gateway contact |
| [UC-089](uc-089-stateful-alarm-acknowledgement-escalation-courier.md) | Stateful Alarm Acknowledgement and Escalation Courier | preserve exact alarm/ack/clear/escalation state across partitions |
| [UC-090](uc-090-privacy-preserving-after-the-fact-witness-discovery.md) | Privacy-Preserving After-the-Fact Witness Discovery | move a bounded post-event query to private local histories and return only opt-in matches |
| [UC-091](uc-091-backup-retrievability-audit-challenge-courier.md) | Backup Retrievability Audit Challenge Courier | audit exact remote backup replicas with delayed compact challenge/response evidence |
| [UC-092](uc-092-opportunistic-internet-reachability-backhaul-observatory.md) | Opportunistic Internet Reachability and Backhaul Observatory | measure Internet/partial reachability from many intermittent vantage points and ferry summaries independently |
| [UC-093](uc-093-causal-event-timeline-reconstruction-ferry.md) | Causal Event Timeline Reconstruction Ferry | reconstruct happened-before/concurrent relationships from delayed distributed event fragments |
| [UC-094](uc-094-historical-sensor-query-to-data-courier.md) | Historical Sensor Query-to-Data Courier | move bounded historical queries to sensor archives instead of centralizing raw time series |
| [UC-095](uc-095-volunteer-relay-budget-fair-share-courier.md) | Volunteer Relay Budget and Fair-Share Courier | honor volunteer storage/energy/privacy budgets while preventing persistent flow starvation |
| [UC-096](uc-096-independent-reproducible-build-attestation-courier.md) | Independent Reproducible Build Attestation Courier | compare independently rebuilt exact artifacts through delayed provenance/digest evidence |
| [UC-097](uc-097-distributed-experiment-campaign-evidence-pack-courier.md) | Distributed Experiment Campaign and Evidence-Pack Courier | coordinate exact physical experiments and preserve result/evidence provenance across disconnected nodes |
| [UC-098](uc-098-delivery-provenance-relay-contribution-receipts.md) | Delivery Provenance and Relay-Contribution Receipts | record bounded bundle-progress evidence and actual relay contribution without turning it into student tracking |
| [UC-099](uc-099-raiatea-offline-document-ingestion-derived-artifact-courier.md) | Raiatea Offline Document Ingestion and Derived-Artifact Courier | derive OCR/chunks/embeddings/index artifacts across intermittent workers with exact source lineage |
| [UC-100](uc-100-privacy-preserving-demand-sketch-cache-rebalancing.md) | Privacy-Preserving Demand Sketch and Cache Rebalancing | exchange compact demand summaries to improve replica/eviction choices without central request histories |
| [UC-101](uc-101-distributed-ai-disagreement-scout-adjudication-courier.md) | Distributed AI Disagreement Scout and Adjudication Courier | use compact multi-model disagreement to select which samples need richer evidence or review |
| [UC-102](uc-102-opportunistic-groupcast-coverage-anti-entropy-campaign.md) | Opportunistic Groupcast Coverage and Anti-Entropy Campaign | spread one exact signed object to many intermittent nodes with bounded duplicates and explicit coverage evidence |
| [UC-103](uc-103-adaptive-temporary-relay-placement-coverage-gap-trial-planner.md) | Adaptive Temporary Relay Placement and Coverage-Gap Trial Planner | rank safe temporary relay checkpoints from measured evidence, then validate them physically |
| [UC-104](uc-104-exact-version-delta-artifact-ferry.md) | Exact Version-Delta Artifact Ferry | move a verified delta when the receiver already has the exact base artifact |
| [UC-105](uc-105-offline-threat-indicator-match-incident-triage-courier.md) | Offline Threat-Indicator Match and Incident-Triage Courier | send defensive indicators to local logs and return bounded triage before richer evidence |
| [UC-106](uc-106-signed-multilingual-emergency-bulletin-derivation-ferry.md) | Signed Multilingual Emergency Bulletin Derivation Ferry | preserve one authoritative bulletin while ferrying provenance-bound translations and accessible derivatives |
| [UC-107](uc-107-freshness-aware-offline-cache-revalidation-ferry.md) | Freshness-Aware Offline Cache Revalidation Ferry | make stale/fresh/unknown cache state explicit and revalidate compactly before retransferring content |
| [UC-108](uc-108-queue-pressure-backpressure-admission-control-courier.md) | Queue-Pressure Backpressure and Admission-Control Courier | propagate coarse downstream pressure so upstream nodes can defer, refuse or reroute before buffers overflow |
| [UC-109](uc-109-durability-aware-replica-retirement-safe-cache-gc.md) | Durability-Aware Replica Retirement and Safe Cache GC | reclaim cache space without silently retiring the last useful valid replicas or shard set |
| [UC-110](uc-110-near-duplicate-visual-evidence-dataset-representative-ferry.md) | Near-Duplicate Visual Evidence and Dataset Representative Ferry | exchange compact similarity evidence so large media/dataset transfers can prioritize representatives without losing exact provenance |
| [UC-111](uc-111-privacy-gated-local-redaction-egress-courier.md) | Privacy-Gated Local Redaction and Egress Courier | create a policy-bound reduced-disclosure derivative locally before data reaches Internet/cloud gateways |
| [UC-112](uc-112-cross-contact-resumable-large-object-transfer.md) | Cross-Contact Resumable Large-Object Transfer | persist verified partial progress so one exact object can complete across repeated interrupted rich-bearer encounters |
| [UC-113](uc-113-sensor-maintenance-ticket-repair-evidence-courier.md) | Sensor Maintenance Ticket and Repair-Evidence Courier | carry fault tickets to maintainers and return exact repair/inspection state across intermittent links |
| [UC-114](uc-114-privacy-preserving-dataset-overlap-contamination-audit.md) | Privacy-Preserving Dataset Overlap and Contamination Audit | compare distributed train/eval/benchmark corpora with compact fingerprints before revealing full data |
| [UC-115](uc-115-raiatea-schema-ontology-mapping-courier.md) | Raiatea Schema and Ontology Mapping Courier | exchange versioned mappings so disconnected corpora can interpret equivalent metadata consistently |
| [UC-116](uc-116-citizen-science-observation-verification-courier.md) | Citizen-Science Observation Verification Courier | ferry compact field claims first and request rich evidence only for uncertain or interesting observations |
| [UC-117](uc-117-offline-data-quality-rule-validation-report-ferry.md) | Offline Data-Quality Rule and Validation-Report Ferry | move exact validation rules to local data and return compact quality evidence instead of centralizing raw records |
| [UC-118](uc-118-delay-tolerant-digital-twin-state-reconciliation.md) | Delay-Tolerant Digital Twin State Reconciliation | keep physical-device state useful under partitions by making version, freshness and uncertainty explicit |
| [UC-119](uc-119-offline-media-provenance-content-credentials-courier.md) | Offline Media Provenance / Content Credentials Courier | carry verifiable provenance/derivation metadata separately from large media assets |
| [UC-120](uc-120-derived-artifact-invalidation-recompute-courier.md) | Derived-Artifact Invalidation and Recompute Courier | propagate dependency-aware stale state so Raiatea/AI derivatives are recomputed from exact current inputs |
| [UC-121](uc-121-offline-structured-form-case-file-reconciliation.md) | Offline Structured Form and Case-File Reconciliation Courier | merge concurrent field-level offline records while preserving explicit conflicts and provenance |
| [UC-122](uc-122-offline-collaborative-geospatial-feature-editing.md) | Offline Collaborative Geospatial Feature Editing and Conflict Merge | reconcile concurrent vector-map edits without losing geometry validity, provenance or unresolved conflicts |
| [UC-123](uc-123-opportunistic-clock-offset-drift-calibration-ferry.md) | Opportunistic Clock Offset/Drift Calibration Ferry | carry relative clock offset/drift quality so delayed traces can preserve explicit timing uncertainty |
| [UC-124](uc-124-contact-aware-multi-bearer-transfer-policy-courier.md) | Contact-Aware Multi-Bearer Transfer Policy Courier | choose LoRa/BLE/Wi-Fi/Internet/physical carry per transfer using size, contact and resource constraints |
| [UC-125](uc-125-delay-tolerant-cross-sensor-correlation-join-query.md) | Delay-Tolerant Cross-Sensor Correlation and Join Query | join bounded candidates from multiple disconnected sensor archives before fetching raw evidence |
| [UC-126](uc-126-distributed-dataset-snapshot-watermark-barrier-courier.md) | Distributed Dataset Snapshot and Watermark Barrier Courier | seal a reproducible multi-source dataset cut from explicit local snapshots/watermarks |
| [UC-127](uc-127-edge-ai-inference-replay-provenance-capsule.md) | Edge AI Inference Replay and Provenance Capsule | bind an AI output to exact model/input/runtime metadata and later test whether it can be replayed |
| [UC-128](uc-128-future-contact-capacity-reservation-transfer-appointment-courier.md) | Future Contact Capacity Reservation and Transfer-Appointment Courier | reserve bounded capacity on expected future contacts before scarce rich-bearer windows begin |
| [UC-129](uc-129-intermittent-edge-workflow-dag-service-chain-courier.md) | Intermittent Edge Workflow DAG and Service-Chain Courier | execute dependency-aware multi-stage workflows across intermittently connected heterogeneous workers |
| [UC-130](uc-130-cross-artifact-content-defined-chunk-deduplication-ferry.md) | Cross-Artifact Content-Defined Chunk Deduplication Ferry | reuse identical chunks across cached artifacts so rich-bearer contacts move only missing content |
| [UC-131](uc-131-time-series-gap-detection-missing-interval-repair-courier.md) | Time-Series Gap Detection and Missing-Interval Repair Courier | detect sensor-history gaps and recover exact delayed blocks before any explicit imputation |
| [UC-132](uc-132-authoritative-emergency-alert-update-cancel-supersession-courier.md) | Authoritative Emergency Alert Update/Cancel Supersession Courier | converge on correct alert/update/cancel state despite delayed and reordered drill messages |

| [UC-133](uc-133-fenced-control-lease-monotonic-command-epoch-courier.md) | Fenced Control Lease and Monotonic Command-Epoch Courier | reject stale commands after a newer control epoch has taken ownership |
| [UC-134](uc-134-policy-constrained-relay-eligibility-sensitive-path-courier.md) | Policy-Constrained Relay Eligibility and Sensitive-Path Courier | use only relay classes allowed to carry an exact object |
| [UC-135](uc-135-offline-schema-migration-mixed-version-compatibility-courier.md) | Offline Schema Migration and Mixed-Version Compatibility Courier | evolve one data contract while mixed disconnected versions coexist |
| [UC-136](uc-136-raiatea-citation-graph-resolution-missing-reference-courier.md) | Raiatea Citation-Graph Resolution and Missing-Reference Courier | ferry unresolved citation jobs and return provenance-bound reference metadata |
| [UC-137](uc-137-privacy-preserving-relay-budget-voucher-admission-courier.md) | Privacy-Preserving Relay Budget Voucher and Admission Courier | bound admitted traffic without requiring stable identity in relay logs |
| [UC-138](uc-138-dead-letter-nondelivery-resolution-courier.md) | Dead-Letter and Non-Delivery Resolution Courier | turn undeliverable work into explicit bounded failure/retry/salvage state |
| [UC-139](uc-139-deletion-convergence-residual-copy-audit-courier.md) | Deletion-Convergence and Residual-Copy Audit Courier | distinguish observed deletion convergence from unknown replicas and physical sanitization |
| [UC-140](uc-140-delayed-ground-truth-edge-calibration-feedback-courier.md) | Delayed Ground-Truth and Edge-Calibration Feedback Courier | bind later labels/outcomes to exact edge inferences and measure calibration under partitions |
| [UC-141](uc-141-progressive-representation-graceful-degradation-content-ferry.md) | Progressive Representation and Graceful-Degradation Content Ferry | deliver a complete useful low-fidelity derivative first and upgrade it over later contacts |
| [UC-142](uc-142-place-bound-checkpoint-mailbox-geocast-courier.md) | Place-Bound Checkpoint Mailbox / Stored-Geocast Courier | deliver bounded content to authenticated public checkpoints without tracking personal routes |
| [UC-143](uc-143-partition-aware-liveness-failure-suspicion-courier.md) | Partition-Aware Liveness and Failure-Suspicion Courier | distinguish normal disconnection from evidence that a node/service may actually be unavailable |
| [UC-144](uc-144-catchment-rise-rate-alert-evidence-ferry.md) | Catchment Rise-Rate Alert and Evidence Ferry | move compact environmental rise-rate events first and retrieve richer evidence later |
| [UC-145](uc-145-late-ai-training-contribution-handling.md) | Late AI Training Contribution Handling | keep delayed learning contributions tied to the exact model state that produced them |
| [UC-146](uc-146-rural-irrigation-need-water-budget-courier.md) | Rural Irrigation Need and Water-Budget Courier | reconcile rural sensor needs and shared water-budget state without permanent Internet |
| [UC-147](uc-147-raiatea-evidence-gap-followup-courier.md) | Raiatea Evidence-Gap Follow-Up Courier | make missing evidence in provisional offline answers an explicit later follow-up |


| [UC-148](uc-148-offline-federated-unlearning-contribution-withdrawal-courier.md) | Offline Federated Unlearning and Contribution-Withdrawal Courier | withdraw delayed learning contributions with explicit verification state |
| [UC-149](uc-149-raiatea-source-status-answer-reassessment-courier.md) | Raiatea Source-Status and Answer-Reassessment Courier | reassess cached answers when source status changes |
| [UC-150](uc-150-distributed-visual-survey-mosaic-courier.md) | Distributed Visual Survey Mosaic Courier | repair distributed survey coverage gaps with delayed imagery |
| [UC-151](uc-151-physical-storage-bundle-session.md) | Physical-Storage Bundle Session | treat managed portable storage as an explicit high-capacity bearer |
| [UC-152](uc-152-privacy-aware-cache-inventory-set-reconciliation-courier.md) | Privacy-Aware Cache Inventory and Set-Reconciliation Courier | discover only cache differences without exposing full inventories |
| [UC-153](uc-153-goal-oriented-freshness-aoi-sensor-update-courier.md) | Goal-Oriented Freshness / AoI-Aware Sensor Update Courier | prioritize useful fresh state over stale queued samples |
| [UC-154](uc-154-uncertainty-gated-edge-ai-escalation-expert-return-courier.md) | Uncertainty-Gated Edge AI Escalation and Expert-Return Courier | escalate only uncertain local inference cases |
| [UC-155](uc-155-raiatea-vector-index-shard-merge-compaction-courier.md) | Raiatea Vector-Index Shard Merge and Compaction Courier | consolidate compatible disconnected vector-index shards |
| [UC-156](uc-156-offline-secure-group-membership-rekey-epoch-courier.md) | Offline Secure Group Membership and Rekey-Epoch Courier | converge secure group membership epochs across partitions |
| [UC-157](uc-157-intermittent-teacher-student-knowledge-distillation-courier.md) | Intermittent Teacher–Student Knowledge Distillation Courier | ferry compact teacher guidance to smaller edge models |
| [UC-158](uc-158-multi-sensor-slope-instability-precursor-evidence-courier.md) | Multi-Sensor Slope-Instability Precursor and Evidence Courier | carry compact multi-sensor trends before richer evidence |
| [UC-159](uc-159-priority-preemption-resumable-bulk-interruption-courier.md) | Priority Preemption and Resumable Bulk-Interruption Courier | interrupt bulk for urgent traffic without losing progress |
| [UC-160](uc-160-intermittent-ai-model-canary-rollout-rollback-courier.md) | Intermittent AI Model Canary Rollout and Rollback Courier | stage model rollout and propagate promote/pause/rollback state |
| [UC-161](uc-161-modality-aware-federated-update-heterogeneous-sensor-courier.md) | Modality-Aware Federated Update Courier | bind learning updates to heterogeneous sensor modalities |
| [UC-162](uc-162-selective-restore-dependency-closure-recovery-plan-courier.md) | Selective Restore Dependency-Closure and Recovery-Plan Courier | restore only required dependency closure from distributed backup |
| [UC-163](uc-163-failure-domain-aware-replica-placement-correlated-loss-repair-courier.md) | Failure-Domain-Aware Replica Placement | spread replicas across coarse operational domains |
| [UC-164](uc-164-intermittent-split-inference-activation-courier.md) | Intermittent Split-Inference Activation Courier | ferry intermediate AI activations between compute tiers |
| [UC-165](uc-165-prepositioned-sealed-release-package-courier.md) | Prepositioned Sealed-Release Package Courier | stage encrypted bulk early and release later |
| [UC-166](uc-166-opportunistic-colocation-sensor-cross-calibration-courier.md) | Opportunistic Co-Location Sensor Cross-Calibration | create calibration evidence during brief reference co-location |
| [UC-167](uc-167-one-way-no-return-path-bundle-drop-courier.md) | One-Way / No-Return-Path Bundle Drop Courier | exploit outbound-only contacts and return receipts later |
| [UC-168](uc-168-explicit-custody-commitment-responsibility-handoff-courier.md) | Explicit Custody Commitment and Responsibility-Handoff Courier | transfer bounded storage/retry responsibility |
| [UC-169](uc-169-privacy-bounded-encounter-probability-routing-courier.md) | Privacy-Bounded Encounter-Probability Routing | use coarse encounter history for decentralized forwarding |
| [UC-170](uc-170-offline-security-algorithm-migration-courier.md) | Offline Security-Algorithm Migration | migrate security profiles across mixed offline devices |
| [UC-171](uc-171-coastal-water-quality-cross-validation-courier.md) | Coastal Water-Quality Cross-Validation Courier | reconcile field sensing with delayed reference evidence |
| [UC-172](uc-172-event-log-snapshot-compaction-courier.md) | Event-Log Snapshot and Compaction Courier | bound long offline histories with snapshot plus tail |
| [UC-173](uc-173-privacy-bounded-temporal-reachability-contact-path-query.md) | Privacy-Bounded Temporal Reachability and Contact-Path Query | answer post-hoc path questions without centralizing full encounter logs |
| [UC-174](uc-174-application-layer-energy-aware-rendezvous-window-courier.md) | Application-Layer Energy-Aware Rendezvous Window Courier | expose coarse service windows for energy-constrained relays |
| [UC-175](uc-175-idempotent-side-effect-command-duplicate-suppression-courier.md) | Idempotent Side-Effect Command and Duplicate-Suppression Courier | make retries and multi-path duplicates safe for bounded actions |
| [UC-176](uc-176-event-triggered-cooperative-burst-capture-courier.md) | Event-Triggered Cooperative Burst-Capture Courier | trigger short multi-sensor high-rate evidence capture only when needed |
| [UC-177](uc-177-delay-tolerant-differential-privacy-budget-query-admission-courier.md) | Delay-Tolerant Differential-Privacy Budget and Query-Admission Courier | reconcile privacy-loss/query-budget admission across partitions |

| [UC-178](uc-178-observation-denominator-missing-log-audit-courier.md) | Experiment Evidence Completeness and Denominator Audit | account for missing logs and avoid biased reliability denominators |
| [UC-179](uc-179-limited-redundant-relay-delivery.md) | Limited Redundant Delivery | compare bounded diverse relay copies with simpler forwarding |
| [UC-180](uc-180-offline-package-validation.md) | Offline Package Validation | defer use until exact artifact authorization is validated |
| [UC-181](uc-181-minimal-reproducer-cross-site-debug-courier.md) | Minimal Reproducer and Cross-Site Debug Courier | ferry minimal runnable failure reproducers across disconnected labs |
| [UC-182](uc-182-blind-holdout-commit-reveal-edge-ai-evaluation-courier.md) | Blind-Holdout Commit–Reveal Edge-AI Evaluation Courier | bind offline benchmark predictions before answer disclosure |
| [UC-183](uc-183-paired-shadow-routing-field-trial-courier.md) | Paired Shadow-Routing and Field-Trial Evidence Courier | separate fair physical routing trials from simulated shadow estimates |
| [UC-184](uc-184-last-state-rescue-before-brownout-courier.md) | Last-State Rescue Before Brownout Courier | preserve critical sensor state before power failure |
| [UC-185](uc-185-survey-effort-and-negative-observation-courier.md) | Survey Effort and Negative-Observation Courier | distinguish valid non-detection from missing or invalid observations |
| [UC-186](uc-186-raiatea-claim-contradiction-adjudication-courier.md) | Raiatea Claim-Level Contradiction and Adjudication Courier | challenge conflicting source-grounded claims across disconnected corpora |
| [UC-187](uc-187-cross-school-reproducible-science-round-courier.md) | Cross-School Reproducible Science Round Courier | repeat exact school science protocols with audited measurement provenance |
| [UC-188](uc-188-contact-serviceability-payload-feasibility-courier.md) | Contact Serviceability and Payload-Feasibility Courier | distinguish contact opportunity from completion of an exact sized payload |
| [UC-189](uc-189-passive-metadata-exposure-audit-courier.md) | Passive Metadata Exposure and Linkability Audit Courier | audit residual metadata linkability on synthetic, consented traces |
| [UC-190](uc-190-heterogeneous-mesh-application-gateway-courier.md) | Heterogeneous Mesh Application Gateway | bridge authorized objects across different protocol and trust domains without PHY changes |
| [UC-191](uc-191-rural-water-balance-meter-reconciliation.md) | Rural Water-Balance Discrepancy Reconciliation | align asynchronous flow readings before interpreting apparent water loss |
| [UC-192](uc-192-raiatea-accessible-learning-pack-derivation-ferry.md) | Raiatea Accessible Learning-Pack Derivation and Review Ferry | ferry teacher-reviewed accessibility derivatives bound to an exact source |
| [UC-193](uc-193-in-transit-edge-compute-courier.md) | In-Transit Edge Compute Courier | use consented physical travel time for bounded verifiable computation |
| [UC-194](uc-194-scarce-asset-tentative-reservation-courier.md) | Scarce Asset Tentative Reservation Courier | reconcile competing offline item requests without false exclusive promises |
| [UC-195](uc-195-cross-hop-latency-budget-attribution-courier.md) | Cross-Hop Delay Budget Attribution Courier | attribute contact waiting, negotiation, transfer and verification with timing uncertainty |
| [UC-196](uc-196-mirrored-receiver-reception-diversity-audit.md) | Mirrored Receiver Reception Diversity Audit | audit one controlled transmission across independently observing receivers |
| [UC-197](uc-197-peloritani-fire-weather-observation-ferry.md) | Peloritani Fire-Weather Observation Ferry | carry quality-reviewed microclimate readings for supervised educational analysis |
| [UC-198](uc-198-expiring-offline-actuation-intent-safe-default.md) | Expiring Offline Actuation Intent with Safe Default | reject authentic but stale commands at a local fail-safe actuator |
| [UC-199](uc-199-edge-representation-privacy-leakage-audit-courier.md) | Edge-AI Representation Privacy-Leakage Audit Courier | test what synthetic intermediate ML features disclose across islands |
| [UC-200](uc-200-controlled-emergency-drill-after-action-courier.md) | Controlled Emergency Drill Inject and After-Action Courier | reconstruct exercise-only notices, decisions and evidence after disconnection |


## Additions 2026-10-14 — student-network deployability and cross-bearer validation

| [UC-201](uc-201-graceful-relay-retirement-queue-handoff.md) | Graceful Student-Relay Retirement and Orphan-Queue Recovery | retire a volunteer node without silently abandoning accepted bundles or retaining private data |
| [UC-202](uc-202-controlled-selective-forwarding-drop-audit.md) | Controlled Selective-Forwarding and Queue-Loss Audit | distinguish forwarding faults from ordinary contact loss using injected failures and evidence, not suspicion of students |
| [UC-203](uc-203-offline-optical-qr-bearer-fallback.md) | Screen-to-Camera / Printed-QR Offline Bearer Fallback | carry tiny signed control objects when radio, Wi-Fi and Internet are unavailable or disallowed |
| [UC-204](uc-204-physical-sample-digital-evidence-reconciliation.md) | Physical Sample and Digital Sensor-Evidence Join | reconcile carried laboratory samples with delayed sensor records without inventing scientific conclusions |
| [UC-205](uc-205-offline-ai-dataset-permission-intersection.md) | Offline AI Dataset License and Consent Intersection Gate | block unauthorized recombination of datasets despite delayed permissions and revocations |

See [2026-10-14 index](INDEX-2026-10-14.md) for novelty checks, software tests, field design and privacy constraints. No PHY changes or physical performance claims.

## Current field priority

The first three physical experiments remain:

1. **UC-008 — Privacy-Preserving Network Observatory:** collect real contact opportunities before tuning routing around imagined mobility.
2. **UC-033 — Secure Rich-Bearer Handoff Bootstrap:** validate the recurring `LoRa discovery/control -> BLE/Wi-Fi/LAN bulk` transition.
3. **UC-023 — Delay-Tolerant Private Mailbox:** demonstrate a complete human-visible store-and-forward service.

Strong additions from UC-143–147:

- **UC-143 — Partition-Aware Liveness and Failure-Suspicion Courier:** strongest new core-network case because a real student DTN must distinguish ordinary absence from evidence of service/node failure before triggering reassignment or maintenance.
- **UC-144 — Catchment Rise-Rate Alert and Evidence Ferry:** strongest new field/emergency drill because it provides an easy sensor-to-relay-to-evidence experiment without pretending to be a certified warning system.
- **UC-145 — Late AI Training Contribution Handling:** strongest new AI case because intermittent clients naturally return contributions computed from older model states.
- **UC-146 — Rural Irrigation Need and Water-Budget Courier:** strong rural IoT case because it combines disconnected sensing, shared resource state and later reconciliation in a tangible classroom experiment.
- **UC-147 — Raiatea Evidence-Gap Follow-Up Courier:** strong knowledge-plane case because a provisional offline answer can admit missing evidence and improve later instead of silently appearing complete.

## Additions 2026-10-09 — evidence-first field work

- **UC-183:** paired routing policy trials with a strict boundary between field delivery and counterfactual shadow predictions.
- **UC-184:** controlled rescue of critical sensor state before a battery-induced shutdown.
- **UC-185:** evidence of a real negative observation, rather than a missing sample or broken instrument.
- **UC-186:** explicit adjudication of contradictory Raiatea source claims without silent override.
- **UC-187:** reproducible interdisciplinary school science rounds with protocol hashes and measured deviations.

See [2026-10-09 index](INDEX-2026-10-09.md) for software and physical test priorities. Radio PHY remains frozen; physical performance requires real measurement.

## Additions 2026-10-15 and 2026-10-16 — field deployment, interoperability, education

| ID | Use case | Purpose |
|---|---|---|
| [UC-206](uc-206-student-relay-commissioning-reference-passport.md) | Student Relay Readiness Passport | verify board condition before field comparisons |
| [UC-207](uc-207-metered-opportunistic-internet-egress-quota.md) | Metered Internet Egress | control scarce gateway upload budgets |
| [UC-208](uc-208-accessible-footpath-barrier-evidence-ferry.md) | Accessible Footpath Evidence | carry reviewed accessibility observations |
| [UC-209](uc-209-distributed-human-annotation-disagreement-courier.md) | Distributed Annotation Disagreement | preserve conflicting human labels |
| [UC-210](uc-210-cross-site-held-out-edge-model-generalization.md) | Cross-Site Model Evaluation | test edge model generalization across sites |
| [UC-211](uc-211-backpack-mounting-antenna-field-trial.md) | Antenna Mounting Trial | control placement variability in RF evidence |
| [UC-212](uc-212-rich-bearer-contact-flapping-hysteresis.md) | Handoff Anti-Flapping | reduce unnecessary repeated rich-bearer setup |
| [UC-213](uc-213-nfc-ndef-tap-to-carry-bearer.md) | NFC Tap-to-Carry Bearer | physically move tiny signed objects via NFC |
| [UC-214](uc-214-coastal-relay-enclosure-humidity-health.md) | Coastal Enclosure Humidity Health | monitor moisture inside unattended relay enclosures |
| [UC-215](uc-215-romeo-robot-dock-verified-data-mule.md) | Romeo Verified Data-Mule Handoff | prove verified receipt rather than robot arrival |

These are documented proposals, not implemented or physically measured results. See INDEX-2026-10-15.md and INDEX-2026-10-16.md. Frozen LoRa PHY/MAC unchanged.


## Additions 2026-10-17 — governed student testbed, AI and alternate transport

| ID | Use case | Purpose |
|---|---|---|
| [UC-216](uc-216-privacy-reviewed-synthetic-contact-trace-release.md) | Synthetic Trace Benchmark Ferry | release reviewed artificial traces, not participant routes |
| [UC-217](uc-217-consent-scoped-student-field-trial-governance.md) | Offline Participation Stop | honor voluntary experiment stop while disconnected |
| [UC-218](uc-218-edge-ai-sustained-thermal-power-feasibility-passport.md) | Edge Thermal/Power Passport | measure sustained edge inference viability |
| [UC-219](uc-219-opportunistic-compute-independent-result-crosscheck.md) | Independent Compute Cross-Check | audit delayed computations with separate workers |
| [UC-220](uc-220-audible-optical-free-tiny-capsule-bearer.md) | Audible Tiny-Capsule Bearer | move signed small messages with supervised audio |

## Additions 2026-10-18 — verified application outcomes, classroom field science and AI trust

| ID | Use case | Purpose |
|---|---|---|
| [UC-221](uc-221-application-acceptance-semantic-receipt-courier.md) | Application Acceptance Receipt | separate transport delivery from destination application acceptance |
| [UC-222](uc-222-disconnected-public-kiosk-explicit-staleness-gate.md) | Public Display Staleness Gate (Drill) | make outdated exercise signage visibly unavailable |
| [UC-223](uc-223-cross-school-shade-heat-paired-observation-ferry.md) | Paired Courtyard Shade/Sun Experiment | reconcile scientifically comparable fixed-site observations |
| [UC-224](uc-224-contact-prediction-calibration-uncertainty-courier.md) | Contact Forecast Calibration | score probability forecast calibration on privacy-bounded contacts |
| [UC-225](uc-225-offline-ai-data-poisoning-canary-quarantine-courier.md) | AI Dataset Poisoning Canary | quarantine suspicious imported toy training data before use |

See [2026-10-18 index](INDEX-2026-10-18.md) for scope, novelty comparison and experiment order. Prior UC-216–220 are indexed here retroactively; their original dated addendum remains preserved. No changes to frozen LoRa PHY/MAC or claims of measured performance.

## Additions 2026-10-19–20 — testbed operativo e dimostrazioni scolastiche

| ID | Use case | Short purpose |
|---|---|---|
| [UC-226](uc-226-cross-school-airtime-coexistence-ledger.md) | Coesistenza delle campagne LoRa | coordinare calendari di trasmissioni fra più gruppi scolastici |
| [UC-227](uc-227-offline-equipment-recall-safety-quarantine.md) | Richiamo offline delle schede | diffondere avvisi sui lotti e registrare conferme di quarantena |
| [UC-228](uc-228-connectivity-induced-sampling-bias-audit.md) | Bias dei dati causato dalla connettività | distinguere misure prodotte e misure effettivamente ricevute |
| [UC-229](uc-229-minimum-viable-offline-lesson-pack-readiness.md) | Lezione offline eseguibile | verificare dipendenze e prerequisiti prima di dichiarare pronta una lezione |
| [UC-230](uc-230-cross-bearer-envelope-conformance-campaign.md) | Conformità delle capsule tra bearer | verificare identità e integrità tra adapter differenti |
| [UC-231](uc-231-node-side-airtime-evidence-and-budget-guard.md) | Registro locale del budget radio | separare richieste, misure e incertezza sull'uso della radio |
| [UC-232](uc-232-paired-bidirectional-link-asymmetry-trial.md) | Test di asimmetria dei collegamenti | misurare separatamente A→B e B→A in coppie di prove |
| [UC-233](uc-233-blackout-rejoin-queue-surge-recovery-drill.md) | Recupero simultaneo post-disconnessione | gestire il rientro congiunto di molti relay e le loro code |
| [UC-234](uc-234-peloritani-school-garden-pollinator-visit-ferry.md) | Osservazioni negli orti scolastici | portare conteggi incerti con finestre valide di osservazione |
| [UC-235](uc-235-inter-school-asynchronous-puzzle-quest.md) | Enigmi cooperativi offline | giocare e verificare progressi fra scuole disconnesse |

See [2026-10-20 index](INDEX-2026-10-20.md). UC-226–230 were initially linked from the October 19 addendum and are now included in this primary catalog. All are documentation proposals; no PHY edits or physical-result claims.

## Additions 2026-10-21 — stanze, FSL, accessibilità e governance dei contenuti

| ID | Use case | Short purpose |
|---|---|---|
| [UC-236](uc-236-geotopic-coarse-zone-room-courier.md) | Stanze tematiche territoriali | filtrare argomento, zona pubblica e validità senza GPS |
| [UC-237](uc-237-offline-spec-driven-acceptance-evidence-round.md) | Accettazione SDD fra scuole | collegare requisiti, test, commit e approvazione umana |
| [UC-238](uc-238-accessible-offline-symbol-message-board.md) | Bacheca multimodale accessibile | inviare piccoli intenti non urgenti con testo, simboli e TTS locale |
| [UC-239](uc-239-offline-topic-moderation-verdict-courier.md) | Moderazione offline dei topic | pubblicare solo dopo decisione autorizzata e gestire ritiri tardivi |

See [2026-10-21 index](INDEX-2026-10-21.md). Documentation proposals only; no implementation, field measurements or PHY/MAC/driver changes.

## Additions 2026-10-22 — robustezza dei relay, didattica privata, sensori e robotica

| ID | Use case | Short purpose |
|---|---|---|
| [UC-240](uc-240-multi-relay-loop-echo-storm-drill.md) | Multi-Relay Loop/Echo Storm Drill | verificare che cicli, riavvii e riconnessioni non provochino proliferazione incontrollata dei messaggi |
| [UC-241](uc-241-private-offline-spaced-learning-deck-ferry.md) | Private Offline Spaced-Learning Deck Ferry | aggiornare mazzi didattici offline senza diffondere la cronologia personale di studio |
| [UC-242](uc-242-fixed-station-noise-summary-citizen-science.md) | Fixed-Station Environmental Noise Summary Courier | confrontare rumore ambientale indicativo tra postazioni fisse senza registrare voci o persone |
| [UC-243](uc-243-offline-robotics-challenge-evidence-adjudication.md) | Offline Robotics Challenge Evidence and Adjudication | riconciliare punteggi provvisori e prove fisiche delle sfide Romeo tra laboratori disconnessi |

See [2026-10-22 index](INDEX-2026-10-22.md) for anti-duplication rationale, software/hardware separation, privacy and Messina testbed design. **Documentation only: no code changes, no frozen PHY/MAC/driver edits, and no physical performance claims.**

## Additions 2026-10-23–24 — DNA, Raiatea, room contestuali e micro-dati

| ID | Use case | Short purpose |
|---|---|---|
| [UC-244](uc-244-dna-rdf-explainable-opportunity-derivation-courier.md) | Inferenza DNA/RDF spiegabile | derivare nuove opportunità con provenance e revoca |
| [UC-245](uc-245-seeded-synthetic-dataset-reconstruction-courier.md) | Dataset sintetici ricostruibili | ricostruire esattamente dataset da ricetta con fallback |
| [UC-246](uc-246-raiatea-untrusted-rag-document-injection-review.md) | Confine di fiducia Raiatea/RAG | non eseguire istruzioni incorporate nei documenti |
| [UC-247](uc-247-ephemeral-ble-place-room-lifecycle.md) | Micro-room BLE temporanee | creare, scadere e riconciliare room di prossimità senza tracking |
| [UC-248](uc-248-private-context-relevance-policy-on-device.md) | Rilevanza contestuale privata | filtrare annunci GeoTopic localmente senza esporre profili |
| [UC-249](uc-249-schema-bound-compact-sensor-facts.md) | Micro-fatti IoT compatti | valutare codifica tipizzata e rifiuto sicuro di schemi sconosciuti |

UC-244 è stato pubblicato il 23 ottobre; UC-245 e UC-246 erano draft del 23 ottobre **integrati il 24 ottobre**. UC-247–249 sono nuove proposte del 24 ottobre. Vedi [indice 23 ottobre](INDEX-2026-10-23.md) e [indice 24 ottobre](INDEX-2026-10-24.md). Documentazione soltanto: nessun firmware, PHY, MAC, driver o risultato fisico modificato/dichiarato.

## Additions 2026-10-25 — governance GeoTopic, domanda DNA e sperimentazione del relay

| ID | Use case | Short purpose |
|---|---|---|
| [UC-250](uc-250-governed-geotopic-namespace-offline-alias-resolution.md) | Namespace GeoTopic governato e alias offline | assegnare/rifiutare nomi e alias canonici durante partizioni senza promozione abusiva dei topic |
| [UC-251](uc-251-question-only-dna-need-graph-no-fact-invention.md) | Bisogni DNA estratti da domande | riconoscere richieste e interessi senza trasformarli in falsi fatti |
| [UC-252](uc-252-voluntary-student-relay-service-day-energy-viability.md) | Autonomia della giornata di servizio relay | misurare energia consumata per consegna applicativa utile rispettando lo stop locale |

Vedi [indice 25 ottobre](INDEX-2026-10-25.md) per scenario, differenze rispetto ai casi già presenti, test software, prove fisiche e privacy. Soltanto documentazione: nessun cambiamento al PHY LoRa congelato, MAC, driver, firmware o risultato fisico dichiarato.

## Additions 2026-10-26 — custodia dopo riavvio, ambiente scolastico, scoperta GeoTopic

| ID | Use case | Short purpose |
|---|---|---|
| [UC-253](uc-253-power-cut-durable-custody-flash-write-budget.md) | Custodia durevole e budget flash | recuperare dopo spegnimento ciò che si è davvero promesso di custodire, limitando le scritture |
| [UC-254](uc-254-offline-classroom-co2-ventilation-evidence-ferry.md) | Esperimento CO₂ e ventilazione offline | confrontare finestre di osservazione valide tra scuole senza dati personali né conclusioni sanitarie |
| [UC-255](uc-255-authenticated-venue-beacon-geotopic-offline-discovery.md) | Beacon GeoTopic autenticato | verificare annunci di luogo anche offline senza confonderli con una prova di presenza |

Vedi [indice del 26 ottobre](INDEX-2026-10-26.md) per problemi, attori, bearer, prove software, prove fisiche e privacy. Sono proposte documentali senza implementazioni o misure fisiche; il PHY LoRa congelato e i livelli radio rimangono invariati.


## Additions 2026-10-27 — isolamento delle campagne, risposte GeoTopic e provenienza Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-256](uc-256-experiment-epoch-isolation-carryover-contamination-audit.md) | Isolamento delle campagne e delle code residue | impedire che backlog, ricevute e vecchi comandi di un run siano interpretati come risultati o configurazioni del run successivo |
| [UC-257](uc-257-geotopic-private-one-time-reply-capability.md) | Risposta privata a un annuncio GeoTopic | rispondere con capability limitata a un post pubblico senza diffondere recapiti personali, e dichiarando i limiti dell'uso singolo durante partizioni |
| [UC-258](uc-258-raiatea-generative-answer-laundering-loop-guard.md) | Controllo della falsa corroborazione Raiatea | distinguere le fonti originali da risposte generate, rilevare cicli e impedire che derivati della stessa fonte appaiano indipendenti |

Vedi [indice del 27 ottobre](INDEX-2026-10-27.md) e i documenti dei singoli casi per novità rispetto agli UC precedenti, prove software, misure fisiche, privacy e difficoltà. **Solo documentazione**: non sono stati eseguiti test e non si dichiarano nuove misure radio. PHY LoRa congelato, MAC, driver e firmware non sono modificati.

## Additions 2026-10-28 — propagazione misurabile, DNA mirato, robotica AI controllata

| ID | Use case | Short purpose |
|---|---|---|
| [UC-259](uc-259-peloritani-terrain-radio-prediction-blind-validation.md) | Previsioni radio sui Peloritani contro misure holdout | validare un modello orografico su checkpoint fissi e separare PDR reale da previsioni |
| [UC-260](uc-260-dna-goal-directed-missing-evidence-query-courier.md) | DNA interroga soltanto le premesse mancanti | acquisizione mirata e autorizzata di evidenze per opportunità dedotte, senza inventare fatti |
| [UC-261](uc-261-human-gated-ai-to-romeo-offline-mission-courier.md) | Missioni Romeo proposte dall'AI e approvate da umani | separare piano generato, validazione, autorizzazione ed esecuzione robotica differita |

Vedi [indice del 28 ottobre](INDEX-2026-10-28.md) per confronto con il catalogo esistente, attori, bearer, test software, prove hardware e privacy. **Solo documentazione**: nessun test eseguito, nessuna misura fisica o modifica a PHY/MAC/driver/firmware.


## Additions 2026-10-29 — piccole capsule LoRa, radio dopo pioggia e osservatorio brezza

| ID | Use case | Short purpose |
|---|---|---|
| [UC-262](uc-262-lora-only-bounded-microcapsule-reassembly-trial.md) | Ricomposizione di microcapsule LoRa entro budget | confrontare l'esatta ricomposizione di un piccolo oggetto su microframmenti applicativi con fallback BLE/Wi-Fi, senza assumere una capability radio non verificata |
| [UC-263](uc-263-wet-dry-paired-fixed-lora-link-repeatability.md) | Ripetibilità di un collegamento LoRa dopo pioggia | confrontare lo stesso link in sessioni asciutte/dopo pioggia con RX indipendenti, log completi e controllo dei confondenti |
| [UC-264](uc-264-delayed-sea-breeze-onset-observatory.md) | Osservatorio scolastico della brezza marina | raccogliere e verificare possibili transizioni meteorologiche su stazioni costiere fisse distinguendo tempo di osservazione e consegna |

Vedi [indice del 29 ottobre](INDEX-2026-10-29.md) per novità, attori, bearer, prove software, necessità hardware, privacy e criteri di verifica. **Solo documentazione**: nessun test eseguito, nessuna misura fisica o modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-10-30 — test concorrenza LoRa, equità didattica e cura degli alberi

| ID | Use case | Short purpose |
|---|---|---|
| [UC-265](uc-265-controlled-overlap-hidden-sender-lora-trial.md) | Concorrenza controllata di trasmettitori LoRa | confrontare TX singoli/concorrenti con RX indipendenti senza confondere sovrapposizione e causa di perdita |
| [UC-266](uc-266-offline-lesson-access-equity-checkpoint-audit.md) | Equità dell'accesso ai kit didattici offline | verificare READY entro scadenza in più checkpoint senza misurare comportamenti individuali |
| [UC-267](uc-267-school-tree-stewardship-longitudinal-evidence-ferry.md) | Diario distribuito di cura degli alberi scolastici | distinguere interventi pianificati, eseguiti, saltati e osservazioni incerte nel lungo periodo |

Vedi [indice 30 ottobre](INDEX-2026-10-30.md) per confronto anti-duplicati, test software, hardware e privacy. **Solo documentazione**: nessuna misura fisica, test eseguito o modifica a PHY LoRa congelato, MAC, driver e firmware.


## Additions 2026-10-31 — discovery intermittente, scienza del suolo e spiegazioni DNA

| ID | Use case | Short purpose |
|---|---|---|
| [UC-268](uc-268-sleep-window-opportunistic-lora-rendezvous-audit.md) | Discovery LoRa mancato per finestre RX/TX | distinguere contatto fisicamente plausibile e incontro non scoperto, evitando diagnosi senza log |
| [UC-269](uc-269-coastal-school-soil-conductivity-context-evidence-ferry.md) | Misure contestuali EC del suolo negli orti scolastici | confrontare osservazioni con umidità, temperatura e metodo, senza diagnosticare salinità da una misura isolata |
| [UC-270](uc-270-dna-why-not-opportunity-proof-and-policy-explanation.md) | DNA: spiegazioni «perché questa opportunità non compare?» | distinguere premesse false/sconosciute/scadute/non visibili, rispettando policy e derivazioni alternative |

Vedi [indice 31 ottobre](INDEX-2026-10-31.md) per novità, attori, bearer, prove software e hardware, privacy e criteri PASS. **Solo documentazione:** nessun test software/fisico eseguito, nessuna misura di copertura/PDR/autonomia e nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-01 — alimentazione radio, validità temporale DNA e osservatorio bioacustico

| ID | Use case | Short purpose |
|---|---|---|
| [UC-271](uc-271-usb-powerbank-rf-self-noise-paired-trial.md) | Test appaiato alimentazione USB/powerbank e ricezione LoRa | isolare l'effetto osservabile della sorgente elettrica senza attribuire automaticamente disturbi RF |
| [UC-272](uc-272-dna-bitemporal-opportunity-consistency-courier.md) | DNA: opportunità coerenti nel tempo | evitare inferenze su fatti veri in finestre temporali disgiunte, distinguendo validità, arrivo e incertezza degli orologi |
| [UC-273](uc-273-privacy-first-edge-bioacoustic-event-ferry.md) | Bioacustica didattica edge-AI senza audio | distribuire eventi naturalistici candidati, validità del campionamento e revisioni senza sorveglianza acustica |

Vedi [indice 1 novembre](INDEX-2026-11-01.md) per confronto con i casi precedenti, scenari messinesi, bearer, test software, prove fisiche, privacy e difficoltà. **Solo documentazione**: nessun test o rilievo fisico eseguito, nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-02 — short DISCOVERY collisions, LoRa value control and DNA mosaic privacy

| ID | Use case | Short purpose |
|---|---|---|
| [UC-274](uc-274-short-discovery-hint-collision-exact-resolution.md) | Collisioni di hint DISCOVERY | riconoscere ambiguità di identificatori compatti e risolvere SOLO dopo controllo EXACT integrale e autorizzato |
| [UC-275](uc-275-lora-marginal-value-no-lora-control-trial.md) | Valore marginale LoRa con controllo senza LoRa | misurare differenze di disponibilità entro scadenza rispetto a BLE/Wi-Fi/USB senza attribuire benefici non dimostrati |
| [UC-276](uc-276-dna-mosaic-inference-privacy-gate.md) | Privacy delle inferenze a mosaico DNA | non pubblicare una deduzione sensibile solo perché i singoli input erano divulgabili |

Vedi [indice 2 novembre](INDEX-2026-11-02.md) per confronto con 273 casi precedenti, metriche, test software, gate fisici e limiti di sicurezza. **Solo documentazione: nessun test software/fisico eseguito, nessun risultato di campo e nessuna modifica PHY/MAC/firmware.**

## Additions 2026-11-03 — osservabilità RX, privacy dei digest e import sicuro dei modelli AI

| ID | Use case | Short purpose |
|---|---|---|
| [UC-277](uc-277-radio-to-application-loss-localization-trial.md) | Diagnosi delle perdite tra ricezione radio e applicazione | distinguere perdite RF osservabili da overflow/parse/accettazione host senza inventare contatori o modificare il PHY |
| [UC-278](uc-278-low-entropy-digest-membership-leak-audit.md) | Privacy dei digest di contenuti a bassa entropia | impedire che un hash pubblico corretto riveli un piccolo segreto attraverso tentativi di dizionario |
| [UC-279](uc-279-offline-ai-model-import-quarantine-gate.md) | Quarantena prima dell'import di modelli AI offline | separare trasporto/verifica di pesi ML dal caricamento sicuro e dal rischio di deserializzazione/esecuzione |

Vedi [indice del 3 novembre](INDEX-2026-11-03.md) per comparazione con il catalogo, scenari messinesi, bearer, simulazioni, prove fisiche, privacy e difficoltà. **Solo documentazione:** nessun test eseguito, nessuna misura fisica o modifica a PHY/MAC/driver/firmware.


## Additions 2026-11-04 — veicoli data mule, ripristino P2P e confrontabilità edge AI

| ID | Use case | Short purpose |
|---|---|---|
| [UC-280](uc-280-parked-vehicle-lora-cabin-contact-gate-trial.md) | Data mule veicolare e contatto LoRa in cabina | confrontare collegamento dentro/fuori veicolo parcheggiato con scelta del bearer allo stop |
| [UC-281](uc-281-offline-backup-service-recovery-rto-rpo-drill.md) | Ripristino servizio P2P con RTO/RPO | misurare tempo alla ripartenza applicativa e punto dati consistente dopo guasto simulato |
| [UC-282](uc-282-edge-ai-model-epoch-longitudinal-trend-guard.md) | Serie edge AI confrontabili fra epoche di modello | impedire falsi trend ambientali quando modelli aggiornati raggiungono le scuole in differita |

Vedi [indice del 4 novembre](INDEX-2026-11-04.md) per anti-duplicazione, esperimenti software, prove hardware, privacy e difficoltà. **Solo documentazione**, senza test software/fisici, risultati radio o modifiche a PHY congelato, MAC, driver e firmware.


## Additions 2026-11-05 — checkpoint scolastici, permute circolari e rilievi costieri

| ID | Use case | Short purpose |
|---|---|---|
| [UC-283](uc-283-school-building-envelope-lora-checkpoint-gate.md) | Checkpoint LoRa: dentro l'aula, alla finestra o all'esterno? | misurare in modo controllato la fattibilità del relay dentro l'edificio, vicino alla finestra o all'esterno senza presupporre copertura |
| [UC-284](uc-284-three-party-offline-reuse-swap-cycle.md) | Scambio circolare fra tre scuole senza pagamenti | scoprire e autorizzare scambi circolari a più parti senza attribuire atomicità al passaggio fisico |
| [UC-285](uc-285-messina-coastal-litter-effort-aware-survey-ferry.md) | Monitoraggio rifiuti spiaggiati con sforzo e prove incomplete | trasportare campionamenti costieri completi o parziali senza scambiare rilievi assenti per zeri |

Vedi [indice del 5 novembre](INDEX-2026-11-05.md) per confronti anti-duplicazione, scenari messinesi, prove software, hardware, privacy e difficoltà. **Solo documentazione; nessun test software/fisico eseguito, nessuna misura di campo e nessuna modifica a PHY/MAC/driver/firmware.**


## Additions 2026-11-06 — cold start checkpoint, lotti per orti e Raiatea bilingue

| ID | Use case | Short purpose |
|---|---|---|
| [UC-286](uc-286-school-checkpoint-cold-start-service-readiness.md) | Cold start: checkpoint nuovamente operativo | misurare il tempo dalla riaccensione alla prima capsula accettata dall'app, non soltanto al boot |
| [UC-287](uc-287-school-seed-lot-germination-evidence-ferry.md) | Biblioteca dei semi: lotti e germinazione verificabili | collegare scambio didattico, lotto, semina, denominatore valido e risultati revisionati anche in differita |
| [UC-288](uc-288-raiatea-bilingual-stem-pack-semantic-parity-review.md) | Raiatea: parity di lezioni STEM bilingui | verificare codice/formule/riferimenti e review umana prima della distribuzione di varianti tradotte |

Vedi [indice del 6 novembre](INDEX-2026-11-06.md) per contesto anti-duplicazione, software, prove fisiche e privacy. **Solo documentazione; nessun test software/fisico eseguito, nessuna misura di campo e nessuna modifica a PHY/MAC/driver/firmware.**

## Additions 2026-11-07 — powerbank idle, osservatorio cielo e kit primo soccorso (drill)

| ID | Use case | Short purpose |
|---|---|---|
| [UC-289](uc-289-low-load-powerbank-autoshutdown-relay-trial.md) | Powerbank: spegnimento a basso carico durante idle | distinguere misura USB indipendente, scomparsa del nodo e consegna applicativa senza supporre cause |
| [UC-290](uc-290-fixed-site-night-sky-brightness-evidence-ferry.md) | Luminosità del cielo: osservatorio scolastico costa/Peloritani | scambiare osservazioni fisse e confrontabili con sensori, Luna, nubi, unità e revisioni espliciti |
| [UC-291](uc-291-first-aid-kit-inspection-freshness-drill-courier.md) | Verifiche kit di primo soccorso in esercitazione | evitare che stati vecchi, difetti o controlli scaduti diventino una falsa attestazione di disponibilità |

Vedi [indice del 7 novembre](INDEX-2026-11-07.md) per confronti anti-duplicati, scenari messinesi, prove software/hardware e limiti di privacy. **Solo documentazione:** nessun test software/fisico eseguito, nessuna misura di campo e nessuna modifica a PHY/MAC/driver/firmware.


## Additions 2026-11-08 — solar checkpoint, Romeo maker fit e intake USB/SSD

| ID | Use case | Short purpose |
|---|---|---|
| [UC-292](uc-292-autonomous-solar-checkpoint-winter-energy-feasibility-gate.md) | Checkpoint solare: sufficienza energetica da validare | stimare e poi misurare se un relay fisso resta disponibile anche con produzione bassa, senza certificare autonomia da dati simulati |
| [UC-293](uc-293-dna-romeo-maker-spare-part-fit-safety-gate.md) | DNA/Romeo: compatibilità ricambi con gate umano | distinguere suggerimento di un pezzo da verifica di tensione, connettori, dimensioni e autorizzazione al montaggio |
| [UC-294](uc-294-offline-removable-media-untrusted-intake-gate.md) | USB/SSD come bearer: ingresso del supporto in isolamento | separare verifica del bundle da rischio del dispositivo USB e rilasciare solo file autorizzati |

Vedi [indice 8 novembre](INDEX-2026-11-08.md) per anti-duplicati, prove software, scenario messinese, misure fisiche necessarie, privacy e limiti. **Solo documentazione:** nessun test effettuato, nessuna misura di campo, nessuna modifica PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-09 — guest GeoTopic, citazioni Raiatea e companion smartphone

| ID | Use case | Short purpose |
|---|---|---|
| [UC-295](uc-295-geotopic-nearby-rooms-guest-post-fanout.md) | GeoTopic: guest post alle room vicine senza membership | selezionare room e pubblicare una sola intenzione in modo autorizzato, senza fan-out silenzioso o iscrizione implicita |
| [UC-296](uc-296-raiatea-versioned-source-anchor-citation-drift-audit.md) | Raiatea: citazioni stabili per versione PDF | mantenere una prova di fonte ancorata all'esatto PDF e richiedere revisione quando cambiano pagine o contenuti |
| [UC-297](uc-297-phone-companion-background-contact-operability-trial.md) | Smartphone BLE companion in background | distinguere i contatti della scheda da consegne realmente possibili quando telefono, permessi e app cambiano stato |

Vedi [indice del 9 novembre](INDEX-2026-11-09.md) per novità, confronto anti-duplicazione, software, hardware, privacy e difficoltà. **Solo documentazione: nessun test eseguito, nessuna misura fisica e nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.**


## Additions 2026-11-10 — ambiguità delle room, Wi-Fi ospiti e resilienza dei relay ponte

| ID | Use case | Short purpose |
|---|---|---|
| [UC-298](uc-298-multifloor-geotopic-room-ambiguity-safe-discovery.md) | GeoTopic: room di aule e piani sovrapposti | suggerire più candidati senza attribuire automaticamente un'aula dal segnale BLE e senza inviare messaggi alla room sbagliata |
| [UC-299](uc-299-school-guest-wifi-isolation-rich-bearer-fallback-gate.md) | Wi-Fi ospiti isolato: fallback applicativo sicuro | distinguere collegamento SSID, contatto peer, permesso e consegna EXACT, senza aggirare le regole di rete |
| [UC-300](uc-300-bridge-relay-removal-controlled-resilience-trial.md) | Rimozione controllata di un relay ponte | confrontare consegne end-to-end con e senza un ponte in sessioni appaiate, senza inventare copertura o affidabilità |

Vedi [l'indice del 10 novembre](INDEX-2026-11-10.md) per le differenze dagli UC precedenti, i dettagli dei bearer, i test software e le prove fisiche. **Solo documentazione:** nessun test software/fisico eseguito, nessuna misura radio o modifica a PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-11 — continuità nei giorni senza contatti, sensori pluviometrici e frammenti orfani

| ID | Use case | Short purpose |
|---|---|---|
| [UC-301](uc-301-school-closure-contact-drought-service-readiness.md) | Continuità della rete scolastica durante chiusure e assenza di relay | confrontare scadenze e capacità cache durante finestre senza contatti, con prefetch prima della chiusura, senza tracciamento studenti |
| [UC-302](uc-302-rain-gauge-reboot-counter-epoch-evidence-ferry.md) | Pluviometri: contatori coerenti dopo reboot e consegne tardive | impedire falsi totali da reset/overflow/duplicati, distinguere misure verificabili e intervalli ignoti |
| [UC-303](uc-303-orphan-fragment-admission-cache-exhaustion-drill.md) | Cache relay: difesa da accumulo di frammenti incompleti | limitare quota e lifetime di ricomposizioni mai completate, senza dichiarare ricezione EXACT o generare carico radio aggressivo |

Vedi [indice dell'11 novembre](INDEX-2026-11-11.md) per confronto anti-duplicati, esperimenti software, prove fisiche, privacy e criteri di accettazione. **Solo documentazione:** nessun simulatore/test fisico eseguito, nessuna misura di copertura/PDR/autonomia, nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-12 — contatti brevi, Raiatea query/indice, punti d'acqua pubblici

| ID | Use case | Short purpose |
|---|---|---|
| [UC-304](uc-304-school-exit-crowded-short-contact-rendezvous.md) | Checkpoint affollato: contatti simultanei brevissimi | confrontare le ricevute applicative completate durante finestre brevi con politiche di servizio bounded, senza tracciare persone |
| [UC-305](uc-305-raiatea-query-embedding-index-profile-gate.md) | Raiatea: compatibilità tra query e indice embedding | bloccare confronti semanticamente invalidi fra profili diversi e offrire fallback lessicale verificabile |
| [UC-306](uc-306-messina-public-fountain-observation-not-potability.md) | Fontanelle pubbliche: osservazioni senza attestare potabilità | raccogliere e revisionare stati osservati, mancati rilievi e informazioni scadute senza dedurre sicurezza sanitaria |

Vedi [indice del 12 novembre](INDEX-2026-11-12.md) per prove, anti-duplicazioni, privacy e condizioni di validazione. **Solo documentazione:** nessun test eseguito, nessun risultato fisico e nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-13 — perdita di relay, foto costiere confrontabili, sensori PM/umidità

| ID | Use case | Short purpose |
|---|---|---|
| [UC-307](uc-307-loss-of-student-relay-privacy-and-queue-containment.md) | Relay smarrito: custodia e privacy dopo perdita improvvisa | distinguere code irrisolte, copie superstiti e rischio metadati dopo la sparizione di un relay; nessuna cancellazione remota garantita |
| [UC-308](uc-308-coastal-repeat-photo-comparability-evidence-courier.md) | Foto ripetute della costa: confrontabilità prima delle conclusioni | distribuire foto e metadati revisionati senza scambiare zoom, onde o marea per una misura dimostrata di erosione |
| [UC-309](uc-309-humidity-context-low-cost-pm-sensor-courier.md) | Sensori ottici PM e contesto di umidità | non confrontare misure low-cost quando RH, completezza e calibrazione mancano o differiscono |

Vedi [l'indice del 13 novembre](INDEX-2026-11-13.md) per prova software, protocollo di campo, anti-duplicati, bearer, difficoltà e privacy. **Solo documentazione:** nessun esperimento eseguito, nessuna prestazione radio o validazione scientifica misurata, nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-14 — zaino/corpo, osservazioni di ristagno, memoria orale Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-310](uc-310-student-carried-lora-body-backpack-shadowing-paired-trial.md) | Relay portatile: zaino, orientamento e schermatura corporea | confrontare condizioni statiche appaiate di trasporto reale con ricevute app, senza tracciare studenti o attribuire perdite senza log |
| [UC-311](uc-311-rain-pooling-drainage-visual-effort-safe-ferry.md) | Ristagni dopo pioggia: diario visuale scolastico non operativo | distinguere osservazioni valide, parziali, mancanti e scadute senza generare allerte né affermare la sicurezza dei luoghi |
| [UC-312](uc-312-raiatea-consent-bound-oral-history-transcript-evidence-ferry.md) | Raiatea: memoria orale, trascrizioni AI e consenso | rendere ricercabili solo segmenti autorizzati, distinguendo draft AI, parole revisionate e fatti storicamente riscontrati |

Vedi [l'indice del 14 novembre](INDEX-2026-11-14.md) per confronto anti-duplicati, bearer, test software, prove fisiche, privacy e difficoltà. **Solo documentazione:** nessun test eseguito, nessun risultato radio/ambientale o pubblicazione di testimonianze, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-15 — multi-radio relay, photo-quadrat costieri, strumenti DNA

| ID | Use case | Short purpose |
|---|---|---|
| [UC-313](uc-313-dual-radio-wifi-ble-lora-application-coexistence-paired-trial.md) | Relay LoRa con attività companion Wi-Fi/BLE: prova appaiata | confrontare app-acceptance e log radio/host quando la board usa bearer ricchi, senza attribuire automaticamente interferenza sub-GHz |
| [UC-314](uc-314-coastal-photoquadrat-biodiversity-effort-reviewed-ferry.md) | Biodiversità costiera: foto-quadrat con sforzo e revisioni | distribuire rilievi biologici comparabili e fotografie esatte senza proclamare identificazioni AI o trend non validati |
| [UC-315](uc-315-dna-shared-lab-instrument-measurement-qualification-courier.md) | DNA: prestito strumenti con gate di idoneità metrologica | distinguere disponibilità di uno strumento e requisiti di range/prova/calibrazione per una misura, con approvazione umana |

Vedi [indice del 15 novembre](INDEX-2026-11-15.md) per confronto anti-duplicati, schema bearer, scenari messinesi, test software e prove reali. **Solo documentazione:** nessun test eseguito, nessuna misura fisica, nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-17 — museo diffuso offline, lettiera dei Peloritani e comprensione dei drill

| ID | Use case | Short purpose |
|---|---|---|
| [UC-316](uc-316-offline-heritage-walk-source-rights-accessibility-ferry.md) | Museo diffuso offline: contenuti culturali verificati e accessibili | distribuire guide di tappa con licenze, fonti versionate, accessibilità e revoca, senza identificare i visitatori |
| [UC-317](uc-317-peloritani-dead-litter-moisture-sample-quality-ferry.md) | Peloritani: umidità delle lettiere con campioni e qualità documentati | riconciliare pesate/metodi/campioni in ritardo, senza trasformarli in indice incendio o confronti scientificamente indebiti |
| [UC-318](uc-318-drill-message-comprehension-not-delivery-receipt.md) | Esercitazioni: comprensione distinta dalla consegna tecnica | verificare con risposte artificiali/versioni se il messaggio di esercitazione è comprensibile, senza allerta reale o dati individuali |

Vedi [indice del 17 novembre](INDEX-2026-11-17.md) per confronto anti-duplicati, prove software, hardware reale, privacy, licenze e regole di validazione. **Solo documentazione:** nessun test software/fisico eseguito, nessuna misura radio, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-18 — diagnostica costiera, richiesta paper-first e due hop senza percorso simultaneo

| ID | Use case | Short purpose |
|---|---|---|
| [UC-319](uc-319-coastal-salt-connector-inspection-and-relay-evidence.md) | Checkpoint costieri: connettori e ispezioni indipendenti | distinguere guasti verificati, diagnostiche mancanti e ipotesi di deposito salino senza attribuire automaticamente perdite radio |
| [UC-320](uc-320-paper-assisted-offline-public-knowledge-request-pickup.md) | Richiesta cartacea e ritiro assistito di conoscenza pubblica | permettere a chi non ha smartphone di richiedere e ritirare contenuti pubblici versionati con scadenza, accessibilità e protezione della privacy |
| [UC-321](uc-321-nonoverlapping-two-hop-store-forward-acceptance-trial.md) | Prova A→B→C su due finestre disgiunte | dimostrare consegna store-and-forward applicativa senza contatto simultaneo o via alternativa nascosta, con esito inconcludente se mancano prove |

Vedi [indice del 18 novembre](INDEX-2026-11-18.md) per anti-duplicazione, software, hardware, bearer, sicurezza, difficoltà e testbed messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessun risultato radio o di degrado misurato; nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-19 — cambio custode relay, sensore livello e riconoscimento HTR Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-322](uc-322-student-relay-ownership-handoff-privacy-gate.md) | Scheda relay riassegnata: privacy, chiavi e code irrisolte | impedire che il nuovo custode erediti dati e permessi precedenti o che la coda scompaia senza rendicontazione |
| [UC-323](uc-323-school-tank-ultrasonic-level-echo-quality-ferry.md) | Cisterne didattiche: livello verificabile con eco incerto | conservare geometria, qualità dell'eco e prove di riferimento anche quando le osservazioni arrivano in differita |
| [UC-324](uc-324-raiatea-htr-handwritten-region-human-review-ferry.md) | Raiatea: manoscritti storici con revisioni per regione | distribuire bozze HTR e conferme umane legate ai pixel originali senza inventare letture o accessi autorizzati |

Vedi [indice del 19 novembre](INDEX-2026-11-19.md) per anti-duplicazione, bearer, simulazioni, hardware reale, privacy, criteri PASS e testbed messinese. **Solo documentazione:** nessun test implementato o eseguito, nessuna prestazione radio misurata e nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.


## Additions 2026-11-20 — conflitto di identità relay, membership di gruppi offline, mappe tattili Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-325](uc-325-cloned-student-relay-identity-conflict-quarantine.md) | Schede con identità apparentemente duplicate dopo ripristino | impedire la fusione di code e autorizzazioni di due dispositivi, segnalando sospetti senza attribuzione personale o falsa certezza di clone |
| [UC-326](uc-326-offline-class-group-rekey-membership-change.md) | Gruppi cifrati offline: uscita membro e cambio epoca | impedire nuove pubblicazioni con chiavi di membership stale, dichiarando i limiti della revoca tardiva |
| [UC-327](uc-327-raiatea-tactile-map-offline-fabrication-review.md) | Raiatea: mappa tattile didattica da sorgente a revisione fisica | trasportare manifest e artefatti autorizzati, separando geometria/versione, stampa e valutazione umana di leggibilità |

Vedi [indice del 20 novembre](INDEX-2026-11-20.md) per anti-duplicazione, bearer, software, hardware, privacy, criteri e scenari messinesi. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-21 — apiario edge-AI, cartografia storica Raiatea e compostiere IoT scolastiche

| ID | Use case | Short purpose |
|---|---|---|
| [UC-328](uc-328-beehive-entrance-count-quality-edge-courier.md) | Apiario: conteggi di passaggio con qualità esplicita | conservare conteggi direzionali stimati, errori e validazione indipendente senza confondere ricevute con verità biologica |
| [UC-329](uc-329-raiatea-historical-map-georeference-uncertainty-ferry.md) | Raiatea: mappe storiche con georeferenziazione incerta | distribuire raster, GCP, trasformazioni e controlli indipendenti senza inventare precisione cartografica |
| [UC-330](uc-330-school-compost-temperature-event-provenance-ferry.md) | Compostiere scolastiche: sonda e rimescolamenti | separare variazioni biologiche da spostamenti della sonda ed eventi di manutenzione anche con dati ritardati |

Vedi [indice del 21 novembre](INDEX-2026-11-21.md) per confronto anti-duplicati, schema dei record, bearer, criteri software, necessità di hardware, privacy e piano messinese. **Solo documentazione:** nessun nuovo test software o fisico eseguito, nessuna prestazione radio misurata, nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-22 — pressione e quota, microscopia Raiatea, verifica fisica di pezzi DNA/Romeo

| ID | Use case | Short purpose |
|---|---|---|
| [UC-331](uc-331-school-barometric-pressure-altitude-context-ferry.md) | Barometri scolastici costa/Peloritani: pressione di stazione e quota | impedire confronti meteo errati fra osservazioni grezze e valori derivati a livello del mare senza metodo, quota e incertezza |
| [UC-332](uc-332-raiatea-microscopy-scale-focus-quality-ferry.md) | Raiatea: microfotografie con scala, fuoco e revisioni AI | conservare pixel-size, configurazione ottica e trasformazioni crop/resize, bloccando misure e classificazioni non verificate |
| [UC-333](uc-333-dna-romeo-3d-print-fit-physical-acceptance-ferry.md) | DNA/Romeo: clip didattica stampata con misure e fit test | distinguere stampa completata, dimensioni misurate e accettazione fisica supervisionata di un pezzo non critico |

Vedi [indice del 22 novembre](INDEX-2026-11-22.md) per anti-duplicati, bearer, prove software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software/fisico eseguito; nessun risultato LoRa, metrologico o AI dichiarato; nessuna modifica a PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-23 — prova termica del checkpoint, infiltrazione scolastica, revisione degli schemi Romeo/Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-334](uc-334-student-lora-checkpoint-thermal-readiness-paired-trial.md) | Checkpoint LoRa: prontezza applicativa in condizioni ambientali ordinarie | distinguere ricevute e confondenti di prove sole/ombra senza affermare automaticamente un guasto termico o oltrepassare i limiti hardware |
| [UC-335](uc-335-school-soil-infiltration-method-provenance-courier.md) | Infiltrazione del suolo scolastico: comparabilità con metodo esplicito | non aggregare prove di vaschetta e di campo o campioni con stato idrico iniziale ignoto, anche se arrivano tramite relay in differita |
| [UC-336](uc-336-raiatea-romeo-schematic-netlist-review-ferry.md) | Raiatea / Romeo: disegno elettrico e netlist verificata | impedire che AI o ERC promuovano automaticamente uno schema ambiguo senza file nativo, connettività, hash, versione e approvazione docente |

Vedi [indice del 23 novembre](INDEX-2026-11-23.md) per anti-duplicazione, attori, bearer, test software pianificati, hardware reale, sicurezza e scenario messinese. **Solo documentazione:** nessun simulatore eseguito, nessun risultato fisico/termico/idrologico/elettrico dichiarato, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-24 — relay in movimento, kit di libri DNA, vibrazioni di condotte didattiche

| ID | Use case | Short purpose |
|---|---|---|
| [UC-337](uc-337-pedestrian-pass-by-versus-stop-lora-service-trial.md) | Relay mobile: passaggio senza fermarsi o breve sosta al checkpoint | confrontare consegne entro la finestra e coda residua con prova fisica controllata, senza tracciamento |
| [UC-338](uc-338-dna-offline-school-book-kit-completion-ferry.md) | DNA: composizione di kit scolastici multi-volume fra biblioteche offline | verificare completezza, alternative approvate e assegnazione univoca di ogni copia senza promettere disponibilità globale |
| [UC-339](uc-339-school-water-loop-contact-vibration-edge-leak-candidate-ferry.md) | IoT/edge AI: vibrazioni di condotta didattica e perdite candidate | separare segnali candidati, disturbi e riferimento indipendente con sintesi LoRa e dataset su bearer ricchi |

Vedi [indice del 24 novembre](INDEX-2026-11-24.md) per anti-duplicazione, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software/fisico eseguito, nessuna misura radio o accuratezza AI dichiarata, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-25 — buoni monouso offline, durata binaria IoT, significato delle formule Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-340](uc-340-offline-single-use-school-voucher-redemption.md) | Buoni didattici monouso presso due sportelli offline | distinguere verifica della firma da unicità del riscatto sotto partizione, confrontando autorità preassegnata e decisione online |
| [UC-341](uc-341-rural-demo-pump-runtime-bounded-state-evidence.md) | Durata ON/OFF di una pompa dimostrativa con eventi mancanti | calcolare limiti della durata nota e sconosciuta dopo transizioni perse, rimbalzi e riavvii senza inventare portata |
| [UC-342](uc-342-raiatea-accessible-math-notation-intent-review.md) | Raiatea: notazione matematica e significato nella lettura assistiva | verificare struttura, contesto e profilo di lettura, impedendo approvazioni di varianti ambigue o obsolete |

Vedi [indice del 25 novembre](INDEX-2026-11-25.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software/fisico eseguito, nessuna prestazione radio o assistiva dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-26 — coda eleggibile per contatto, recupero parti DNA, energia IoT

| ID | Use case | Short purpose |
|---|---|---|
| [UC-343](uc-343-contact-eligible-queue-head-of-line-blocking-trial.md) | Relay: blocco della testa della coda per destinazione non eleggibile | utilizzare contatti autorizzati senza perdere la custodia degli oggetti destinati a peer assenti, preservando dipendenze, budget ed equità |
| [UC-344](uc-344-dna-repair-cafe-donor-part-exclusivity-ferry.md) | DNA: riuso integrale o recupero di parti da un donatore | evitare promesse incompatibili e aggiornare l'inventario solo dopo autorizzazione, evento fisico e verifica |
| [UC-345](uc-345-school-dc-energy-counter-vs-sampled-power-ferry.md) | IoT: energia cumulata e potenza campionata con lacune | recuperare il totale quando il contatore è continuo, senza inventare la curva o sommare due rappresentazioni della stessa energia |

Vedi [indice del 26 novembre](INDEX-2026-11-26.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software/fisico eseguito, nessuna prestazione radio o energetica dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-27 — identità delle osservazioni, fenologia e sottotitoli Raiatea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-346](uc-346-observation-occurrence-vs-content-deduplication-trial.md) | Relay/IoT: contenuto identico e occorrenze distinte | riusare byte identici senza perdere eventi indipendenti né contare repliche di trasporto come nuove osservazioni |
| [UC-347](uc-347-school-phenology-onset-interval-courier.md) | Fenologia scolastica: intervalli di inizio fioritura | aggiornare intervalli e incertezza con visite in differita, senza confondere non osservato e assente |
| [UC-348](uc-348-raiatea-edited-video-caption-timeline-review-ferry.md) | Raiatea: sottotitoli e timeline di video didattici revisionati | evitare riuso fuori sincrono e legare cue, media, montaggio e approvazione alla versione esatta |

Vedi [indice del 27 novembre](INDEX-2026-11-27.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, biologica o assistiva dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-28 — fetch condiviso, medie circolari IoT e tassonomia AI

| ID | Use case | Short purpose |
|---|---|---|
| [UC-349](uc-349-persistent-content-need-coalescing-per-requester-fanout.md) | Richieste EXACT aggregate con consegna individuale | condividere fetch compatibili senza perdere scadenze, annullamenti e ricevute dei singoli richiedenti |
| [UC-350](uc-350-school-wind-direction-circular-summary-merge-ferry.md) | Vento scolastico: riepiloghi circolari ricomponibili | fondere segmenti angolari disgiunti e comparabili senza media ingenua, doppio conteggio o falsa direzione certa |
| [UC-351](uc-351-offline-ai-label-taxonomy-split-reannotation-ferry.md) | Dataset AI: divisione di classi e riannotazione selettiva | preservare label storiche e richiedere evidenze per classi figlie, senza fabbricare ground truth o metriche comparabili |

Vedi [indice del 28 novembre](INDEX-2026-11-28.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, meteorologica o AI dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-29 — risposte negative circoscritte, saturazione IoT e verifica PDF

| ID | Use case | Short purpose |
|---|---|---|
| [UC-352](uc-352-scoped-negative-content-lookup-cache-ferry.md) | Ricerca EXACT: cache negativa circoscritta | evitare retry inutili presso una cache senza trasformare un MISS locale in assenza globale |
| [UC-353](uc-353-school-light-sensor-saturation-range-evidence-ferry.md) | IoT: illuminamento fuori scala e cambio di sensibilità | distinguere misure valide, sature, mancanti e transizioni senza inventare valori o limiti |
| [UC-354](uc-354-raiatea-pdf-hidden-layer-redaction-release-gate.md) | Raiatea: verifica del PDF oscurato prima del rilascio | bloccare residui nascosti e indicizzazione non autorizzata, legando l'approvazione all'esatto derivato |

Vedi [indice del 29 novembre](INDEX-2026-11-29.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o di anonimizzazione dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-11-30 — micro-lotti, associazioni sensore/postazione e recupero chiavi

| ID | Use case | Short purpose |
|---|---|---|
| [UC-355](uc-355-batched-independent-capsule-selective-receipts.md) | Relay: micro-lotti indipendenti con ricevute selettive | sfruttare contatti brevi senza perdere o accettare falsamente singoli oggetti dopo un esito misto |
| [UC-356](uc-356-school-sensor-redeployment-channel-binding-evidence.md) | IoT: associazione verificata sensore-canale-postazione | sospendere attribuzioni ambigue dopo swap o sostituzione, preservando osservazioni grezze e revisioni |
| [UC-357](uc-357-encrypted-p2p-backup-key-recoverability-gate.md) | Backup P2P: gate di recuperabilità delle chiavi per snapshot | distinguere ciphertext integro, disponibilità autorizzata delle chiavi e restore effettivamente verificato |

Vedi [indice del 30 novembre](INDEX-2026-11-30.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o di sicurezza dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-01 — memoria probabilistica dei relay, controlli IoT, errata corrige cartacea

| ID | Use case | Short purpose |
|---|---|---|
| [UC-358](uc-358-relay-probabilistic-seen-filter-exact-escape.md) | Relay: falsi positivi dei filtri dei visti | evitare soppressione ripetuta di eventi nuovi tramite verifica esatta e recupero entro budget |
| [UC-359](uc-359-school-water-blank-carryover-quality-ferry.md) | IoT: campioni bianchi e trascinamento fra misure d'acqua | sospendere conclusioni da sessioni con controlli mancanti o falliti, preservando dati e revisioni |
| [UC-360](uc-360-raiatea-printed-pack-erratum-offline-reconciliation.md) | Raiatea: correzioni di dispense cartacee già distribuite | collegare errata corrige ed edizioni fisiche senza confondere aggiornamento PDF e verifica delle copie |

Vedi [indice del 1 dicembre](INDEX-2026-12-01.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o didattica dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-02 — carico storage dei relay, dinamica delle sonde, metriche edge AI

| ID | Use case | Short purpose |
|---|---|---|
| [UC-361](uc-361-relay-storage-write-overlap-service-trial.md) | Relay LoRa: scritture persistenti concorrenti | verificare servizio durante carico storage senza ACK anticipati né attribuzioni RF non osservate |
| [UC-362](uc-362-school-temperature-probe-response-lag-evidence-ferry.md) | IoT: ritardo dinamico delle sonde di temperatura | separare transitorio fisico, campionamento e ricezione con riferimento e incertezza |
| [UC-363](uc-363-distributed-ai-confusion-count-reconciliation-ferry.md) | Edge AI: metriche globali da matrici distribuite | ricomporre conteggi disgiunti, revisioni e denominatori senza media ingenua degli score |

Vedi [indice del 2 dicembre](INDEX-2026-12-02.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o AI dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-03 — feedback groupcast, restituzioni DNA e qualità del pluviometro

| ID | Use case | Short purpose |
|---|---|---|
| [UC-364](uc-364-groupcast-receipt-feedback-budget-trial.md) | Groupcast: feedback limitato e ricevute differite | aggregare richieste di riparazione e conservare prove individuali senza dedurre copertura dal silenzio |
| [UC-365](uc-365-dna-offline-cross-branch-library-return-custody.md) | DNA: restituzione presso una biblioteca diversa offline | distinguere deposito fisico, chiusura del prestito e rilascio della specifica copia |
| [UC-366](uc-366-school-rain-gauge-blockage-maintenance-window-evidence.md) | IoT: ostruzione del pluviometro e qualità retrospettiva | distinguere zero impulsi da assenza di pioggia e separare manutenzione da osservazioni ambientali |

Vedi [indice del 3 dicembre](INDEX-2026-12-03.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, ambientale o di servizio dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-04 — costo dell'osservazione, odometria rover, inventario per unità

| ID | Use case | Short purpose |
|---|---|---|
| [UC-367](uc-367-relay-observation-logging-overhead-paired-trial.md) | Relay LoRa: costo del logging di osservazione | distinguere servizio osservato e overhead diagnostico con testimone indipendente |
| [UC-368](uc-368-romeo-wheel-odometry-independent-distance-evidence.md) | Romeo/rover: odometria con riferimento indipendente | distinguere comandi, stima di distanza, misura fisica e consegna applicativa |
| [UC-369](uc-369-drill-supply-package-unit-conversion-reconciliation.md) | DNA/protezione civile: colli e unità in esercitazione | riconciliare quantità e composizioni versionate senza doppio conteggio padre/figlio |

Vedi [indice del 4 dicembre](INDEX-2026-12-04.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, robotica o di emergenza dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-05 — confini di sessione host, aliasing e notebook riproducibili

| ID | Use case | Short purpose |
|---|---|---|
| [UC-370](uc-370-host-adapter-session-boundary-recovery-trial.md) | Checkpoint LoRa: recupero dopo disconnessione adapter host | separare sessioni di parsing, identità del device e custodia degli oggetti dopo riapertura |
| [UC-371](uc-371-school-vibration-sampling-alias-evidence-ferry.md) | IoT/robotica: aliasing nel campionamento delle vibrazioni | distinguere frequenze apparenti e fisiche con profilo e riferimento indipendente |
| [UC-372](uc-372-raiatea-notebook-clean-kernel-reexecution-gate.md) | Raiatea: notebook riproducibili da kernel pulito | distinguere output salvato da evidenza di esecuzione ordinata sulla release esatta |

Vedi [indice del 5 dicembre](INDEX-2026-12-05.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o di riproducibilità dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-06 — percorsi di restore, cadute di tensione, ricalcolo dei fogli elettronici

| ID | Use case | Short purpose |
|---|---|---|
| [UC-373](uc-373-p2p-restore-target-path-collision-gate.md) | Backup P2P: collisioni dei percorsi nel restore | distinguere blob integri da albero materializzabile senza sovrascritture sul target |
| [UC-374](uc-374-relay-load-voltage-drop-source-cable-evidence.md) | Relay LoRa: caduta di tensione sotto carico | distinguere tensione a riposo, caduta lato sorgente/percorso e disponibilità del servizio |
| [UC-375](uc-375-raiatea-offline-spreadsheet-recalculation-dependency-gate.md) | Raiatea: ricalcolo offline dei fogli elettronici | verificare formule e dipendenze esatte senza promuovere valori cached o link non autorizzati |

Vedi [indice del 6 dicembre](INDEX-2026-12-06.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, elettrica o di recuperabilità dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-07 — calendari trasporti, lotti dei kit, punto di rugiada

| ID | Use case | Short purpose |
|---|---|---|
| [UC-376](uc-376-offline-transit-service-calendar-exception-ferry.md) | Trasporti offline: calendari ed eccezioni datate | materializzare una revisione coerente degli orari programmati senza inventare disponibilità reale |
| [UC-377](uc-377-dna-assembled-kit-component-lot-impact-ferry.md) | DNA/DNATrace: lotti e composizione dei kit | risalire ai kit potenzialmente interessati da un lotto, distinguendo montaggio corrente, storico e ignoto |
| [UC-378](uc-378-school-surface-dew-point-condensation-evidence-ferry.md) | IoT: punto di rugiada e superfici | combinare misure compatibili e incertezza senza dedurre condensa dalla sola umidità |

Vedi [indice del 7 dicembre](INDEX-2026-12-07.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, di servizio o metrologica dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-08 — spazio di ricostruzione, autoriscaldamento e split per oggetto

| ID | Use case | Short purpose |
|---|---|---|
| [UC-379](uc-379-reconstruction-peak-storage-admission-gate.md) | Ricostruzione EXACT: spazio temporaneo | ammettere delta e restore in base al picco locale, preservando la base fino al commit |
| [UC-380](uc-380-school-sensor-electronics-self-heating-paired-evidence.md) | IoT: autoriscaldamento dell'elettronica | distinguere variazioni ambientali da effetti del carico del logger con riferimento indipendente |
| [UC-381](uc-381-distributed-ai-physical-source-group-split-gate.md) | Dataset AI: split per oggetto fisico | evitare condivisione di gruppi correlati fra training e valutazione nonostante file e sedi differenti |

Vedi [indice dell'8 dicembre](INDEX-2026-12-08.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o AI dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-09 — quote offline, riferimenti verticali e file sparse

| ID | Use case | Short purpose |
|---|---|---|
| [UC-382](uc-382-dna-offline-bounded-allocation-rights-ferry.md) | DNA: quote di assegnazione offline | conservare il limite globale delle concessioni mediante diritti locali trasferibili senza doppio accredito |
| [UC-383](uc-383-school-water-level-vertical-datum-revision-ferry.md) | IoT: livelli idrici e riferimenti verticali | confrontare letture rispetto a uno zero comune verificato, con epoche e incertezze |
| [UC-384](uc-384-p2p-sparse-file-logical-byte-reconstruction-ferry.md) | Backup P2P: ricostruzione di file sparse | rappresentare regioni zero note, distinguere integrità logica, allocazione e chunk mancanti |
| [UC-385](uc-385-p2p-live-source-consistent-capture-gate.md) | Backup P2P: cattura coerente di sorgenti attive | distinguere byte integri da catture coerenti durante scritture concorrenti |
| [UC-386](uc-386-school-calibration-as-found-impact-review-ferry.md) | IoT/DNA: revisione dopo verifica fuori tolleranza | delimitare impatto storico e derivati senza applicare retroattivamente lo scostamento odierno |
| [UC-387](uc-387-edge-ai-detection-coordinate-transform-evidence-ferry.md) | Edge AI/Romeo: coordinate dei rilevamenti e letterbox | riportare box candidati al frame originale con trasformazione verificata, senza misure fisiche |

Vedi [indice del 9 dicembre](INDEX-2026-12-09.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna prestazione radio, metrologica o di ripristino dichiarata; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

Vedi [indice del 10 dicembre](INDEX-2026-12-10.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-11 — code aggregate, bagnatura fogliare e hard link

| ID | Use case | Short purpose |
|---|---|---|
| [UC-388](uc-388-school-open-day-aggregate-queue-evidence-ferry.md) | Open day: code aggregate offline | distinguere conteggio verificato, incompleto e obsoleto senza tracciare visitatori o promettere attese |
| [UC-389](uc-389-school-leaf-wetness-exposure-threshold-evidence-ferry.md) | IoT: bagnatura fogliare, esposizione e soglia | confrontare durata classificata, copertura e profili sensore senza dedurre rischio fitopatologico |
| [UC-390](uc-390-p2p-restore-hardlink-identity-graph-gate.md) | Backup P2P: identità e hard link | preservare gruppi di nomi dello stesso oggetto senza fondere file indipendenti di contenuto identico |

Vedi [indice dell'11 dicembre](INDEX-2026-12-11.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-12 — timeout locali, prezzi unitari e umidità del suolo

| ID | Use case | Short purpose |
|---|---|---|
| [UC-391](uc-391-relay-monotonic-counter-wrap-timeout-trial.md) | Relay: timeout al wrap del timer locale | distinguere attesa, scadenza locale e tempo ignoto senza perdere custodia |
| [UC-392](uc-392-dna-offline-unit-price-comparability-ferry.md) | DNA: confronto offline delle offerte per unità | normalizzare quantità e costi confrontabili senza presumere attualità o disponibilità |
| [UC-393](uc-393-school-soil-moisture-mass-volume-basis-evidence-ferry.md) | IoT: umidità del suolo per massa o volume | legare conversione e comparabilità a densità, metodo e riferimento validi |

Vedi [indice del 12 dicembre](INDEX-2026-12-12.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-13 — liste d'attesa, raffiche e symlink

| ID | Use case | Short purpose |
|---|---|---|
| [UC-394](uc-394-dna-offline-waitlist-cancellation-promotion-ferry.md) | DNA: lista d'attesa e riassegnazione offline | distinguere rinuncia, offerta temporanea e conferma senza doppia promozione |
| [UC-395](uc-395-school-wind-gust-cross-window-summary-ferry.md) | IoT: raffiche al confine fra segmenti | conservare bordi e qualità per ricomporre finestre mobili senza inventare campioni |
| [UC-396](uc-396-p2p-restore-symbolic-link-boundary-gate.md) | Backup P2P: symlink e confini di ripristino | conservare il riferimento senza seguire bersagli non autorizzati |

Vedi [indice del 13 dicembre](INDEX-2026-12-13.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-14 — griglie cartacee, medie temporali e pari merito top-k

| ID | Use case | Short purpose |
|---|---|---|
| [UC-397](uc-397-drill-printed-map-grid-reference-revision-gate.md) | Esercitazioni: coordinate di griglia e revisione della mappa | interpretare una cella soltanto nel profilo cartografico verificato |
| [UC-398](uc-398-school-irregular-sampling-time-weighted-summary-ferry.md) | IoT: medie temporali con campionamento irregolare | ricomporre integrale e durata valida senza inventare intervalli mancanti |
| [UC-399](uc-399-edge-ai-topk-tie-policy-evaluation-ferry.md) | Edge AI: pari merito alla soglia top-k | rendere confrontabili i conteggi mediante una policy di spareggio esplicita |

Vedi [indice del 14 dicembre](INDEX-2026-12-14.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito, nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-15 — soglie collettive, vento apparente e tile AI

| ID | Use case | Short purpose |
|---|---|---|
| [UC-400](uc-400-dna-offline-collective-order-threshold-ferry.md) | DNA: domanda collettiva a soglia minima | aggregare impegni revocabili fra sedi e distinguere candidato da decisione autorizzata |
| [UC-401](uc-401-romeo-mobile-apparent-wind-motion-correction-ferry.md) | Romeo/IoT: vento apparente e moto della piattaforma | correggere vettori con riferimento, velocità e allineamento validi |
| [UC-402](uc-402-edge-ai-overlapping-tile-detection-reconciliation-ferry.md) | Edge AI/Raiatea: riconciliazione di tile sovrapposti | riconciliare predizioni sullo stesso frame senza doppi conteggi né falsi round completi |

Vedi [indice del 15 dicembre](INDEX-2026-12-15.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, driver o firmware.

## Additions 2026-12-16 — fasce condivise, autorizzazioni di restore e tensori AI

| ID | Use case | Short purpose |
|---|---|---|
| [UC-403](uc-403-dna-offline-lab-bundle-timeslot-admission-ferry.md) | DNA: prenotazione congiunta laboratorio e strumenti | verificare durata e disponibilità comune, confermare tutte le risorse o nessuna |
| [UC-404](uc-404-p2p-restore-principal-acl-mapping-gate.md) | Backup P2P: mapping identità e ACL | distinguere byte integri da autorizzazioni effettive verificate sul target |
| [UC-405](uc-405-edge-ai-preprocessing-golden-tensor-admission-ferry.md) | Edge AI: sonde golden del tensore di ingresso | verificare preprocessing numerico prima dell'ammissione alla valutazione |

Vedi [indice del 16 dicembre](INDEX-2026-12-16.md) per anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-17 — oggetti smarriti, istogrammi e quiz offline

| ID | Use case | Short purpose |
|---|---|---|
| [UC-406](uc-406-dna-untagged-lost-property-private-claim-ferry.md) | DNA: oggetti smarriti senza tag e verifica riservata | abbinare annunci minimali e richieste senza trasformare il match in proprietà o doppio rilascio |
| [UC-407](uc-407-school-mergeable-histogram-quantile-bounds-ferry.md) | IoT: istogrammi e percentili ricomponibili | sommare conteggi compatibili e dichiarare limiti del quantile senza inventare misure raw |
| [UC-408](uc-408-raiatea-offline-quiz-choice-identity-permutation-gate.md) | Raiatea: identità delle opzioni nei quiz offline | legare risposte, permutazioni e chiavi alla versione esatta della domanda |

Vedi [indice del 17 dicembre](INDEX-2026-12-17.md) per anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-18 — revisioni ingredienti, covarianza e precisione temporale

| ID | Use case | Short purpose |
|---|---|---|
| [UC-409](uc-409-dna-offline-menu-ingredient-revision-gate.md) | DNA/Raiatea: ingredienti e sostituzioni di un menù offline | associare dichiarazioni revisionate al prodotto e alla scheda fisica verificata, senza inferire sicurezza alimentare |
| [UC-410](uc-410-school-paired-covariance-merge-ferry.md) | IoT: covarianza ricomponibile di coppie di misure | conservare momenti incrociati e denominatori per ricomporre statistiche bivariate su coppie valide |
| [UC-411](uc-411-p2p-restore-timestamp-precision-sync-gate.md) | Backup P2P: granularità temporale e sincronizzazione post-restore | non confondere size/mtime con identità dei contenuti o precisione temporale verificata |

Vedi [indice del 18 dicembre](INDEX-2026-12-18.md) per anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-19 — half-duplex, accordo sensori e fascicoli stampati

| ID | Use case | Short purpose |
|---|---|---|
| [UC-412](uc-412-school-relay-half-duplex-receive-blind-window-trial.md) | Relay LoRa: finestre cieche durante TX | isolare l'indisponibilità RX del medesimo relay e confrontare pianificazione applicativa |
| [UC-413](uc-413-school-paired-sensor-tolerance-agreement-ferry.md) | IoT: accordo fra sensori e conteggi entro tolleranza | ricomporre conteggi di coppie valide e scostamenti senza confondere correlazione e accordo |
| [UC-414](uc-414-raiatea-offline-printed-pack-collation-completeness-gate.md) | Raiatea: completezza e ordinamento delle dispense stampate | individuare pagine mancanti, duplicate o fuori ordine e verificare la copia fisica |

Vedi [indice del 19 dicembre](INDEX-2026-12-19.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-20 — degraded storage, material offcuts and distributed ROC-AUC

| ID | Use case | Short purpose |
|---|---|---|
| [UC-415](uc-415-student-relay-read-only-storage-degraded-service-trial.md) | Relay: servizio degradato con memoria in sola lettura | recuperare oggetti verificati senza promettere nuova custodia quando la persistenza fallisce |
| [UC-416](uc-416-dna-offline-material-offcut-cut-plan-ferry.md) | DNA: riuso degli sfridi e piani di taglio offline | verificare lunghezze per pezzo, perdite, riserve e nuovi residui fisici |
| [UC-417](uc-417-edge-ai-distributed-score-histogram-roc-auc-ferry.md) | Edge AI: ROC-AUC da conteggi distribuiti di punteggi | ricostruire confronti fra classi e sedi per score discreti o delimitare il risultato per fasce |

Vedi [indice del 20 dicembre](INDEX-2026-12-20.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-21 — stratified delivery, donated computers and threshold runs

| ID | Use case | Short purpose |
|---|---|---|
| [UC-418](uc-418-school-stratified-relay-delivery-comparison-ferry.md) | Rete scolastica: confronti stratificati di consegna | evitare inversioni da composizione diversa delle condizioni, con denominatori e pesi comuni |
| [UC-419](uc-419-dna-offline-donated-computer-media-release-gate.md) | DNA/DNATrace: donazione PC e rilascio dei supporti | subordinare la consegna al controllo autorizzato dell'inventario dei supporti e della revisione |
| [UC-420](uc-420-school-longest-threshold-excursion-merge-ferry.md) | IoT: massimo superamento consecutivo di soglia | ricomporre prefissi/suffissi e limiti del massimo run con campioni ignoti |

Vedi [indice del 21 dicembre](INDEX-2026-12-21.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-22 — transit stop sequence, thermal accumulation and offline rendering

| ID | Use case | Short purpose |
|---|---|---|
| [UC-421](uc-421-offline-transit-repeated-stop-sequence-gate.md) | Trasporti offline: fermate ripetute e sequenza | distinguere passaggi della stessa fermata, ordine e vincoli di salita/discesa |
| [UC-422](uc-422-school-thermal-degree-accumulation-profile-ferry.md) | IoT: accumulo termico sopra soglia | ricomporre integrale positivo o GDD giornaliero senza confondere metodi, soglie e lacune |
| [UC-423](uc-423-raiatea-offline-font-glyph-rendering-readiness-gate.md) | Raiatea: font e leggibilità HTML offline | recuperare dipendenze autorizzate e verificare rendering locale senza confondere integrità e fruibilità |
|---|---|---|

Vedi [indice del 22 dicembre](INDEX-2026-12-22.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-23 — volunteer role matching, nonlinear volume and paired model correctness

| ID | Use case | Short purpose |
|---|---|---|
| [UC-424](uc-424-dna-offline-volunteer-role-coverage-matching-ferry.md) | DNA: copertura simultanea dei ruoli | matching di candidati alternativi senza doppia assegnazione |
| [UC-425](uc-425-school-tank-nonlinear-volume-summary-ferry.md) | IoT: volumi e geometrie non lineari | convertire prima di aggregare e legare riepiloghi a curve valide |
| [UC-426](uc-426-edge-ai-paired-model-correctness-contingency-ferry.md) | Edge AI: confronto appaiato di due modelli | ricomporre le quattro celle di correttezza congiunta su campioni comuni |

Vedi [indice del 23 dicembre](INDEX-2026-12-23.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-24 — route evidence bounds, adjacent state transitions and dependency conflicts

| ID | Use case | Short purpose |
|---|---|---|
| [UC-427](uc-427-drill-accessible-route-graph-evidence-bounds.md) | Protezione civile: percorsi accessibili con evidenza incompleta | distinguere percorso verificato nel modello, percorso possibile e assenza di percorso nel grafo dichiarato |
| [UC-428](uc-428-school-adjacent-state-transition-matrix-merge-ferry.md) | IoT/Romeo: matrice delle transizioni ricomponibile | contare cambi di stato anche ai confini dei blocchi senza inventare transizioni nei buchi |
| [UC-429](uc-429-raiatea-offline-dependency-conflict-resolution-ferry.md) | Raiatea/P2P: conflitti fra dipendenze offline | trovare una combinazione coerente di versioni o spiegare incompatibilità e cataloghi incompleti |

Vedi [indice del 24 dicembre](INDEX-2026-12-24.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-25 — temporal shared capacity, lagged autocorrelation and physical workshop precedence

| ID | Use case | Short purpose |
|---|---|---|
| [UC-430](uc-430-school-temporal-shared-capacity-cut-trial.md) | Rete scolastica: capacità condivisa e taglio minimo temporale | delimitare il numero di chunk unici trasferibili entro scadenza, non solo la raggiungibilità |
| [UC-431](uc-431-school-lag-autocorrelation-boundary-summary-ferry.md) | IoT/Romeo: autocorrelazione ricomponibile | preservare prodotti a ritardi prefissati attraverso confini di blocchi |
| [UC-432](uc-432-dna-offline-cross-school-physical-workshop-precedence-ferry.md) | DNA: catena di lavorazioni fisiche offline | pianificare fasi in ordine con risorse esclusive, trasporto e verifica dell'input |

Vedi [indice del 25 dicembre](INDEX-2026-12-25.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-26 — restricted delivery waiting, biodiversity bitmap and coherent offline release activation

| ID | Use case | Short purpose |
|---|---|---|
| [UC-433](uc-433-school-delivery-restricted-wait-bounds-trial.md) | Rete scolastica: attesa limitata alla scadenza | confrontare il tempo alla consegna sulla coorte completa con limiti per esiti ignoti |
| [UC-434](uc-434-school-biodiversity-exact-richness-bitmap-ferry.md) | Biodiversità: ricchezza osservata tramite bitmap | ricomporre unioni e intersezioni esatte nel dizionario comune, comprese correzioni |
| [UC-435](uc-435-raiatea-offline-release-atomic-activation-session-pin.md) | Raiatea/P2P: attivazione coerente delle release | mantenere sessioni e asset della stessa versione, evitando attivazioni parziali |

Vedi [indice del 26 dicembre](INDEX-2026-12-26.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-27 — cross-edition assignments, hysteresis summaries and selective AI evaluation

| ID | Use case | Short purpose |
|---|---|---|
| [UC-436](uc-436-raiatea-dna-cross-edition-assignment-anchor-ferry.md) | DNA/Raiatea: esercizi fra edizioni di libri riutilizzati | mappare compiti concreti su edizioni diverse con revisione didattica e copertura delle ancore |
| [UC-437](uc-437-school-hysteresis-state-transducer-summary-ferry.md) | IoT/Romeo: isteresi ricomponibile | comporre stato e conteggio dei cambi condizionati allo stato iniziale anche con lacune |
| [UC-438](uc-438-edge-ai-distributed-selective-risk-coverage-ferry.md) | Edge AI: curva rischio/copertura distribuita | ricostruire il compromesso tra astensione ed errore per soglie prefissate e label tardive |

Vedi [indice del 27 dicembre](INDEX-2026-12-27.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-28 — rain-rate calibration, loan-kit consumption and multilabel evaluation

| ID | Use case | Short purpose |
|---|---|---|
| [UC-439](uc-439-school-rain-gauge-rate-dependent-calibration-ferry.md) | IoT: calibrazione pluviometrica dipendente dal flusso | ricomporre conteggi per regime con profilo e incertezza, senza inventare intensità |
| [UC-440](uc-440-dna-offline-loan-kit-consumable-return-reconciliation.md) | DNA/DNATrace: prestiti con parti consumabili | riconciliare consumo, restituzione e prontezza del prossimo kit |
| [UC-441](uc-441-edge-ai-multilabel-sample-exact-match-summary-ferry.md) | Edge AI: errori multilabel per campione | ricostruire subset accuracy e Hamming loss senza trasferire predizioni individuali |

Vedi [indice del 28 dicembre](INDEX-2026-12-28.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-29 — checkpoint outage resilience, directional energy and metamorphic AI tests

| ID | Use case | Short purpose |
|---|---|---|
| [UC-442](uc-442-school-temporal-checkpoint-outage-resilience-trial.md) | Rete scolastica: resilienza alla perdita di checkpoint | confrontare raggiungibilità temporale con e senza un ruolo relay, su destinatari e scadenza fissi |
| [UC-443](uc-443-school-bidirectional-energy-register-summary-ferry.md) | IoT: registri energetici bidirezionali | conservare energia in entrata e uscita separatamente senza perdere informazione nel saldo |
| [UC-444](uc-444-edge-ai-label-preserving-metamorphic-pair-ferry.md) | Edge AI/Romeo: test metamorfici su coppie | distinguere stabilità della predizione, correttezza e coppie non comparabili |

Vedi [indice del 29 dicembre](INDEX-2026-12-29.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-30 — crossed receiver trials, areal rainfall and keyboard task readiness

| ID | Use case | Short purpose |
|---|---|---|
| [UC-445](uc-445-school-board-station-crossed-receiver-trial.md) | Rete scolastica: scambio incrociato schede/postazioni | separare differenze di scheda, sede e interazione tramite blocchi incrociati |
| [UC-446](uc-446-school-areal-rainfall-weighted-coverage-ferry.md) | IoT: media areale di precipitazione con copertura | ricomporre contributi spaziali a dominio fisso senza trasformare lacune in zero |
| [UC-447](uc-447-raiatea-offline-keyboard-task-readiness-gate.md) | Raiatea: navigazione da tastiera offline | verificare task da tastiera su release e profilo esatti, senza certificazione globale |

Vedi [indice del 30 dicembre](INDEX-2026-12-30.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2026-12-31 — multiflow service, pan evaporation and Unicode search

| ID | Use case | Short purpose |
|---|---|---|
| [UC-448](uc-448-school-temporal-multiflow-max-min-service-trial.md) | Rete scolastica: equità tra più flussi su contatti condivisi | confrontare throughput totale e quota minima servita entro scadenza con capacità temporali condivise |
| [UC-449](uc-449-school-pan-evaporation-water-balance-ferry.md) | IoT: evaporazione da vaschetta con bilancio e lacune | separare evaporazione, pioggia, rabbocchi e perdite non spiegate in misure scolastiche |
| [UC-450](uc-450-raiatea-offline-unicode-search-profile-source-anchor.md) | Raiatea: ricerca Unicode offline con ancoraggio alla sorgente | recuperare varianti testuali senza confondere simboli tecnici o alterare byte e citazioni |

Vedi [indice del 31 dicembre](INDEX-2026-12-31.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2027-01-01 — contact order, load-cell creep and affine units

| ID | Use case | Short purpose |
|---|---|---|
| [UC-451](uc-451-school-temporal-contact-order-counterfactual-trial.md) | Rete scolastica: ordine controfattuale dei contatti | isolare l'effetto dell'ordine temporale mantenendo coppie, conteggi e capacità nel modello |
| [UC-452](uc-452-school-load-cell-creep-recovery-evidence-ferry.md) | IoT/DNATrace: pesata sotto carico costante e recupero | distinguere variazioni della lettura, condizioni del banco e recupero dello zero |
| [UC-453](uc-453-raiatea-iot-affine-unit-point-interval-conversion-gate.md) | Raiatea/IoT: conversione tipizzata punto/intervallo | non applicare offset alle differenze, conservando profilo, precisione e ancoraggio alla sorgente |

Vedi [indice del 1 gennaio](INDEX-2027-01-01.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.

## Additions 2027-01-02 — shared broadcast cost, logarithmic pH and conditional precision

| ID | Use case | Short purpose |
|---|---|---|
| [UC-454](uc-454-school-temporal-broadcast-joint-recipient-cost-trial.md) | Rete scolastica: costo condiviso di una trasmissione a più riceventi | confrontare costo TX per consegna a più destinatari con ricezioni congiunte e contatti successivi |
| [UC-455](uc-455-school-ph-logarithmic-activity-summary-ferry.md) | IoT/Raiatea: aggregazione del pH su scala logaritmica | distinguere media dei pH e trasformazione della media delle attività senza dedurre il pH di una miscela |
| [UC-456](uc-456-edge-ai-prevalence-conditioned-positive-predictive-value-ferry.md) | Edge AI: precisione positiva condizionata alla frequenza degli eventi | separare precisione osservata e proiezioni condizionate a frequenze di classe differenti |

Vedi [indice del 2 gennaio](INDEX-2027-01-02.md) per confronto anti-duplicati, attori, bearer, software, hardware, privacy e scenario messinese. **Solo documentazione:** nessun test software o fisico eseguito; nessuna modifica al PHY LoRa congelato, MAC, firmware o driver.
