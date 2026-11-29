# Comment Compass

**An LLM framework for structured, geographically grounded analysis of transportation feedback.**

Transit agencies collect thousands of free-text comments when they redesign a bus network. Planners need to know *what* riders are asking for, *where*, *why*, and whether they support the plan. Comment Compass reads each comment and returns structured, evidence-backed requests that a planner can filter by route, place and need, and it checks its own output against human coding.

It was developed on the 7,202 public comments collected during Pittsburgh Regional Transit's Bus Line Redesign (7,203 spreadsheet rows, one of them blank).

**[Project page](https://syeda-tamzida.github.io/comment-compass/)** · **[Live dashboard](https://syeda-tamzida.github.io/comment-compass/dashboard/)** (replays stored results, with 25 sample comments) · **[All result figures](https://syeda-tamzida.github.io/comment-compass/results.html)**

![Planner Summary](images/planner_summary.png)

### Video: Comment Compass in 90 seconds

[![One comment split into separate requests, from the explainer video](video/explainer_preview.gif)](video/comment_compass_explainer.mp4)

**[Watch the narrated explainer (MP4, 1 min 30 s)](video/comment_compass_explainer.mp4)**: one comment split into requests, the four pipeline stages, the full-scale results, a tour of the planner dashboard and the agreement with hand coding. It uses an invented example comment and sample-data screens only; the narration is AI-generated (Kokoro text-to-speech).

---

## What it extracts

For every comment, the pipeline returns:

- **Service requests**: one or more per comment, each classified into a two-level taxonomy of **10 request types and 60 subtypes** (for example *Service availability → preserve existing service*, *Service level → increase frequency*, *Stop change → add stop*).
- **Where each request applies**: target route, stop, street, neighbourhood or landmark, plus trip origins and destinations.
- **Proposal stance**: support, oppose, mixed, neutral or not applicable, kept **separate** from the request.
- **Access needs**: employment, healthcare, education, senior, disability, car-free household and others, recorded **beside** the request instead of replacing it.
- **Evidence and confidence**: the text span that supports each request and the model's confidence.

![Comment Review page](images/comment_review.png)

*One comment in the Comment Review page: the rider opposes the change, asks for better reliability on one route and to keep another, and states a food-access need. Each is stored as a separate field.*

## Technical framework

```mermaid
flowchart LR
    A[Comment + route + survey source] --> B[1. Preprocess<br/>strip contact block, recover route,<br/>date to pre-proposal or Draft 1.0]
    B --> C[2. Retrieve context, Geo-RAG<br/>aliases + keywords, TF-IDF fallback,<br/>route neighbourhoods, ~11,800 street names]
    C --> D[3. LLM extraction<br/>one call per comment, temperature 0,<br/>JSON output, 10 decision rules]
    D --> E[4. Validate output<br/>schema check, stance rule,<br/>crosswalk to previous labels]
    E --> F[5. Resolve places<br/>route-served, known place, road,<br/>needs review, not recognised]
    F --> G[6. Human review<br/>uncertain places and requests]
    G --> H[7. Planning analysis<br/>dashboard, service-loss screen]
```

Key design decisions:

- **Comment-specific context.** Each prompt carries a short context block retrieved for that comment (place aliases, the neighbourhoods its route serves, matching road names and the plan version), instead of a whole region's place list.
- **Schema-constrained output.** The model returns a fixed JSON structure. Types and subtypes are validated against the taxonomy, and invalid values are mapped or flagged, not silently dropped.
- **Stage-aware stance.** Comments collected before any proposal existed get stance *not applicable* by rule. Without it, the model labelled 44% of pre-proposal comments (473) as opposing a plan that did not exist yet.
- **Entity linking, not just name finding.** Places are linked through ordered tiers; fuzzy or ambiguous matches go to human review instead of onto the map.
- **Backward compatibility.** Every request maps back to the earlier 14 flat labels, so the two versions can be compared on the same comments.

## Results on the full dataset

**7,196** of 7,202 comments processed · **10,228** requests · all **60** subtypes used

![Taxonomy distribution](images/taxonomy_distribution.png)

- **46%** of comments (3,300) ask to keep a service that runs today, the single most common request.
- **51%** of Draft 1.0 comments oppose the plan, yet **97%** of opposing comments still contain a concrete request, and 80% of those ask to keep an existing service.
- The old label `add_service` grouped two opposite requests: *keep my existing bus* (59%) and *add a connection that does not exist* (27%).
- Requests to keep existing service rose from **40% to 47%** after the draft was published (χ² = 15.2, p < 0.001); requests for more frequent service rose from 7% to 17%.

![Before vs after the draft](images/before_after.png)

![Stance by route](images/stance_by_route.png)

### Every route gets its own explanation

![Route planner summary](images/route_planner_summary.jpg)

### Service loss vs what riders ask

Current and proposed routes are compared within a 400 m (about five-minute) walk. Areas covered today but not after the redesign are *loss pockets*; comments asking to keep service are placed on the same map.

![Service-loss maps for six routes](images/service_loss_maps.png)

Across the 49 routes with a verified Draft 1.0 line, coverage loss relates only weakly to requests to keep service: Spearman ρ = 0.29 (p = 0.04) for the *share* of a route's comments, and ρ = 0.16 (p = 0.27, not significant) for the raw *number*. A coverage map alone would miss where riders push back.

## Validation against hand coding

Model output was compared with **98 hand-coded comments**, field by field.

![Validation scorecard](images/validation_scorecard.png)

| Check | Agreement with hand coding |
|---|---|
| Request types (exact match per comment) | 63% · F1 0.71 |
| Request subtypes (exact match per comment) | 48% · F1 0.58 |
| Proposal stance (81 Draft 1.0 comments) | 78% · Cohen's κ 0.65 |
| Access needs | 74% |
| Number of requests | 76% |
| Destination | 88% |
| Any place named | 85% |
| Route names | 78% |
| Origin | 76% |

Matching a place name to a known neighbourhood or road (88% of mentions in the full run) shows the name exists; whether it is the place the rider meant is what the "any place named" check (85%) measures.

On the 49 comments with output from both versions, the two-level taxonomy improved on the earlier 14-label pipeline: exact match 53% → 59%, F1 0.67 → 0.77, recall 0.71 → 0.85. The gain is not yet statistically significant (McNemar p = 0.63).

![Old vs new pipeline](images/old_vs_new.png)

### What the errors show

- **Inventing a request.** In 17 of 23 comments the coder marked as having no clear request, the model assigned one, most often "keep existing service".
- **Mixed stance read as neutral.** Five of nine comments that both support and oppose the plan were labelled neutral.
- **Rare subtypes.** ADA access and transfer timing are often missed, while common subtypes reach F1 0.77–0.91.
- **Implied origins.** Riders often leave the start of a trip unstated, so origins agree less often than destinations.

One human coder was used, so these figures measure agreement with that coder; a second coder is the next validation step.

## Ongoing research

1. **Reliable structured extraction.** Separating explicit requests from reported problems, and checking that every request's evidence states an intervention.
2. **Open-world concern discovery.** Flagging concerns outside the taxonomy without calling familiar ones new (companion study: [reddit-transit-feedback-nlp](https://github.com/syeda-tamzida/reddit-transit-feedback-nlp)).
3. **Cross-city generalisation.** Testing how well the method works on transit discussions from other cities; fine-tuning a small open model for comparison is planned.

## Tech stack

- **Language:** Python
- **LLM and NLP:** OpenAI API, prompt and JSON-schema design, taxonomy-constrained output, comment-specific context retrieval (keyword/alias matching with TF-IDF fallback)
- **Evaluation:** pandas, NumPy; precision, recall, F1, Cohen's κ, McNemar test, Wilson intervals
- **Geospatial:** Shapely, pyproj, GeoJSON, GTFS and route shapefiles, 400 m service-area buffers, gazetteer-based place resolution
- **Application:** Flask API; HTML/JavaScript dashboard with Leaflet maps
- **Visualisation:** matplotlib

## Author

**Syeda Tamzida Akter**, PhD student, Department of Civil, Environmental and Architectural Engineering, Worcester Polytechnic Institute.
Research advisor: Dr. Lindsay Graff.

This work builds on the LLM-based comment parser by Dorick and Graff.

---

*Source code and data are not public. The project is ongoing research that uses Pittsburgh Regional Transit public-comment data. Code is available to reviewers on request. Independent research, not affiliated with Pittsburgh Regional Transit.*
