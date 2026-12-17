# Linked Data on the Web: Publishing RDF as Open Data

*Publishing your semantic data systems so machines can discover, crawl, and integrate them automatically*

---

## The Problem: Data Silos

Your organization publishes data on the web. But:

- It's PDF files, spreadsheets, CSV downloads
- People manually download and process it
- Each person interprets it differently
- No machine can find relationships
- When you update data, old copies stay around
- Integration takes months of custom work

**Result**: Your public data isn't really "on the web"—it's just files stored there.

---

## The Solution: Linked Data

> "A Web of data consists of data from around the world that is linked together so that it can be found, browsed, crawled, integrated, and so on. In a Web of data, the core idea is linked data—datasets and data elements linked across the WWW in the same way web pages are linked."

**What if your data worked like the web itself?**

```
Traditional Web:
  Page A → links to → Page B → links to → Page C
  (Humans click links, read pages)

Web of Data:
  Data A → URIs link to → Data B → URIs link to → Data C
  (Machines follow URIs, discover relationships)
```

Same principle. Different format.

---

## The Three Rules of Linked Data

### Rule 1: Use HTTP URIs for Everything

Instead of ambiguous IDs:
```
❌ EmployeeID = 123
❌ Name = "Alice"
❌ Department = 5
```

Use globally unique HTTP URIs:
```
✅ http://example.org/employees/emp123
✅ http://example.org/departments/dept5
```

**Why HTTP?** Two reasons:

1. **Identifier**: Like a social security number
2. **Locator**: You can look it up and get data

```
curl http://example.org/employees/emp123
→ Returns RDF describing that employee
```

### Rule 2: Publish RDF Descriptions

When someone looks up your URI, return machine-readable data:

```
GET http://example.org/employees/emp123
→ Content-Type: text/turtle

@prefix corp: <http://example.org/ontology#> .

<http://example.org/employees/emp123>
  a corp:Employee ;
  corp:hasName "Alice Johnson" ;
  corp:hasSalary 100000 ;
  corp:worksAt <http://example.org/departments/dept5> .
```

### Rule 3: Link to Other Data

In your RDF descriptions, link to other HTTP URIs:

```
emp123 worksAt dept5
       → dept5 locatedIn region789
           → region789 partOf country456
```

Now machines can **crawl your data** like they crawl web pages.

---

## Why This Matters: Real Examples

### Example 1: DBpedia (Wikipedia as Data)

Wikipedia publishes human-readable articles:
```
https://en.wikipedia.org/wiki/Paris
```

DBpedia extracts that data and publishes it as RDF:
```
http://dbpedia.org/resource/Paris

Returns RDF:
  a dbpedia:City ;
  dbpedia:country dbpedia:France ;
  dbpedia:population 2161000 ;
  dbpedia:foundingDate "259 BC"^^xsd:gYear ;
  rdfs:seeAlso wikipedia-en:Paris .
```

**Now researchers can query it:**
```sparql
SELECT ?city ?country WHERE {
  ?city a dbpedia:City ;
        dbpedia:country ?country ;
        dbpedia:population ?pop .
  FILTER (?pop > 1000000)
}
```

**Result**: All cities with over 1M population. Machine-discovered, in seconds.

### Example 2: UniProt (Protein Data)

UniProt publishes 21 million protein sequences:

```
http://purl.uniprot.org/uniprot/P43121
→ MUC18 (Cell surface glycoprotein)
→ Returns RDF with sequence, function, organism, etc.
```

**Scientist workflow:**

**Old way:**
1. Go to UniProt website
2. Search for protein manually
3. Download FASTA file
4. Run local analysis tool
5. Manually link to other databases

**New way:**
```sparql
# Query multiple protein databases at once
SELECT ?protein ?sequence ?organism
WHERE {
  ?protein a up:Protein ;
           up:organism ?org ;
           up:sequence ?sequence ;
           rdfs:seeAlso ?disease_db .
  FILTER regex(?sequence, "MGKG.*LPSL")
}
```

Done. Automatic. No manual work.

### Example 3: The Wikidata Approach

Wikidata publishes every concept with an HTTP URI:

```
Xavier Dolan (filmmaker): http://www.wikidata.org/entity/Q551861
Paris (city):             http://www.wikidata.org/entity/Q90
France (country):         http://www.wikidata.org/entity/Q142
```

Dereference any URI:
```
GET http://www.wikidata.org/entity/Q551861

Returns RDF:
  a wikibase:Item ;
  rdfs:label "Xavier Dolan"@en ;
  wdt:P31 wd:Q5 .              # Instance of: Human
  wdt:P27 wd:Q142 .            # Country of citizenship: France
  wdt:P106 wd:Q2526255 .       # Occupation: Film director
  wdt:P166 wd:Q2042670 .       # Award: Jury Prize (Cannes)
```

Connect across 60+ million Wikidata items, all linked by URIs.

---

## The Design Challenge: Minting URIs

You can create URIs lots of ways. Some are better than others.

### Bad URI Pattern

```
http://example.org/employees/alice-johnson-born-1985-salary-100k-dept-5
```

**Problems:**
- Too long
- Reveals sensitive data
- If any data changes, should URI change?
- Encodes business logic (salary in URI?)

### Acceptable Pattern

```
http://example.org/employees/emp123
```

**Works, but:**
- What if employee ID 123 gets reassigned to a different person?
- Depends on ID field being truly unique

### Best Pattern

```
http://example.org/employees/alice-johnson
```

Or:

```
http://example.org/employees/alice.johnson@company.com
```

**Principles:**
- Stable: Won't change if data changes
- Meaningful: Humans understand what it identifies
- Persistent: Will work in 10 years
- Unique: No collisions with other employees

---

## The Domain Name Problem

**Critical rule**: Choose your domain carefully.

```
You create URIs: http://mycompany.com/employees/emp123
Five years later: mycompany.com expires
New owner takes over mycompany.com
Your URIs break or point to wrong data
```

**Solution: Use a persistent domain**

| Option | Example | Risk |
|--------|---------|------|
| **PURL service** | http://purl.org/myorg/emp123 | Librarians maintain; very stable |
| **Non-profit domain** | http://w3.org/... | W3C exists since 1994; unlikely to disappear |
| **Institutional domain** | http://myuniversity.edu/... | Universities last centuries |
| **Your organization** | http://example.org/... | Only if you commit long-term |
| **Personal domain** | http://myname.com/... | Must renew yearly; risky for permanent URIs |

### Real Example: UniProt Strategy

UniProt uses a persistent URI service:

```
Persistent URI: http://purl.uniprot.org/uniprot/P43121

When accessed:
→ HTTP 303 redirect to → https://www.uniprot.org/uniprot/P43121

Why this architecture?
- purl.uniprot.org is "permanent" (owned by library infrastructure)
- uniprot.org can change servers/hosting without breaking URIs
- If UniProt moves to new provider, they redirect to new location
```

**Lesson**: Separate the **persistent identifier** (purl.uniprot.org) from the **current location** (uniprot.org).

---

## Publishing Your Data: Two Approaches

### Approach 1: Slash URIs (More Common)

```
GET http://example.org/employees/emp123
→ Server responds with RDF about emp123 only
→ More HTTP requests (one per resource)
→ More granular control
```

**Content negotiation** determines format:

```bash
# Request Turtle
curl -H "Accept: text/turtle" \
     http://example.org/employees/emp123
# Returns: @prefix vocab: ...
#          <emp123> a vocab:Employee ; ...

# Request JSON-LD
curl -H "Accept: application/ld+json" \
     http://example.org/employees/emp123
# Returns: { "@context": {...}, "@id": "emp123", ... }

# Request RDF/XML
curl -H "Accept: application/rdf+xml" \
     http://example.org/employees/emp123
# Returns: <?xml version="1.0"?> <rdf:RDF> ...
```

### Approach 2: Hash URIs

```
GET http://example.org/employees#emp123
→ Server responds with batch of employees
→ Browser removes #emp123 fragment
→ Fewer HTTP requests
→ Less granular
```

**Recommendation**: Use slash URIs for public linked data (more standard).

---

## The Ratatouille Metaphor: Building the Web of Data

> "Preparing, publishing, and (re)using linked data has a lot in common with cooking ratatouille. Each vegetable is cooked separately (stage 1). Then mixed into one dish (stage 2). Then used as an ingredient for other dishes (stage 3)."

### Stage 1: Prepare Each Data Source

Your healthcare system has multiple data owners:

```
HR Department:
  → Converts employee data to RDF
  → Publishes at http://hr.healthcare.org/sparql

Finance Department:
  → Converts salary/billing data to RDF
  → Publishes at http://finance.healthcare.org/sparql

Care Operations:
  → Converts assignment/schedule data to RDF
  → Publishes at http://operations.healthcare.org/sparql
```

Each owner:
- Decides what to share (respect privacy, security)
- Manages their own volume/velocity
- Controls their own infrastructure

### Stage 2: Mix (Data Scientist)

Researcher aggregates all three using federated SPARQL:

```sparql
SELECT ?employee ?name ?salary ?assignment
WHERE {
  ?emp a corp:Employee .
  
  # Query HR system
  SERVICE <http://hr.healthcare.org/sparql> {
    ?emp corp:hasName ?name .
  }
  
  # Query Finance system
  SERVICE <http://finance.healthcare.org/sparql> {
    ?emp corp:hasSalary ?salary .
  }
  
  # Query Operations system
  SERVICE <http://operations.healthcare.org/sparql> {
    ?emp corp:assignedToUnit ?assignment .
  }
}
```

**Result**: New integrated dataset (the "ratatouille"!)

### Stage 3: Publish as Ingredient

Researcher publishes findings:

```
http://myresearch.org/healthcare-analytics-2024/sparql

Now OTHER researchers can:
  → Query this new dataset
  → Combine with their own data
  → Publish new findings
```

**Chain of value**: Data → Analysis → New Data → New Analysis → Publications

---

## Building a Linked Data Endpoint

If you want to publish your data:

### Step 1: Design Your URIs

```turtle
# Namespace definition
@prefix corp: <http://example.org/corporate/ontology#> .
@prefix data: <http://example.org/corporate/data/> .

# Example URIs
data:emp123      # Employees
data:dept5       # Departments
data:project789  # Projects
```

### Step 2: Convert Data to RDF

Using R2RML (from previous chapters):

```turtle
<#EmployeeMapping>
  rr:logicalTable [ rr:tableName "employees" ] ;
  rr:subjectMap [
    rr:template "http://example.org/corporate/data/emp{ID}" ;
    rr:class corp:Employee
  ] ;
  rr:predicateObjectMap [
    rr:predicate corp:hasName ;
    rr:objectMap [ rr:column "EmployeeName" ]
  ] .
```

### Step 3: Set Up SPARQL Endpoint

Deploy GraphDB, Virtuoso, or Jena:

```
http://example.org/corporate/sparql
```

Now anyone can query:
```sparql
SELECT ?name ?salary
WHERE {
  ?emp a corp:Employee ;
       corp:hasName ?name ;
       corp:hasSalary ?salary .
  FILTER (?salary > 50000)
}
```

### Step 4: Support Content Negotiation

Configure your server to return different formats:

```
GET http://example.org/corporate/data/emp123
  Accept: text/turtle
  → Returns Turtle format

GET http://example.org/corporate/data/emp123
  Accept: application/ld+json
  → Returns JSON-LD format
```

### Step 5: Document Your Ontology

Make ontology URIs dereferenceable:

```
GET http://example.org/corporate/ontology#Employee
→ Returns RDF defining Employee class

GET http://example.org/corporate/ontology#hasSalary
→ Returns RDF defining salary property
```

People (and machines) can now understand your schema.

---

## REST and Linked Data Platform

If you want to enable CREATE/UPDATE/DELETE (not just read-only), use the Linked Data Platform (LDP):

```
# Read existing employee
GET /employees/emp123
→ Returns RDF

# Create new employee
POST /employees
→ Send new RDF
→ Returns new URI /employees/emp456

# Update employee
PUT /employees/emp123
→ Send updated RDF

# Partial update
PATCH /employees/emp123
→ Send only changed fields

# Delete
DELETE /employees/emp123
```

Same REST principles as REST APIs, but for linked data.

---

## Challenges in Practice

### Challenge 1: What If Data Changes?

```
Original: http://example.org/emp/alice
  hasName "Alice Smith"

Later: She gets married
  hasName "Alice Johnson"

Do I:
a) Keep same URI (easier for linked data)
b) Create new URI (more accurate history)
```

**Answer**: Keep the same URI, but track changes:

```turtle
<alice>
  corp:hasName "Alice Johnson" ;
  prov:wasInfluencedBy [ a prov:Activity ; prov:atTime "2024-06-15" ] .
```

### Challenge 2: Sensitive Data

```
❌ DON'T publish: http://example.org/patient/alice/salary/100000

✅ DO publish anonymized:
   http://example.org/patient/patient-456789
   (with appropriate access controls)
```

### Challenge 3: URI Collision

Two different datasets use same URI for different things:

```
System A: http://example.org/resource/123 = Person
System B: http://example.org/resource/123 = Organization
```

**Solution**: Use different namespace prefixes or clarifying paths:

```
System A: http://example.org/people/person123
System B: http://example.org/orgs/org123
```

---

## My KIK-V Implementation Roadmap

**Current State:**
- ✅ Have RDF data (converted from SQL)
- ✅ Have SPARQL queries (internal)
- ❌ NOT published as linked data

**To Publish:**

### Month 1: URI Design
- Define stable namespace
- Design URI patterns for employees, projects, assignments
- Document design decisions

### Month 2: Content Negotiation
- Set up Apache/Nginx to serve RDF/Turtle/JSON-LD
- Configure SPARQL endpoint
- Test dereferencing

### Month 3: Ontology Documentation
- Make ontology URIs dereferenceable
- Document classes, properties, constraints
- Link to external standards (schema.org, FOAF)

### Month 4: Security & Access
- Add authentication to sensitive data
- Implement role-based views
- Document data access policies

### Month 5: Testing & Optimization
- External systems test integration
- Performance tune SPARQL queries
- Cache frequently-accessed resources

### Month 6+: Ongoing
- Monitor external usage
- Update data regularly
- Respond to feedback
- Contribute to standards

---

## Key Takeaway

The Semantic Web vision is simple:

1. **Publish data with URIs** (not just files)
2. **Make URIs dereferenceable** (look them up to get data)
3. **Link to other URIs** (enable crawling)

When every organization does this, the entire world's data becomes discoverable, integrable, and useful.

---

## Resources

**Learn More:**
- [W3C Linked Data Guidelines](https://www.w3.org/wiki/LinkedData)
- [5-Star Linked Data Rating](https://5stardata.info/)
- [Linked Data Platform Spec](https://www.w3.org/TR/ldp/)

**Public Endpoints to Explore:**
- [Wikidata SPARQL](https://query.wikidata.org/)
- [DBpedia SPARQL](https://dbpedia.org/sparql)
- [UniProt Linked Data](http://www.uniprot.org/uniprotkb/)

**Tools:**
- **GraphDB**: Full-featured RDF store
- **Virtuoso**: Hybrid SQL + RDF
- **Jena**: Java RDF library
- **rdflib**: Python RDF library

**Series:**
- [Part 1: RDF Foundations](01-semantic-web-foundations.md)
- [Part 2: OWL Pipelines](02-owl-pipeline-architecture.md)
- [Part 3: CDM Mapping](03-cdm-owl-mapping.md)
- [Part 4: Validation Dashboard](04-validation-dashboard.md)
- [Part 5: Lessons Learned](05-lessons-learned.md)
- [Part 6: Why Models Matter](06-semantic-web-models-explained-simply.md)
- **Part 7: Linked Data (You are here)**

---

**What will you publish as linked data?**
