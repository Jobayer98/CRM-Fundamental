# **Phase 1: CRM Fundamentals**

## **Day 03 — Lead, Contact, Account and Opportunity**

These four entities are the fundamental building blocks of a sales CRM. Before designing a CRM system, you need to understand what they represent and how they relate to each other.

## **1. Understanding the core entities**

Imagine you own a software company that sells ERP solutions.

One day, a person named John from ABC Limited submits an inquiry through your website.

**Lead — A potential customer**

John has expressed interest in your ERP software, but you haven't qualified him yet.

Example: John, interested in ERP software.

**Account — A business or customer organization**

ABC Limited is the company with which you want to establish a business relationship.

Example: ABC Limited.

**Contact — A known individual**

John is a person associated with ABC Limited, with whom your sales team communicates.

Example: John, IT Manager at ABC Limited.

**Opportunity — A potential business deal**

ABC Limited is considering purchasing your ERP software for $20,000.

Example: ERP implementation deal worth $20,000.

## **2. Lead conversion workflow**

When a salesperson communicates with John, they discover that his company has a genuine requirement, sufficient budget and an expected purchase timeline.

The salesperson qualifies and converts the lead.
![alt text](image-5.png)

Lead conversion transforms an unqualified prospect record into structured business relationships and, where appropriate, a sales opportunity.

## **3. Entity relationships (ER diagram)**
![alt text](image-6.png)

From a software architect's perspective, understanding these relationships is extremely important.

| Relationship          | Cardinality  |
| --------------------- | ------------ |
| Account → Contact     | One-to-Many  |
| Account → Opportunity | One-to-Many  |
| Contact ↔ Opportunity | Many-to-Many |

One company can have multiple employees, multiple business deals and multiple people involved in each deal.

## **4. Database design**

Here is a simplified relational database schema.

**Leads**

| Column       | Data type |
| ------------ | --------- |
| id           | UUID (PK) |
| name         | VARCHAR   |
| email        | VARCHAR   |
| company_name | VARCHAR   |
| source       | VARCHAR   |
| status       | VARCHAR   |
| owner_id     | UUID      |
| created_at   | TIMESTAMP |

**Accounts**

| Column   | Data type |
| -------- | --------- |
| id       | UUID (PK) |
| name     | VARCHAR   |
| industry | VARCHAR   |
| website  | VARCHAR   |
| owner_id | UUID      |

**Contacts**

| Column      | Data type |
| ----------- | --------- |
| id          | UUID (PK) |
| account_id  | UUID (FK) |
| name        | VARCHAR   |
| email       | VARCHAR   |
| phone       | VARCHAR   |
| designation | VARCHAR   |

**Opportunities**

| Column              | Data type |
| ------------------- | --------- |
| id                  | UUID (PK) |
| account_id          | UUID (FK) |
| name                | VARCHAR   |
| amount              | DECIMAL   |
| currency            | VARCHAR   |
| stage               | VARCHAR   |
| probability         | DECIMAL   |
| expected_close_date | DATE      |

**Opportunity_Contacts (Junction Table)**

| Column         | Data type     |
| -------------- | ------------- |
| opportunity_id | UUID (PK, FK) |
| contact_id     | UUID (PK, FK) |
| role           | VARCHAR       |

The junction table solves the many-to-many relationship between contacts and opportunities.

For example, the CEO, CTO and IT Manager may all participate in the same ERP purchasing decision.

## **5. High-level system architecture**
![alt text](image-7.png)

The Lead Conversion Orchestrator coordinates the creation or reuse of accounts, contacts and opportunities.

These modules can initially exist inside a modular monolith. You don't need separate microservices for each entity.

## **6. How to implement lead conversion**

**Example API endpoint:**

```
POST /api/leads/{leadId}/convert
```

**Request body:**

```
{
  "createOpportunity": true,
  "opportunityName": "ERP Implementation",
  "amount": 20000,
  "currency": "USD"
}
```

**Backend execution flow:**

1. Validate user permissions and lead status.
2. Begin database transaction.
3. Find or create an Account.
4. Find or create a Contact.
5. Create an Opportunity if requested.
6. Associate the relevant Contact with the Opportunity.
7. Mark the Lead as converted and store references to the resulting records.
8. Commit transaction.

If any database operation fails, roll back the transaction to prevent inconsistent data.

## **7. Opportunity lifecycle**

An opportunity progresses through different sales stages until the deal is won or lost.

Qualification

Requirement Analysis

Proposal

Negotiation

**Closed Won**

Deal successful

**Closed Lost**

Deal unsuccessful

## **8. Common mistakes when designing CRM**

| Mistake                           | Solution                                       |
| --------------------------------- | ---------------------------------------------- |
| Treating every lead as a customer | Separate prospects from established customers  |
| Creating duplicate accounts       | Implement duplicate detection                  |
| Deleting converted leads          | Preserve conversion history                    |
| Allowing repeated conversions     | Implement idempotency and concurrency controls |
| Partial conversion failure        | Use database transactions                      |
| Assuming one contact per deal     | Use a junction table                           |

## **9. Remember these four concepts**

**Lead**

Someone who might buy.

**Account**

The organization we do business with.

**Contact**

The person we communicate with.

**Opportunity**

The deal we want to win.

**Architecture note:** I have used a traditional B2B CRM model with a relational database and modular monolith architecture. This is a simplified learning design, not a complete production schema. Different CRM platforms may implement lead conversion and entity relationships differently.