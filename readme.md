# Week 1 – Foundations of AWS & Data Engineering Basics

**Dataset:** NYC Yellow Taxi Trips  
**Focus:** AWS, Python, SQL, Data Modeling, MDM, Governance, CI/CD  

---

## Week Objective

Build strong foundations in **cloud-native data engineering** with a **governance-first mindset**, using the NYC Yellow Taxi dataset to simulate real-world enterprise data scenarios.

---

## Dataset Overview

**Components**
- Yellow Trips Data Dictionary  
- Taxi Zone Lookup Table (CSV)  
- Yellow Taxi Trip Records (PARQUET)  


---

## Day 1 – AWS Fundamentals & Core Skills

### Topics Covered
- AWS core services: S3, IAM, Glue, Lambda, CloudWatch, CloudTrail, RDS
- IAM users, groups, roles
- Security & least-privilege access
- GitHub repository setup

### Hands-on
- Created S3 bucket with versioning enabled
- Created IAM users and roles
- Initialized GitHub repo

**Screenshots**
![S3 Versioning Enabled](./data/S3_Bucket.png)
![IAM Users & Groups](./data/IAM_Dashboard.png)

**Key Learnings**
- IAM roles are preferred over long-lived access keys
- Versioning is critical for auditability and recovery
- Git is foundational for CI/CD

---

## Day 2 – Python for Data Engineering & S3 Deep Dive

### Topics Covered
- Python & Pandas refresher
- Boto3 (AWS SDK for Python)
- JSON & CSV handling
- S3 concepts: prefixes, storage classes, lifecycle rules

### Governance Concepts
- Technical, business, and operational metadata
- Data classification: Public, Internal, Confidential, Restricted
- Access governance

### Hands-on
- Organized S3 data using prefixes
- Applied object-level tags (Owner, Classification, Domain)
- Created metadata manifest (YAML/JSON)

**Screenshots**
![S3 Prefix Organization](./data/S3_Bucket.png)
![Object Tags](./data/S3_tags.png)

**Key Learnings**
- Metadata enables governance automation
- Lifecycle rules support cost optimization and compliance

---

## Day 3 – Data Modeling with Governance Lens

### Topics Covered
- SQL joins, aggregations, window functions, CTEs
- ACID properties and normalization
- Star schema design
- Slowly Changing Dimensions (SCD Type 1 & 2)

### Governance Focus
- Master vs transactional vs reference data
- Critical Data Elements (CDEs)
- Data dictionary with governance attributes

**Key Learnings**
- Modeling decisions directly impact governance
- Master data requires ownership and stewardship

---

## Day 4 – Master Data Management (MDM)

### MDM Concepts
- Business value of MDM
- Domains: Customer, Product, Location, Vendor
- MDM styles: Registry, Consolidation, Coexistence, Centralized

### Governance Model
**Roles**
- Data Owner
- Data Steward
- Data Custodian
- Data Consumer

### Hands-on
- Identified master domains (Taxi Zones, Vendors, Rate Codes)
- Designed matching & survivorship rules
- Built master tables in RDS with audit columns

**Screenshots**
![RDS Schema with Audit Columns](./data/RDS_MYSQL.png)
![RDS](./data/Rds.png)

**Key Learnings**
- MDM is a business discipline, not just IT
- Auditability is mandatory for master data

---

## Day 5 – CI/CD & Governance as Code

### Technical Topics
- Git workflows (branching, PRs, reviews)
- GitHub Actions for CI/CD
- Terraform basics
- Environment separation (dev/staging/prod)

### Governance-as-Code
- Data quality rules (YAML)
- IAM & bucket policies
- Metadata schemas
- Approval workflows

### Hands-on
- Terraform templates for S3, Lambda, RDS
- CI/CD pipeline with approval gates
- Version-controlled governance configs



**Key Learnings**
- Governance should be automated and version-controlled
- CI/CD improves reliability and audit readiness

---

## Week 1 Deliverables

-  Week 1 wiki documentation
-  Data processing application with CI/CD
-  RDS master data schema with governance metadata
-  MDM governance framework
-  Governance charter (RACI, decision rights, escalation paths)

**Repository Structure**
![Repository Structure](./data/CICD_pipeline.png)

---

##  Final Takeaways

- Governance must be embedded from Day 1
- Cloud, data modeling, MDM, and CI/CD are deeply interconnected
- Treat data as a product with owners, quality rules, and lifecycle

---

