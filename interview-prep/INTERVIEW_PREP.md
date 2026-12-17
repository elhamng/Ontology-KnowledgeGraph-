# Interview Preparation: Linked Data and Semantic Modelling

This guide prepares you for a linked data / semantic modelling interview. It uses one worked example throughout: a **fictional regional public-transport open-data platform**. The organisation, systems, tables, indicators and numbers are invented; only the standards (RDF, OWL, SHACL, SPARQL, GTFS, schema.org, GeoSPARQL, OWL-Time) are real.

Use the example to practise the *pattern* of the work: indicators → ontology concepts → constraints → relational model → validation → RDF. In the interview, describe your own experience in the same structure, at the level of detail you are allowed to share.

---

## The example in one page

**Riverlands Mobility Data Platform** (fictional) collects operational data from several transport operators and publishes quarterly performance indicators to a regional transport authority.

| Element | In the example |
|---|---|
| Sources | Ticketing system (tap-in/tap-out events, REST API), timetable feed (GTFS), vehicle maintenance system, disruption log (spreadsheets) |
| Indicators | 42 published indicators in 3 domains: punctuality, ridership, accessibility. Each indicator has a written specification and a SPARQL query. |
| Ontology | `mob:` (custom, `http://example.org/mobility#`), aligned with public vocabularies: `gtfs:`, `schema:`, `geo:` (GeoSPARQL), `time:` (OWL-Time), `dcat:`, `prov:` |
| Indicator profile versions | v2.1, v2.2 and v3.0 of the indicator set, run in parallel during transitions |
| Relational model (CDM) | 13 tables (below) in a data warehouse |
| Validation | 50 automatic checks over the CDM exports; ~210 OWL-derived rules |
| Output | RDF (Turtle) per quarter, loaded into a triple store; the authority runs the indicator queries |

**The 13 CDM tables**

| Domain | Tables |
|---|---|
| Network | Stop, Route, Zone, Operator |
| Schedule | Trip, StopTime, ServiceCalendar |
| Fleet | Vehicle, VehicleType, MaintenanceEvent |
| Travel and fares | TapEvent, FareProduct |
| Service quality | Disruption |

---

## Part 1: Three project stories

### Project 1: Indicator-to-ontology pipeline

**Problem.** Each indicator specification names the concepts it needs ("trips", "scheduled stop times", "wheelchair-accessible vehicles") and contains a SPARQL query. When the indicator set changes version, nobody knows which ontology classes, properties and constraints the data must now satisfy.

**What was built.**
- A three-step Python pipeline, run once per indicator-set version:
  1. **Extract concepts** from each indicator specification (Markdown) and its SPARQL query → `indicator_concepts.txt`, `used_classes.txt`.
  2. **Extract OWL constraints** for exactly those classes from the ontology files (rdflib): `owl:someValuesFrom`, `owl:allValuesFrom`, cardinalities, datatypes, `rdfs:subClassOf`, inherited restrictions → `constraints.csv`.
  3. **Build an export workbook**: indicator → classes → constraints, with a business explanation per rule → `indicator_concepts_full.xlsx`.
- One folder per run (`runs/2026-03-01_v2_1/`, `runs/2026-09-15_v3_0/`) with a `pipeline.config.toml`, so every run is reproducible.
- A version comparison script: which classes and rules were added, removed or changed between v2.2 and v3.0.

**Result.** Moving to a new indicator version went from weeks of manual reading to a one-command run plus a short review of the diff.

**Example constraint extracted**
```turtle
@prefix mob:  <http://example.org/mobility#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

mob:Trip rdfs:subClassOf [
    a owl:Restriction ;
    owl:onProperty mob:operatedBy ;
    owl:someValuesFrom mob:Operator
] .
```
Becomes the rule: *every Trip must have at least one `operatedBy` link to an Operator*.

### Project 2: CDM → ontology mapping and schema generation

**Problem.** The warehouse tables and the ontology were designed separately. Business users could not see which column feeds which concept, and mandatory concepts were nullable in the database.

**What was built.**
- `cdm-owl-mapping.csv`: one row per column → class / property / datatype / cardinality (13 tables → 31 classes, 88 column mappings).
- A **class × version matrix**: which classes each indicator version needs.
- Generated **SQL DDL** from the ontology: cardinality 1..1 becomes `NOT NULL`, `xsd:dateTime` becomes `DATETIME2`, `xsd:decimal` becomes `DECIMAL(18,4)`.

**Mapping excerpt**
```
Table     | Column         | Class           | Property             | Datatype     | Card.
Stop      | stop_id        | gtfs:Stop       | dct:identifier       | xsd:string   | 1..1
Stop      | wheelchair_ok  | gtfs:Stop       | gtfs:wheelchairAccessible | xsd:boolean | 0..1
Trip      | trip_id        | gtfs:Trip       | dct:identifier       | xsd:string   | 1..1
Trip      | operator_id    | gtfs:Trip       | mob:operatedBy       | IRI          | 1..1
TapEvent  | tapped_at      | mob:TapEvent    | time:inXSDDateTime   | xsd:dateTime | 1..1
```

### Project 3: Validation dashboard and CSV → RDF conversion

**Problem.** Data arrived from four operators in different formats. Errors were found only after the authority ran its queries, weeks later.

**What was built.**
- `validate_csv.py`: 50 automatic checks generated from the mapping (mandatory, datatype, foreign key exists, date order such as `start_date <= end_date`), with a rule number per check.
- `cross_file_checks.py`: checks across tables (every `StopTime.trip_id` exists in `Trip`).
- A Streamlit dashboard: concepts per indicator, OWL rules, field mapping, validation results, and an RDF graph tab.
- CSV → Turtle with rdflib: stable URIs, typed literals, bound namespaces.
- One setting selects which indicator version the rules come from, so validation follows the current version.

**Result.** About 1.6 million records checked per quarter; most errors are found and fixed before delivery.

---

## Part 2: XBRL and RDF/OWL

If you have a reporting-standards background, this comparison shows you understand both worlds.

### XBRL (eXtensible Business Reporting Language)
- Built for **financial and regulatory reporting**: facts reported against a **taxonomy** (concepts, labels, references).
- **Dimensions** (hypercubes, explicit and typed members) give context to each fact.
- **Formulas and assertions** validate reports (value, existence, consistency assertions).
- Strengths: precise, mature tooling, legally binding filing formats.

### RDF/OWL
- Built for **linking data across systems**: everything is a resource with a URI; statements are triples.
- **OWL** adds classes, properties, restrictions and reasoning; **SHACL** adds validation.
- Strengths: open-world integration, reuse of public vocabularies, flexible graph queries.

### Key differences

| Aspect | XBRL | RDF/OWL |
|---|---|---|
| Unit of data | Fact in a context (entity, period, dimensions) | Triple (subject, predicate, object) |
| Schema | Taxonomy (XML Schema + linkbases) | Ontology (RDFS/OWL) |
| Validation | Formula assertions | SHACL shapes (closed-world checks) |
| Assumption | Closed world: the report is complete | Open world: missing ≠ false |
| Typical use | Filing a report | Integrating and querying many sources |

### How to position it
> "In XBRL, a taxonomy tells you what a valid report looks like, and formulas check it. In linked data, the ontology describes the domain and SHACL does the checking. I've used both: the same discipline of explicit definitions, versioned models and automated validation applies, but RDF lets you link data across systems instead of packaging it into one report."

---

## Part 3: Linked data refresher

### RDF
```turtle
@prefix mob:  <http://example.org/mobility#> .
@prefix gtfs: <http://vocab.gtfs.org/terms#> .
@prefix schema: <https://schema.org/> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

mob:stop_RV1024  a gtfs:Stop ;
    schema:name "Central Station, platform B" ;
    gtfs:wheelchairAccessible true ;
    mob:inZone mob:zone_A .
```
- **URIs** identify things; **literals** carry typed values (`"true"^^xsd:boolean`).
- Every statement is a triple; a dataset is a graph.

### RDFS and OWL
- `rdfs:subClassOf`, `rdfs:domain`, `rdfs:range`: basic structure.
- `owl:Restriction` with `owl:someValuesFrom` (at least one), `owl:allValuesFrom` (only), `owl:cardinality` / `owl:minCardinality` / `owl:maxCardinality`.
- `owl:inverseOf`: `mob:operates` is the inverse of `mob:operatedBy`.
- **Open world**: if a Trip has no `operatedBy` triple, OWL does not conclude the data is wrong; it concludes the operator is unknown. That is why validation uses SHACL.

### SPARQL
Punctuality indicator: share of stop arrivals within three minutes of schedule, per route, for one quarter.
```sparql
PREFIX mob:  <http://example.org/mobility#>
PREFIX gtfs: <http://vocab.gtfs.org/terms#>
PREFIX xsd:  <http://www.w3.org/2001/XMLSchema#>

SELECT ?route
       (COUNT(?arrival) AS ?arrivals)
       (SUM(IF(?delay <= 180, 1, 0)) AS ?on_time)
       ((SUM(IF(?delay <= 180, 1, 0)) / COUNT(?arrival)) AS ?share_on_time)
WHERE {
  ?arrival a mob:ObservedArrival ;
           mob:forTrip ?trip ;
           mob:delaySeconds ?delay ;
           mob:observedAt ?t .
  ?trip gtfs:route ?route .
  FILTER (?t >= "2026-07-01T00:00:00"^^xsd:dateTime && ?t < "2026-10-01T00:00:00"^^xsd:dateTime)
}
GROUP BY ?route
```
Know the four query forms: **SELECT**, **CONSTRUCT**, **ASK**, **DESCRIBE**; and `OPTIONAL`, `FILTER NOT EXISTS`, property paths (`mob:partOf+`).

### Ontologies and knowledge graphs
- **Reuse before you invent**: GTFS for transit, schema.org for names and places, GeoSPARQL for geometry, OWL-Time for instants and intervals, DCAT for dataset metadata, PROV for lineage.
- **Ontology** = the model (classes, properties, rules). **Knowledge graph** = the model plus the instance data.

### Mapping relational data to RDF (R2RML / RML)
```turtle
@prefix rr:  <http://www.w3.org/ns/r2rml#> .
@prefix rml: <http://semweb.mmlab.be/ns/rml#> .
@prefix ql:  <http://semweb.mmlab.be/ns/ql#> .
@prefix gtfs: <http://vocab.gtfs.org/terms#> .
@prefix schema: <https://schema.org/> .

<#StopMap>
    rml:logicalSource [ rml:source "Stop.csv" ; rml:referenceFormulation ql:CSV ] ;
    rr:subjectMap [ rr:template "http://example.org/mobility#stop_{stop_id}" ; rr:class gtfs:Stop ] ;
    rr:predicateObjectMap [
        rr:predicate schema:name ;
        rr:objectMap [ rml:reference "stop_name" ]
    ] .
```
**Why a mapping CSV can be enough:** reviewers can read it in a spreadsheet, and simple one-table-to-one-class mappings don't need RML. **When to switch to RML/YARRRML:** joins across tables, nested JSON/XML sources, or when other teams need to reuse the mappings.

---

## Part 4: Data quality and validation

### SHACL
```turtle
@prefix sh:   <http://www.w3.org/ns/shacl#> .
@prefix mob:  <http://example.org/mobility#> .
@prefix gtfs: <http://vocab.gtfs.org/terms#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

mob:TripShape a sh:NodeShape ;
    sh:targetClass gtfs:Trip ;
    sh:property [
        sh:path mob:operatedBy ;
        sh:minCount 1 ;
        sh:class mob:Operator ;
        sh:message "Every trip needs an operator."
    ] ;
    sh:property [
        sh:path gtfs:serviceDate ;
        sh:datatype xsd:date ;
        sh:maxCount 1
    ] .
```
- OWL describes what the domain *means*; SHACL checks what the data *contains* (closed world).
- Validation reports are RDF too: `sh:ValidationReport` with `sh:result`, `sh:focusNode`, `sh:resultMessage`.

### Validation before RDF (CSV level)
- Checks generated from the mapping: mandatory, datatype, foreign key, date order, allowed values.
- Each check carries the **rule number** of the OWL rule it comes from, so a failure traces back to the ontology.
- **Severity levels**: error (blocks delivery), warning (reported), info.

### How to talk about it
> "We validate twice: cheap checks on the CSVs before conversion, then SHACL on the graph. The first layer catches most errors where they are easiest to fix; the second guarantees the graph matches the shapes the authority publishes."

---

## Part 5: Engineering practice

### APIs and integrations
```python
url = f"https://{tenant_id}.ticketing.example.com/api/v1/tap-events"
headers = {"Authorization": f"Bearer {api_token}"}
params = {"from": start, "to": end, "page": page, "page_size": 1000}
response = requests.get(url, headers=headers, params=params, timeout=60)
```
- Pagination, retries with back-off, rate limits, incremental loads by timestamp.
- Secrets from environment variables or a vault, never in code or notebooks.

### Python and rdflib
```python
from rdflib import Graph, Literal, Namespace, RDF, URIRef
from rdflib.namespace import XSD

MOB  = Namespace("http://example.org/mobility#")
GTFS = Namespace("http://vocab.gtfs.org/terms#")

g = Graph()
g.bind("mob", MOB)
g.bind("gtfs", GTFS)

for row in stops.itertuples():
    stop = URIRef(f"{MOB}stop_{safe_local(row.stop_id)}")
    g.add((stop, RDF.type, GTFS.Stop))
    g.add((stop, GTFS.wheelchairAccessible, Literal(bool(row.wheelchair_ok), datatype=XSD.boolean)))

g.serialize("stops.ttl", format="turtle")
```

### Git and versioning
- The ontology, mappings and pipeline code live in git; each indicator version is a tagged release (`v2.2.0`, `v3.0.0`).
- Semantic versioning: a new optional property is a minor change; a new mandatory constraint is a major change.
- Run folders are immutable; a new version gets a new run folder.

### CI/CD
- On every pull request: parse the ontology, run SHACL on a sample graph, run unit tests for the converters, compare constraints with the previous version.
- Tools: GitHub Actions, Azure Pipelines or GitLab CI.

### Documentation
- One runbook per pipeline; a generated data dictionary (table → column → class → rule); change notes per version.

### Working with stakeholders
- Business owners review the mapping CSV and the rule explanations, not the Turtle.
- Operators get a validation report in their own terms: "Trip 4471 has no operator" rather than "minCount violation".

---

## Part 6: Questions to ask the team

**Current state**
- Which vocabularies do you reuse, and where did you have to model your own?
- How is the ontology versioned, and who approves changes?
- Is validation done with SHACL, in SQL, or both?

**The role**
- How much time goes to modelling versus building pipelines?
- Who are the main users of the graph: analysts, applications, external parties?

**Technical challenges**
- What is the hardest part of the data today: quality, volume, or agreement on definitions?
- Which triple store or graph database do you use, and how large is the graph?

**If you don't know something**
> "I haven't used that tool directly. The closest I've worked with is X, which solves the same problem by Y. I'd start by …"

---

## Part 7: How to tell the stories (STAR)

### Story 1: Indicator-to-ontology pipeline (5–7 min)
- **Situation**: 42 indicators, three versions in parallel, constraints hidden in ontology files.
- **Task**: make the required concepts and rules per version explicit and reviewable.
- **Action**: concept extraction, OWL constraint extraction with rdflib, export workbook, run folders, version diff.
- **Result**: a new indicator version is analysed in a day instead of weeks; reviewers see exactly what changed.

### Story 2: Mapping and schema generation (5–7 min)
- **Situation**: warehouse and ontology designed separately; mandatory concepts nullable.
- **Task**: one traceable mapping from column to concept.
- **Action**: mapping CSV, class × version matrix, DDL generated from cardinality.
- **Result**: missing mandatory data is blocked at load time instead of discovered by the authority.

### Story 3: Validation dashboard (5–7 min)
- **Situation**: four operators, inconsistent exports, late error discovery.
- **Task**: catch errors before delivery and explain them.
- **Action**: 50 generated checks with rule numbers, cross-table checks, dashboard, CSV → RDF.
- **Result**: about 1.6 million records checked per quarter; most issues fixed before delivery.

---

## Part 8: Interview questions and answers

### Architecture and design

**Q1: Why a layered pipeline (raw → staging → warehouse → RDF) instead of mapping source CSVs straight to RDF?**
Each layer has one job: raw keeps the original, staging cleans and standardises (dates, codes), the warehouse enforces the relational model, and RDF is generated from clean data. Errors are cheaper to find and fix early, and every layer can be re-run on its own.

**Q2: How do you handle a new ontology version that adds a class?**
Run the pipeline for the new version, read the diff (new class, its constraints, which indicators use it), extend the mapping, regenerate the DDL, and add validation rules. Older runs stay untouched.

**Q3: How do you trace a CSV field to the ontology and the database?**
Through the mapping: `TapEvent.tapped_at` → `mob:TapEvent` / `time:inXSDDateTime` / `xsd:dateTime`, 1..1 → `DATETIME2 NOT NULL` in the warehouse → rule number in the validation report.

### Semantic modelling

**Q4: Why use OWL at all, rather than a spreadsheet of definitions?**
A spreadsheet describes; OWL is machine-readable. Constraints, inheritance and links to public vocabularies can be queried, validated and used to generate code and checks.

**Q5: How do you manage several ontology versions in parallel?**
A version matrix per class and rule, separate run folders, and validation that targets a configured version. During transitions, data may be validated against both versions.

**Q6: Is an OWL class the same as a table?**
No. One table can feed several classes (`Vehicle` → `mob:Vehicle` and `mob:AccessibleVehicle` when it has a ramp), and one class can come from several tables (`gtfs:Trip` from `Trip` and `ServiceCalendar`).

**Q7: What if a class in the ontology has no source data?**
Report it as a coverage gap, not as a validation failure. Indicators that need it are marked "not available" until a source is found.

### Data quality and validation

**Q8: Do you reject, flag or fix failing records?**
Flag by default with a severity. Errors in mandatory identifiers block delivery; known, safe corrections (date formats, trimming) are automated and logged.

**Q9: The dashboard shows a 95% pass rate. What about the 5%?**
Group failures by rule and source: usually a few causes explain most failures. Fix those at the source system, not in the pipeline.

**Q10: How do you avoid false positives?**
Test rules on real samples, review new rules with the data owner, and start strict rules as warnings before making them errors.

**Q11: Limited compute: which checks first?**
Identifiers and foreign keys first (everything else depends on them), then mandatory fields used by the most indicators, then datatypes and value ranges.

### Implementation

**Q12: How do you extract constraints from OWL files?**
Parse with rdflib, walk `rdfs:subClassOf` to restrictions, and follow superclasses for inherited rules. Watch for anonymous classes (blank nodes) and unions: resolve them to named classes where possible, or the rule becomes unreadable.

**Q13: Why rdflib, and when would you use something else?**
rdflib is fine for files up to a few million triples and for tooling. For large graphs or production queries, use a triple store (GraphDB, Apache Jena Fuseki, Virtuoso) and run SHACL there (pySHACL for smaller graphs, TopBraid or the store's built-in validator for larger ones).

**Q14: How do you mint URIs?**
Stable, opaque and unique: namespace + type + source identifier (`mob:stop_RV1024`). Never use names or row numbers. Keep old identifiers as `owl:sameAs` or `dct:identifier` when a source renumbers.

**Q15: Performance of 1.6 million records against 210 rules?**
Vectorised checks in pandas or SQL run in minutes; per-row Python loops do not. For SHACL on the full graph, validate per named graph or per entity type, in parallel.

### Analysis and visualisation

**Q16: Why show "rules per class"?**
It shows where the model is heavily constrained and where it is thin; a central class with very few rules is often an under-validated risk.

**Q17: Is a 5% failure rate good or bad?**
Depends on the rule: 5% missing optional descriptions is fine; 5% trips without an operator makes an indicator wrong. Report per rule and per indicator, not one global number.

**Q18: How do you define "active" for a vehicle or a service on a given date?**
Active on a reference date if `start_date <= date` and (`end_date` is empty or `end_date >= date`). Always state the reference date in the report.

### Business and impact

**Q19: Who uses the dashboard?**
Data engineers (rules and failures), operators' data owners (their errors), and analysts at the authority (coverage per indicator).

**Q20: How does it reduce manual work?**
Version analysis and validation used to be manual reading and spot checks. Now they are runs and reports; people spend their time on fixing causes.

**Q21: The biggest challenge?**
Agreement on definitions ("what is a trip when a vehicle breaks down halfway?"). The technical fix was easy once the definition was written down in the ontology and the indicator specification.

### Gotcha questions

**Q22: A rule fails for several reasons at once. How do you diagnose it?**
Break the failures down by source, period and field; compare with the previous delivery; check the staging transformation before blaming the source.

**Q23: Personal data in validation logs?**
Log identifiers, not personal details; pseudonymise card numbers in tap events; limit retention; restrict access to raw data.

**Q24: The live demo fails. What's your fallback?**
Screenshots of each dashboard tab, the validation report as CSV, and a two-minute walk-through of the architecture on one slide.

---

## Checklist before the interview

- [ ] Explain triples, URIs, literals and open world in two minutes.
- [ ] Write a SELECT with GROUP BY and FILTER from memory.
- [ ] Explain the OWL vs SHACL difference with one example.
- [ ] Tell each STAR story in under seven minutes.
- [ ] Have one concrete number per story.
- [ ] Prepare two questions about their ontology governance.
- [ ] Decide which details of your real work you can share, and keep the rest at the level of this example.
