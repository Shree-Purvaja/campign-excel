**BAJAJ MARKETS  
ONE-TO-ONE AI DECISIONING SYSTEM**

**Canonical Project Understanding and Context Source**

Version 1.0 \| 1 September 2026

**Purpose**  
Provide a durable, source-grounded mental model of the business problem, data contracts, transformer state model, contextual-bandit decision loop, attribution, experimentation, and budget constraints. This document is intended to be attachable as future context for both human engineers and AI agents.

**Current business scope: unsecured loans only**

| **Important:** This document distinguishes the intended project contract from repository/runtime facts. Where the latest business clarification supersedes an older repository description, the difference is preserved explicitly rather than silently reconciled. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Document Control and Source Precedence

| **Item**                     | **Definition**                                                                                                                         |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Document status              | Canonical project-understanding source for future agents and humans.                                                                   |
| Effective date               | 1 September 2026.                                                                                                                      |
| Business scope               | Bajaj Markets unsecured-loan communication decisioning. Credit cards and other product families are outside the first use case.        |
| Primary objective            | Increase AIP while maintaining CPAIP and the use-case budget constraints.                                                              |
| Primary representation model | NVTabular + XLNet/Transformers4Rec, d_model=192.                                                                                       |
| Primary decision model       | Vowpal Wabbit contextual bandit with ADF action features; observational MTR warm start, live DR learning once true propensities exist. |

## Source precedence

1.  Latest user-confirmed business/project clarifications in the 1 September 2026 project discussion are authoritative for intended semantics and scope.

2.  The three uploaded repository documents are authoritative for implemented code/runtime behavior as of their stated review dates, unless explicitly superseded by the confirmed intended contract.

3.  External official documentation is used only to validate organizational background or library semantics; it does not override the project-specific contract.

4.  When a field, timing rule, reward value, or operating policy is not explicitly defined by these sources, this document marks it as open rather than inventing a value.

| **Future-agent rule:** Do not silently convert recommendations in this document into implemented facts. Statements labeled Open Design, Future Scope, Recommendation, or Alignment Required are not current guarantees. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# Executive Summary

The project is a one-to-one AI communication decisioning system for Bajaj Markets, operated by Bajaj Finserv Direct Limited. Bajaj Markets is a financial marketplace that distributes products from multiple financial institutions; the current project scope is restricted to unsecured loans. **The first use case is to improve Approved-in-Principle (AIP) outcomes while controlling Cost per AIP (CPAIP) and a fixed 30-day marketing budget.**

The system is intentionally split into three learning layers: **(1) ETL and canonical event construction, (2) a sequential XLNet-based state model, and (3) a contextual-bandit communication policy.** The transformer represents the customer state; the bandit chooses the communication treatment. They solve different problems and must not be conflated.

| **Layer**                       | **Primary responsibility**                                                                     | **Key output**                                                                        |
|---------------------------------|------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| ETL / Gold Parquet              | Normalize client data and create a canonical event stream and selected point-in-time counters. | Event-level Parquet keyed by context_id/application_id and ordered by event_datetime. |
| NVTabular + XLNet               | Create leakage-safe sequences/labels and learn a compact behavioral state.                     | Latest-valid 192-dimensional customer context vector plus prediction heads.           |
| Contextual bandit               | Choose among allowed communication treatments and learn from logged intervention outcomes.     | Channel + creative theme + send-time bucket, with real selection propensity logged.   |
| Governance / budget / execution | Constrain what may be done and execute the selected communication.                             | Eligible slate, campaign send, cost ledger, attribution, feedback.                    |

| **Current learnable action scope:** The current intended RL action is channel x creative_theme x time_bucket. The lender/offer is predetermined upstream. NO_SEND and learnable communication cadence are future scope. day_of_week is currently a prediction head, not an RL action feature. |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 1. Business Context and Commercial Objective

## 1.1 Bajaj Markets context

Bajaj Markets is the B2C financial marketplace of Bajaj Finserv Direct Limited. Its official public material describes a marketplace spanning loans, credit cards, insurance, investments and other financial products, distributed through partnerships with banks and financial institutions. This matters to the decisioning design because lender/offer eligibility is an upstream business constraint, not something the communication policy is currently authorised to decide.

Source basis: \[W1\] Bajaj Markets official About Us and public product pages.

## 1.2 Current product scope

The broader Bajaj Markets platform covers many product families, but this project is currently focused on unsecured lending. Within unsecured lending the business has multiple loan products (for example the internally referenced SOL, BOL, CAL and DOL families). Credit cards exist within the broader unsecured business context but are explicitly outside the first decisioning use case described here. The project should therefore be reasoned about as a loan decisioning system until the scope is deliberately expanded.

## 1.3 Funnel and first use case

| **Funnel area** | **Business interpretation in this project**                        |
|-----------------|--------------------------------------------------------------------|
| Presales        | Lead generation / getting a customer to enter the loan journey.    |
| Midsales        | AIP (Approved in Principle). This is the first optimization focus. |
| Sales           | Disbursement / disbursal volume.                                   |

**First use-case objective:** increase AIP while keeping CPAIP within an agreed threshold and staying inside the 30-day use-case marketing budget and operational constraints.

## 1.4 Business KPI definitions

| **KPI**  | **Canonical definition**                                                                                            | **Notes**                                                                                                                                       |
|----------|---------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| AIP      | Approved in Principle. Operationally identified when journey_substage = "Push to Partner" for the loan application. | The target event is masked/removed from model input when used as the outcome label.                                                             |
| AIP rate | Attributed AIPs divided by the relevant experimental audience denominator.                                          | Recommended primary pilot denominator is assigned audience (intention-to-treat style), with contact/delivery funnel rates as secondary metrics. |
| CPAIP    | Total marketing spend for the campaign/use case divided by total attributed AIPs.                                   | Units are currency per AIP; it is not inherently a percentage.                                                                                  |
| COA      | Total marketing spend divided by total disbursal volume.                                                            | This is the client/project definition even though the name may be interpreted differently elsewhere.                                            |

| **KPI normalization required:** An example business statement used a 3% AIP target on a 100k audience (3,000 AIPs), while also describing CPAIP using a percentage. Under the confirmed formula CPAIP is spend/AIPs and therefore has currency-per-AIP units. The production use-case contract should store AIP target and CPAIP threshold as separate typed fields. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 2. Use-Case Contract

A use case is the business boundary within which the RL policy operates. For the first pilot the audience is fixed and there is a single use case. In future runs, the marketer will provide SQL-based audience selection and the system will admit customers according to that query while preserving treatment assignment and lineage.

| **Use-case input**    | **Current meaning**                                                                         |
|-----------------------|---------------------------------------------------------------------------------------------|
| Audience              | Fixed pilot cohort for the first run; future design supports marketer SQL selection.        |
| Business period       | 30 days.                                                                                    |
| Product scope         | Unsecured loans only.                                                                       |
| Offer/lender          | Already determined before the RL policy is invoked.                                         |
| AIP target            | Business target defined relative to audience size, e.g. 3% of a 100k audience = 3,000 AIPs. |
| CPAIP target          | Hard business threshold, to be stored as currency per AIP.                                  |
| Total budget          | Hard 30-day campaign/use-case budget.                                                       |
| Daily spend limits    | Minimum and maximum daily spend constraints.                                                |
| Channel allowance     | Budget/channel availability rules.                                                          |
| Exploration allowance | Business allowance controlling how much policy exploration is permitted.                    |

# 3. Canonical End-to-End Architecture

```text
CLIENT DATA / REDSHIFT
    |
    v
ETL: Silver -> Gold -> Gold Parquet
    |  canonical events + safe counters such as sent_count
    v
AI DECISIONING TRAINER
    |  allowlisted fields + trainer-derived PIT features
    |  AIP labels / censoring
    |  NVTabular train-only fit + user-disjoint split + sequences
    v
XLNet / Transformers4Rec
    |  primary binary head: is_aip
    |  auxiliary binary + next-item heads
    v
LATEST 192-D CUSTOMER STATE
    |  refreshed after meaningful app/web/open/click activity
    +--------------------+
                         |
PIT USER / OPERATIONAL FEATURES
                         |
                         v
PRE-RL GOVERNANCE + USE-CASE CONSTRAINTS
    consent -> frequency -> suppression -> eligible channel/time/theme slate
                         |
                         v
VW CONTEXTUAL BANDIT (ADF)
    historical warm start: MTR (observational only)
    live learning: DR with genuine logged propensity
                         |
                         v
SELECT channel + creative_theme + future time_bucket
                         |
                         v
CAMPAIGN BUNDLER / HUMAN TEMPLATE ASSIGNMENT / SEND
                         |
                         v
CAMPAIGN_SENT -> spend recognition -> response events
                         |
                         v
UTM ATTRIBUTION -> funnel outcome -> mature reward/cost
                         |
                         v
EXACTLY-ONCE LEARNING -> new checkpoint -> next decisions
```

Source basis: \[C\], \[S1\], \[S2\], \[S3\].

# 4. ETL and Gold Parquet Contract

## 4.1 Responsibility of ETL

The ETL repository is a Redshift-centric Silver-to-Gold pipeline. It normalizes profile, transaction, offer, campaign-response and Adobe/web/app sources, creates customer-level campaign features, builds unified Gold Events, and exports event-level Parquet. The ETL is not itself the final training-label authority. The trainer is responsible for selecting model-safe fields and constructing the point-in-time training contract.

Source basis: \[S1\] AI Campaign ETL architecture assessment.

## 4.2 Important leakage boundary

The ETL assessment identified that active Gold Events can attach the current customer feature-store row to historical events using context_id without an as-of condition. Therefore the Gold Parquet cannot be treated as automatically point-in-time safe merely because it is event ordered. The trainer intentionally ignores most of these potentially unsafe current-state columns and constructs its own point-in-time features from the event history and approved sources.

| **Hard invariant:** Gold Parquet is the canonical event source, but the trainer feature allowlist and point-in-time derivation are the leakage boundary for model training. |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 4.3 Current Gold Parquet schema supplied for the project mental model

| **Column**           | **Type / contract**                       |
|----------------------|-------------------------------------------|
| application_id       | string                                    |
| context_id           | string                                    |
| event_datetime       | timestamp\[ns\]                           |
| event_name           | string                                    |
| journey_stage        | string                                    |
| journey_substage     | string                                    |
| site_subsection      | string                                    |
| channel_id           | string                                    |
| platform_type        | string                                    |
| product_id           | string                                    |
| partner_id           | string                                    |
| trigger_type         | string                                    |
| time_bucket          | string                                    |
| visitnum             | double                                    |
| utm_source           | string                                    |
| utm_medium           | string                                    |
| utm_campaign         | string                                    |
| source_type          | string                                    |
| campaign_name        | string                                    |
| session_id           | string                                    |
| channel              | string                                    |
| utm_channel          | string                                    |
| day_of_week_num      | string                                    |
| initiated_by         | string                                    |
| user_created_ts      | timestamp\[ns\]                           |
| source               | string                                    |
| customer_type        | string                                    |
| gender               | string                                    |
| age_band             | string                                    |
| bfl_etb_ntb_ptb_flag | bool                                      |
| company_sub_category | string                                    |
| mcf_status           | double                                    |
| ecf_status           | double                                    |
| wcf_status           | double                                    |
| rcs_status           | double                                    |
| etp_ntp_flag         | bool                                      |
| model_flag           | string                                    |
| salary_source        | string                                    |
| sent_count           | numeric / cumulative before current event |

| **Schema note:** cibil_band is a confirmed desired point-in-time property for RL/user context, but it was not present in the latest pasted Gold Parquet column list. Its authoritative source path should be documented before the final feature contract is frozen. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 4.4 sent_count semantics

sent_count exists to reduce the extreme class imbalance caused by campaign_sent events, which were approximately 67% of the event population in the observed dataset. The confirmed semantic contract is: for an event at time t, sent_count(t) equals the number of campaign sends that occurred before that event. It must not include future sends relative to the event.

campaign_sent may be retained or removed from trainer sequences by configuration/experiment. campaign_open and campaign_click remain in the event stream because they are direct customer responses to an intervention. Future features such as channel-specific send counts (WA/SMS/RCS) and time since last send are explicitly future scope and must not be assumed present today.

# 5. Training Dataset, Point-in-Time Features, and Label Semantics

## 5.1 Application horizon

For the current unsecured-loan scope, an application has a 30-day validity/expiry period. The AIP label is therefore defined against the 30 days following application creation, not an arbitrary next-event horizon.

## 5.2 Primary label: is_aip

```text
is_aip = 1
    if the application reaches journey_substage = "Push to Partner"
    within 30 days of application creation

is_aip = 0
    only if the required observation period is mature and
    no qualifying "Push to Partner" event occurs

is_aip_observed = indicator that the 30-day outcome horizon is sufficiently observed
```

The target event row itself ("Push to Partner") is masked/removed from the model input. The project also maintains an observed-period indicator so examples without sufficient future observation are not silently treated as negatives.

| **Leakage rule:** Removing the target row is necessary but the training example must also exclude any other post-target or post-cutoff event that reveals the future outcome. The model input for a prediction at cutoff t must contain only information available at or before t. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 5.3 Auxiliary binary labels

| **Label**   | **Meaning**                                                                                                                                               |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| is_aip_top5 | Binary outcome indicating AIP associated with one of the top five most valuable partner institutions to Bajaj Finserv Direct/Bajaj Markets as a business. |
| is_bfl_aip  | Binary outcome indicating an AIP specifically associated with Bajaj Finance Limited (BFL).                                                                |

## 5.4 Trainer-derived point-in-time features

The trainer will derive model-safe historical features such as prior_aip, prior_application and aip_counts rather than trusting current-state customer aggregates attached to historical Gold rows. These features must be computed using only history available at or before the represented event/cutoff.

| **Do not assume per-row label grain:** The confirmed business label is application-horizon based. The exact way that label is materialized onto rolling sequence prefixes/windows must be defined by the trainer implementation so a sequence ending before the AIP is supervised correctly without leaking later events. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 6. NVTabular Preprocessing and Sequence Construction

NVTabular is used for large-scale preprocessing, feature engineering, categorification/normalization, sequence grouping, encoding and persistence. In the trainer, the fitted workflow is a training artifact and must be reused at inference rather than refit.

Source basis: \[S2\] trainer documentation; \[W2\] NVIDIA NVTabular documentation.

| **Contract**       | **Project understanding**                                                                                                                                            |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Group key          | context_id.                                                                                                                                                          |
| Ordering           | event_datetime.                                                                                                                                                      |
| Group completeness | The NVTabular grouping path performs the required shuffle/group ownership by context_id before sequence aggregation.                                                 |
| Split              | User-disjoint train/validation/test. Workflow is fit on train only.                                                                                                  |
| Sequence mode      | Latest-tail and optional rolling windows; sequence length is a configuration parameter separate from physical Parquet partitioning.                                  |
| Target safety      | Target columns and future outcome sources are excluded from encoder input.                                                                                           |
| campaign_sent      | Can be included or excluded from the sequence depending on the training experiment. sent_count preserves communication pressure when individual sends are compacted. |

# 7. XLNet / Transformers4Rec Customer-State Model

## 7.1 Model purpose

The transformer is a sequential state model, not the intervention policy. Its purpose is to compress the customer's recent behavior and journey context into a learned state representation that is useful for predicting AIP and related sequence targets. The downstream contextual bandit consumes that representation when deciding communication treatment.

## 7.2 Confirmed architecture

| **Parameter**  | **Value** |
|----------------|-----------|
| d_model        | 192       |
| n_layer        | 4         |
| n_head         | 6         |
| Per-head width | 32        |
| batch_size     | 1024      |

The latest-valid hidden state from the causal XLNet body is the 192-dimensional context vector supplied downstream. Transformers4Rec supports XLNet bodies and multiple prediction heads over sequential inputs, which is consistent with the project architecture.

Source basis: \[C\], \[S2\], \[W3\].

## 7.3 Prediction heads

| **Head class**           | **Head**         | **Role**                                                                                                  |
|--------------------------|------------------|-----------------------------------------------------------------------------------------------------------|
| Primary binary           | is_aip           | Predict AIP within the 30-day application horizon. This is the primary business representation objective. |
| Auxiliary binary         | is_aip_top5      | Force the shared representation to retain signal relevant to strategically valuable partner AIPs.         |
| Auxiliary binary         | is_bfl_aip       | Force the representation to retain signal relevant to BFL-specific AIP.                                   |
| Next-item / next-feature | journey_substage | Model journey progression.                                                                                |
| Next-item / next-feature | channel          | Model observed communication/interaction modality.                                                        |
| Next-item / next-feature | time_bucket      | Model temporal interaction pattern.                                                                       |
| Next-item / next-feature | day_of_week      | Model weekday pattern; this is not currently an RL action feature.                                        |

The multi-task design is intended to make the 192-dimensional state useful for downstream decisioning instead of optimizing only a generic next-event objective. The exact task weights and final numeric reward mapping are separate configuration/model-selection questions.

# 8. Production Context Inference

The production inference runtime reconstructs the approved trainer graph from bundle metadata, applies the saved NVTabular workflow without fitting, loads weights strictly, and publishes one latest state per eligible user with lineage metadata. The trainer is the architecture authority; the standalone runtime carries a strict parity responsibility.

Source basis: \[S2\].

## 8.1 State refresh triggers

The intended customer context vector is refreshed as soon as the user generates a meaningful behavioral event on app/web or interacts with a campaign through open/click. The vector is therefore event-responsive rather than purely a nightly static feature.

```text
state V1
   -> app/web event
state V2
   -> campaign open
state V3
   -> campaign click
state V4
```

The RL state is not just the transformer vector. It is the 192-dimensional state plus a deliberately reduced set of accurate point-in-time operational/customer properties such as age_band, cibil_band, recent communication counts and other approved features. The project explicitly prefers fewer reliable PIT features to a larger but temporally unsafe set.

# 9. Contextual-Bandit Decision Problem

## 9.1 Why a contextual bandit

The policy repeatedly observes a customer state, chooses one communication treatment from a constrained action slate, observes only the outcome of the action actually taken, and updates from that partial feedback. Vowpal Wabbit cb_explore_adf is appropriate to this structure because actions have their own features and the eligible slate can vary by customer.

Source basis: \[S3\], \[W4\].

## 9.2 RL state

```text
S_t = [ XLNet context vector (192 dimensions),
        approved point-in-time customer/operational features ]
```

The user properties are intentionally being reduced from the current documented 38-feature implementation to only features that are available and accurately point in time. age_band and cibil_band are confirmed desired properties. Budget is not a customer-state feature; it is a hard external constraint.

## 9.3 What the policy is authorized to decide

| **Dimension**            | **Current status**                                                                                     |
|--------------------------|--------------------------------------------------------------------------------------------------------|
| Audience / who           | Not currently learned by the bandit. The use case defines the audience; governance can block/suppress. |
| Offer / lender           | Not an RL choice. Eligibility/business logic determines the offer/lender upstream.                     |
| Channel                  | Current RL action dimension.                                                                           |
| Creative theme           | Current RL action dimension; optimization is intentionally at theme level, not template level.         |
| Send-time bucket         | Current intended RL action dimension. The model must genuinely choose among future valid buckets.      |
| day_of_week              | Prediction head only in the intended design; not a current RL action feature.                          |
| NO_SEND                  | Future scope.                                                                                          |
| How many times / cadence | Future scope.                                                                                          |

| **Implementation alignment required:** The current RL repository guide describes day and time as part of the action catalogue and a daily slate builder. The latest confirmed intended contract supersedes that conceptual scope: day_of_week is a prediction head, while time_bucket remains the action choice. The runtime/action catalogue should be kept aligned with this intended contract before final production claims. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 9.4 Time-bucket choice

The policy must not be invoked after the send time has already been externally fixed. For example, a decision taken in the morning may legitimately choose an afternoon or evening time bucket if both remain feasible. The exact production scheduling mechanics are still to be finalized, but the semantic requirement is clear: time is a genuine treatment dimension, not merely metadata.

# 10. Historical Warm Start and Live Online Learning

## 10.1 Historical data limitation

The client does not have historical randomized campaign logs with known action-selection propensities. Therefore legacy marketing data cannot support unbiased propensity-based off-policy evaluation or be treated as if it came from a randomized logging policy.

## 10.2 Observational warm start: MTR

Historical model initialization uses an observed-action-only Multi Task Regression (MTR) path. The historical example is reduced to the action that actually occurred; no synthetic counterfactual slate probability is invented. A probability of 1.0 in that single-action training example reflects the constructed one-action example, not the historical marketer's real behavior policy.

| **Interpretation:** MTR historical training is an observational warm start only. It must not be described as unbiased contextual-bandit evidence, randomized experimentation, or valid historical OPE. |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 10.3 Live learning: DR

Once the project policy itself starts making decisions, it logs the complete eligible slate and the genuine selection probability/propensity of the chosen action. Those live interactions can then be learned with a Doubly Robust (DR) contextual-bandit estimator. Vowpal Wabbit contextual-bandit labels explicitly include action cost and selection probability, which is why preserving the real propensity is non-negotiable.

Source basis: \[S3\], \[W4\].

## 10.4 User definition of online learning

Online learning in this project means: the RL agent takes a decision, the feedback loop matures and attributes the resulting funnel outcome, the business cost/reward is calculated and sent back to the agent, the agent updates its weights, and subsequent decisions use the updated policy/checkpoint. It does not require learning synchronously inside the original HTTP decision call.

# 11. Governance and Eligible Action Slates

The current RL repository enforces governance before the model. Channel consent, frequency limits and suppression remove illegal or operationally invalid actions from the user's slate. This ordering is a fundamental learning invariant: the model should never choose an action that a downstream layer silently substitutes after the probability was logged.

Source basis: \[S3\].

| **Gate**        | **Function**                                                                    |
|-----------------|---------------------------------------------------------------------------------|
| Consent         | Remove channels the customer is not callable on.                                |
| Frequency       | Remove channels/customer opportunities that would violate rolling contact caps. |
| Suppression     | Apply business exclusions before policy choice.                                 |
| Budget / pacing | Hard constraint outside reward; design/integration remains open.                |

The offer/lender eligibility set is likewise upstream of the RL policy. The policy is allowed to communicate an already-determined offer; it is not authorized to pick the lender or change loan eligibility.

# 12. Decision Lifecycle, Bundling, and Execution

The implemented RL platform freezes the exact model input and probability distribution for every decision, writes deterministic decision identities, and uses separate lifecycle states for bundling, execution, feedback and learning. This is more than auditability: delayed contextual-bandit learning is only valid if the later label is applied to the exact example that generated the logged propensity.

| **Artifact/table concept** | **Why it exists**                                                                            |
|----------------------------|----------------------------------------------------------------------------------------------|
| Inference stage            | Captures what context/slate was assembled before the model.                                  |
| Decision artifact          | Freezes the literal VW example, checksum, selected action and full probability distribution. |
| Decision log               | Operational state used by screens and downstream workflow.                                   |
| Learning ledger            | Enforces exactly-once learning for a matured decision/reward/model combination.              |
| Model registry/checkpoint  | Makes model lineage and promotion explicit.                                                  |

Creative optimization is at theme level. A human/template layer maps the selected theme to an actual message template, so template quality remains an execution/content variable rather than a separate RL action in the current scope.

## 12.1 Decision cadence contract

The latest business clarification states that the decision loop advances after each campaign send, and later customer events are incorporated into the next decision rather than canceling an already-made decision. Once a decision has been frozen, a subsequent app/web/open/click event does not retroactively replace it. This preserves propensity integrity.

| **Alignment note:** The current repository guide also describes once-per-customer-per-day scheduled decisioning. The intended product cadence and the production scheduler should be explicitly reconciled; this document does not invent which scheduler will ultimately be authoritative. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 13. Feedback, Attribution, and Outcome Maturity

## 13.1 AIP maturity

An application outcome becomes a valid AIP positive if the qualifying target event occurs within the 30-day application horizon. A non-AIP can be treated as a mature negative only after the relevant 30-day observation period is complete and no target event occurred. Examples whose required future period is not yet observed remain censored/unobserved rather than being forced to zero.

## 13.2 Campaign attribution

The client has UTM-based attribution that can link campaign interactions to the appropriate commercial journey/application. The attribution rule is not a naive global last-touch across unrelated products. In the example where Campaign A is the relevant loan journey and a later Campaign B belongs elsewhere, A retains the credit when the AIP is linked to A through the attribution contract.

| **Situation**                                                                                                          | **RL attribution**                                                               |
|------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Qualifying campaign click exists and leads to the AIP journey                                                          | Attribute to the linked/relevant clicked campaign.                               |
| No qualifying click, but there was a system intervention/open before an AIP that is attributed to the campaign journey | Fallback attribution may assign the reward to the last relevant opened campaign. |
| AIP is fully organic and there was no system intervention                                                              | No RL reward; the policy did not cause an intervention.                          |

| **Causality warning:** UTM/last-interaction attribution is the business reward-assignment rule. It is not by itself proof of causal lift. Causal lift is established by the randomized treatment/control experiment, not by attribution logic alone. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

## 13.3 Lead-stage boundary

When a user reaches the presales lead stage, the current traditional system stops additional prospecting communications and moves the customer into predefined journeys. Therefore the RL policy being designed here primarily controls pre-lead communication; downstream lead-to-AIP/disbursement handling can continue under existing journeys. The experiment must keep those downstream journeys comparable between treatment and control so they do not confound the policy comparison.

# 14. Reward / Cost Function Contract

The current reward is funnel-stage based. It is not presently a direct optimization of channel cost or remaining budget. A data-side query appends the business cost/reward to the feedback table according to achieved funnel stage, with the strongest outcome at successful disbursement and progressively lower values for earlier stages according to the business drop ratios.

| **Pending input:** The exact numeric funnel reward/cost ladder has not yet been supplied in this discussion and should be attached as a separate versioned reward-policy source when available. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

The RL platform contract treats the business tuple as external and enforces the relationship reward + vw_cost = 1. The model minimizes VW cost; the data/business layer owns the meaning and versioning of the reward.

| **Exactly-once learning:** The current design should be interpreted as one mature, attributed outcome causing one final model update against the frozen decision artifact. If the project later wants incremental click -\> lead -\> AIP -\> disbursement updates for the same decision, that is a different learning contract and must be designed explicitly. |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 15. Pilot Experiment and Evaluation

The client can provide a small cohort from its most active/representative customer segment so the project has a credible ground-truth comparison. The correct experimental design is to select that eligible cohort first, then randomly assign customers within it to RL treatment versus the traditional decisioning system. The user explicitly confirmed that a proper selected cohort can be created for this purpose.

```text
eligible active pilot segment
          |
      freeze cohort
          |
    random assignment
       /       \
      /         \
 RL treatment   traditional control
      |               |
      +------ compare AIP / CPAIP / COA ------+
```

## 15.1 Recommended primary metric denominator

For the pilot, the recommended primary AIP rate is attributed AIPs divided by customers assigned to the experimental arm. This intention-to-treat-style denominator avoids making the policy look better simply because it contacted fewer or more customers. Secondary metrics should still include contacted, delivered, opened, clicked and lead-stage conversion diagnostics.

## 15.2 Example business target

| **Input**                                                  | **Example**                               |
|------------------------------------------------------------|-------------------------------------------|
| Audience                                                   | 100,000 customers                         |
| Use-case period                                            | 30 days                                   |
| Use-case budget                                            | Rs 25,000                                 |
| AIP target                                                 | 3% of audience = 3,000 AIPs               |
| CPAIP if full budget spent and exactly 3,000 AIPs achieved | Rs 25,000 / 3,000 = about Rs 8.33 per AIP |

The example illustrates why AIP target and CPAIP threshold must be represented separately. AIP rate can be a percentage; CPAIP, under the confirmed formula, is a currency amount per AIP.

# 16. Budget Constraints, Allocation, and Pacing

Budget is a hard use-case constraint external to the funnel reward. The initial use case runs for 30 days and carries a fixed total budget. The marketer can additionally provide CPAIP target, AIP target, minimum/maximum daily spend, channel budget allowance, and exploration allowance.

| **Budget concept** | **Confirmed contract**                                                              |
|--------------------|-------------------------------------------------------------------------------------|
| Spend recognition  | Budget is consumed when campaign_sent occurs, using the channel used for that send. |
| Unused budget      | Rolls forward.                                                                      |
| Total budget       | Hard 30-day cap.                                                                    |
| Daily bounds       | Minimum and maximum daily spend may constrain pacing.                               |
| Channel allowance  | May cap or allocate spend by channel.                                               |
| Pacing curve       | Not yet decided; does not need to be flat.                                          |

The existing traditional process can spend roughly 50% of the monthly budget in the first 10 days and still work well. That observation means a naive budget/30 daily cap should not be assumed optimal. The project is free to derive a different front-loaded, adaptive or performance-aware pacing curve as long as the hard constraints are respected.

| **Recommendation - reservation ledger:** Because the policy may choose a future time bucket, selected actions can commit future spend before campaign_sent is recorded. A robust hard-budget implementation should distinguish reserved spend from realized spend and release reservations when a planned send fails/cancels. This is an engineering recommendation, not yet a confirmed implemented contract. |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

# 17. Current Scope, Implemented Infrastructure, and Future Scope

| **Capability**                                          | **Status / interpretation**                                   |
|---------------------------------------------------------|---------------------------------------------------------------|
| Silver/Gold ETL and event Parquet                       | Implemented repository path.                                  |
| sent_count                                              | Confirmed final-parquet feature; counts prior campaign sends. |
| Trainer PIT feature reconstruction                      | Required/current design boundary.                             |
| User-disjoint split + train-only NVTabular fit          | Implemented trainer contract.                                 |
| XLNet 192-d state                                       | Current core representation contract.                         |
| Primary is_aip binary head                              | Confirmed base-model direction.                               |
| Auxiliary is_aip_top5 / is_bfl_aip / next-feature heads | Confirmed base-model direction.                               |
| Event-driven vector refresh after app/web/open/click    | Confirmed intended runtime behavior.                          |
| Historical MTR warm start                               | Implemented/confirmed conceptual path.                        |
| Live DR with logged propensity                          | Implemented RL learning contract.                             |
| Channel + theme selection                               | Current RL scope.                                             |
| Time-bucket selection                                   | Current intended RL scope; runtime alignment required.        |
| day_of_week as action                                   | Not intended; prediction head only.                           |
| Offer/lender selection                                  | Out of RL scope; predetermined upstream.                      |
| NO_SEND                                                 | Future scope.                                                 |
| Learned communication frequency                         | Future scope.                                                 |
| Budget pacing algorithm                                 | Open design.                                                  |
| Dynamic marketer SQL audience                           | Future runs; first pilot is fixed audience.                   |

# 18. Critical Invariants

| **Invariant**             | **Required interpretation**                                                                                                                                            |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Point-in-time correctness | Every feature in a historical example must be knowable at or before the represented cutoff. Current-state Gold enrichment must not leak through the trainer allowlist. |
| Target isolation          | Push to Partner and any post-target/post-cutoff evidence must not enter the AIP prediction input.                                                                      |
| Censoring correctness     | Do not label incomplete 30-day observation windows as negative.                                                                                                        |
| Train/inference parity    | Production inference must use the saved workflow and exactly reconstruct the promoted transformer graph and feature contract.                                          |
| Identity                  | context_id is the customer identity key; application_id defines the loan application context where relevant.                                                           |
| Propensity integrity      | Never fabricate historical propensities. Live DR uses the actual probability produced by the logging policy.                                                           |
| Frozen decision artifact  | Delayed reward must be applied to exactly the state/slate that generated the action probability.                                                                       |
| Pre-model governance      | Consent, frequency, suppression and other hard eligibility rules constrain the slate before VW selects.                                                                |
| Offer authority           | RL must not select an ineligible lender/offer; it communicates an offer already determined upstream.                                                                   |
| Attribution discipline    | Only intervention-linked outcomes should generate RL reward. Organic outcomes without intervention are not policy evidence.                                            |
| Exactly-once learning     | A matured decision/reward version should update the model once, not multiple times through retries.                                                                    |
| Budget safety             | Hard budget must be enforced independently from the funnel reward.                                                                                                     |

# 19. Remaining Open Design Decisions and Risks

| **Open item**                                   | **Why it matters / status**                                                                                                      |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Exact numeric reward ladder                     | Pending. Must be supplied/versioned before reward-policy evaluation.                                                             |
| Exact time-bucket scheduling mechanics          | Semantic choice is confirmed; operational timing/re-decision scheduler needs finalization.                                       |
| Decision cadence versus daily engine scheduling | Latest intent says decision loop advances after campaign_sent; repository also documents daily scheduling. Reconcile explicitly. |
| Budget pacing curve                             | Open. Flat pacing is not assumed; front-loaded/adaptive strategy requires design and evaluation.                                 |
| Budget reservation                              | Recommended for hard future-send commitments; not yet confirmed as implemented.                                                  |
| cibil_band source mapping                       | Desired RL/PIT feature, but missing from the latest pasted Parquet schema list; source contract needs documentation.             |
| CPAIP target type                               | Must be currency/AIP under current formula; any percentage target should be named separately.                                    |
| campaign_sent sequence retention                | Configurable/experimental. sent_count is the stable compacted exposure signal.                                                   |
| Per-prefix AIP label materialization            | Application-level business label is clear; exact rolling-window supervision must preserve cutoff semantics.                      |

# 20. Critical Risk Register

| **Severity** | **Risk**                                       | **Failure mode**                                               | **Control**                                                                                           |
|--------------|------------------------------------------------|----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| High         | Leakage through current-state customer fields  | Model appears accurate offline but learns future outcomes.     | Strict trainer allowlist, PIT derivation, future-column exclusion, leakage tests.                     |
| High         | Mislabeling censored applications as negatives | Suppresses predicted AIP and biases conversion state.          | is_aip_observed / mature-horizon filtering.                                                           |
| High         | Fabricated propensity in legacy logs           | Invalid off-policy estimates and biased DR/IPS behavior.       | MTR observed-action warm start only; DR only on genuine live probabilities.                           |
| High         | Post-selection action substitution             | Logged propensity no longer corresponds to executed treatment. | Filter slate before model; record unexecuted decisions separately; never relabel substituted actions. |
| High         | Non-random pilot comparison                    | Audience composition masquerades as RL lift.                   | Random split within selected eligible cohort.                                                         |
| Medium       | Reward dominated by intermediate funnel events | Policy optimizes opens/clicks instead of AIP.                  | Version and validate reward ladder against business objective.                                        |
| Medium       | Budget overcommit before scheduled sends       | Future sends collectively exceed cap.                          | Reservation plus realization ledger; daily/channel guards.                                            |
| Medium       | Time action not truly selectable               | System claims when-to-send but scheduler preselects time.      | Keep all future eligible buckets in slate and schedule selected bucket.                               |
| Medium       | Transformer/RL feature drift                   | State semantics change without policy retraining.              | Versioned feature/model contracts and promotion checks.                                               |

# 21. Worked End-to-End Example

**1.** A customer is included in the fixed pilot audience for the unsecured-loan AIP use case. An eligible loan offer/lender has already been determined upstream.

**2.** The customer creates a loan application at day 0. The application is considered active for up to 30 days.

**3.** The ETL event stream records app/web behavior, journey events, campaign responses and point-in-time counters such as sent_count. The trainer does not trust unsafe current-state fields from historical Gold rows.

**4.** NVTabular orders the customer history by event_datetime, performs the configured categorification/normalization and builds the sequence. The model input contains no Push to Partner target event and no other future leakage.

**5.** XLNet produces the latest-valid 192-dimensional state. The primary is_aip head estimates whether the active application will reach AIP within the 30-day horizon; auxiliary heads regularize/shape the representation.

**6.** At decision time, the RL state combines that vector with a small set of accurate point-in-time user/operational features such as age_band/cibil_band and recent communication pressure.

**7.** Consent, frequency and suppression rules remove invalid channels/actions. The offer/lender remains fixed.

**8.** The contextual bandit sees the surviving channel x creative-theme x future-time-bucket actions. Suppose it selects WhatsApp x Urgency x Evening and logs the complete PMF and the chosen action propensity.

**9.** The campaign bundler maps the selected creative theme to an approved template. The campaign is sent in the chosen time bucket. Budget spend is recognized at campaign_sent using the channel cost.

**10.** The customer opens/clicks the campaign. Those events refresh the latest transformer state for future decisions, but they do not retroactively cancel the already-frozen decision.

**11.** The customer progresses into lead. Existing predefined journeys take over further communications.

**12.** Within the 30-day application window, the application reaches journey_substage = Push to Partner. UTM/application attribution links the AIP to the relevant campaign interaction.

**13.** The external cost-function query maps the deepest mature funnel outcome to reward/vw_cost. The learner verifies the frozen decision artifact and applies exactly one update.

**14.** The new checkpoint becomes eligible for subsequent live decisions. Treatment-arm performance is compared against the randomly assigned traditional-system control on AIP rate, CPAIP, COA and diagnostic funnel metrics.

# 22. Implemented Repository/Runtime Context

The uploaded RL guide describes three repositories: a React/TypeScript frontend, a FastAPI backend/campaign bundler, and a Python/Vowpal Wabbit decisioning engine. The backend and engine share Redshift lifecycle/configuration tables. The training/context projects are separate repositories with immutable model bundles and standalone inference reconstruction.

| **Repository/domain**                | **Role**                                                                                           |
|--------------------------------------|----------------------------------------------------------------------------------------------------|
| AI Campaign ETL                      | Silver/Gold data transformations and event Parquet export.                                         |
| ai_decisioning_trainer               | Training authority for preprocessing, XLNet architecture, tasks, evaluation and bundle generation. |
| ai-campaign-ctx production inference | Standalone metadata-driven reconstruction and publication of latest user context vectors.          |
| rl-decisioning-engine                | Audience, governance, action slate, VW inference, training/learning lifecycle.                     |
| rl-decisioning-backend               | Use cases, campaigns, templates, execution integration, governance/control-plane API.              |
| rl-decisioning-frontend              | Use-case setup, governance screens, decision/campaign review and campaign bundling UI.             |

## 22.1 Important RL tables from the current implementation guide

| **Table / object**                    | **Role**                                                             |
|---------------------------------------|----------------------------------------------------------------------|
| rl_use_case_registry / config history | Versioned use-case definition.                                       |
| rl_use_case_audience                  | Persisted/fixed cohort membership for current pilot-style use cases. |
| user_context_state_history            | Point-in-time transformer vector history consumed by RL.             |
| rl_action_catalog / action mapping    | Available action definitions and use-case mappings.                  |
| rl_inference_stage                    | Pre-model assembled inputs/audit.                                    |
| rl_decision_artifact                  | Frozen VW example, checksum, PMF, chosen action/propensity.          |
| rl_decision_log                       | Operational decision lifecycle state.                                |
| campaign_planner / users              | Bundles per-customer decisions into executable campaigns.            |
| campaign_execution_log                | Execution state/provider identity.                                   |
| rl_learning_ledger                    | Exactly-once learning claim/audit.                                   |
| rl_model_registry                     | Model/checkpoint lineage.                                            |

Source basis: \[S3\]. Row counts and transient operational blockers from the 1 September runtime guide are intentionally not repeated as canonical business semantics because they can change quickly.

# 23. Instructions for Future Agents Using This Document

- Treat the latest confirmed project contract in this document as the semantic source of truth unless a newer dated source explicitly supersedes it.

- Do not assume the RL currently chooses NO_SEND, contact frequency, lender, partner, or offer. Those are outside the current learnable action scope.

- Do not call historical MTR training unbiased contextual-bandit learning. It is an observational warm start.

- Do not use DR/IPS on legacy records unless a genuine logging propensity exists.

- Do not assume all Gold Parquet user features are point-in-time safe. The trainer allowlist/PIT reconstruction is the leakage boundary.

- Do not label applications as negative before their 30-day observation horizon is mature.

- Do not interpret VW action probability as conversion probability. It is policy selection propensity.

- Do not let a later execution layer silently replace a policy-selected action and then learn the replacement under the original propensity.

- Do not interpret UTM attribution alone as causal lift; use the randomized treatment/control pilot for lift claims.

- Do not treat CPAIP as a percentage under the current formula. Store/compare it as currency per AIP.

- When discussing budget optimization, distinguish the funnel reward from external hard budget/pacing constraints.

- When discussing time-of-send, preserve the requirement that the policy actually chooses among future valid time buckets.

# 24. Glossary

| **Term**       | **Meaning in this project**                                                                                  |
|----------------|--------------------------------------------------------------------------------------------------------------|
| AIP            | Approved in Principle; operational target event is journey_substage = Push to Partner.                       |
| BFDL / BFSD    | Bajaj Finserv Direct Limited; operates Bajaj Markets.                                                        |
| BFL            | Bajaj Finance Limited.                                                                                       |
| CPAIP          | Campaign/use-case marketing spend divided by attributed AIPs.                                                |
| COA            | Marketing spend divided by total disbursal volume, per the project/client definition.                        |
| Context vector | Latest-valid 192-dimensional hidden state produced by the XLNet customer-state model.                        |
| PIT            | Point in time; available no later than the represented decision/event cutoff.                                |
| MTR            | Multi Task Regression / observed-action warm-start path used when historical propensities are unavailable.   |
| DR             | Doubly Robust contextual-bandit estimator used for live propensity-aware learning.                           |
| ADF            | Action-dependent features; VW contextual-bandit format where each candidate action has its own feature line. |
| Propensity     | Probability with which the logging policy selected the action; not a conversion probability.                 |
| Theme          | Creative treatment category selected by RL; actual template remains a downstream human/content mapping.      |
| Use case       | Business objective + cohort + time period + KPI targets + allowed actions + hard constraints.                |

# 25. Source Basis and References

The document deliberately uses short source codes so a future reader can distinguish repository-grounded facts, confirmed project semantics, and external library/company context.

| **Code** | **Source**                                                                                                                                                                                |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| \[C\]    | Project-owner clarifications provided in the 1 September 2026 conversation, including the final answers on labels, action scope, attribution, pilot design, budget, and model parameters. |
| \[S1\]   | PROJECT_ARCHITECTURE_AND_TRAINING_DATA_ASSESSMENT.md - AI Campaign ETL architecture and training-data assessment.                                                                         |
| \[S2\]   | nv_xlnet.md - AI Decisioning Trainer and User Context Inference implementation guide.                                                                                                     |
| \[S3\]   | rl_contextual_bandit_and_campaign_bundler.md - RL Decisioning complete system guide, current implementation status and contracts.                                                         |
| \[W1\]   | Bajaj Markets official About Us / public marketplace pages: https://www.bajajfinservmarkets.in/aboutus                                                                                    |
| \[W2\]   | NVIDIA Merlin NVTabular documentation: https://nvidia-merlin.github.io/NVTabular/stable/Introduction.html                                                                                 |
| \[W3\]   | NVIDIA Merlin Transformers4Rec documentation: https://nvidia-merlin.github.io/Transformers4Rec/stable/README.html                                                                         |
| \[W4\]   | Vowpal Wabbit contextual-bandit documentation: https://vowpalwabbit.org/tutorials/contextual_bandits.html                                                                                 |

# 26. Canonical One-Paragraph Project Definition

**Bajaj Markets is building a one-to-one communication decisioning system for unsecured-loan customers.** The ETL creates a canonical Gold event Parquet; the trainer treats that as an event source rather than blindly trusting all attached customer-state fields, reconstructs point-in-time features, and creates a 30-day application-horizon AIP label where journey_substage = Push to Partner is the positive event and incomplete horizons are censored. NVTabular builds user-disjoint, train-only-fitted sequences, and a multi-task XLNet with d_model=192, n_layer=4 and n_head=6 learns a latest-valid customer-state vector whose primary head predicts is_aip and whose auxiliary heads include is_aip_top5, is_bfl_aip, journey_substage, channel, time_bucket and day_of_week. Production state is refreshed after meaningful app/web or campaign open/click activity. The RL layer combines that 192-dimensional state with a smaller set of accurate point-in-time properties and, after consent/frequency/suppression and other hard constraints, chooses channel, creative theme and a future send-time bucket for an already-determined loan offer/lender. Historical data has no genuine propensities, so it is used only as an observational MTR warm start; live policy decisions log the true action propensity and are learned with DR after UTM-linked funnel feedback matures. AIP attribution favors the relevant campaign click, can fall back to the last relevant campaign open when there was an intervention, and gives no reward to a fully organic AIP with no system intervention. The pilot uses a fixed selected cohort and should randomize that cohort between RL and the traditional system so AIP rate, CPAIP and spend-to-disbursal-volume COA can be compared causally. Budget is a separate hard 30-day constraint with min/max daily spend, channel allowance and exploration allowance; spend is recognized at campaign_sent, unused budget rolls forward, and the pacing curve remains an open design problem. NO_SEND, learned contact frequency and lender/offer choice are not current RL capabilities and must not be assumed.

| **End-state interpretation:** The system is best understood as a representation-learning layer plus a constrained contextual-bandit intervention layer, surrounded by governance, experimentation, attribution and budget control. The biggest correctness risks are temporal leakage, immature negative labels, fabricated propensities, invalid action substitution, non-random evaluation, and unclear reward/budget contracts. |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
