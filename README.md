# Querying Data & Transactions with Amazon DynamoDB

![AWS](https://shields.io)
![AWS CloudShell](https://shields.io)
![Database](https://shields.io)

A hands-on cloud database project demonstrating how to create, populate, query, and execute multi-table ACID transactions in **Amazon DynamoDB** using both the **AWS Management Console** and **AWS CloudShell (AWS CLI)**.

---

## Architecture Overview

![Architecture Diagram](images/query-architecture-diagram3.png)

---

## Project Objectives

- **IAM Security Best Practices:** Authenticate into AWS using a least-privilege IAM user instead of the root account.
- **Table Provisioning via CLI:** Create four relational-style NoSQL tables (`ContentCatalog`, `Forum`, `Post`, and `Comment`) with Partition and Sort keys.
- **Batch Data Ingestion:** Download sample JSON datasets and load them into DynamoDB using `batch-write-item`.
- **Console & CLI Querying:** Query data using Partition Keys, Sort Keys, Filter Expressions, Projection Expressions, and Strongly Consistent Reads.
- **Multi-Table Transactions:** Use `transact-write-items` to atomically insert a comment into the `Comment` table while incrementing the comment counter in the `Forum` table.

---

## Repository Structure

```text
DB Project 2/
├── README.md          # Project summary, architecture, and quickstart
├── WALKTHROUGH.md     # Complete step-by-step guide with commands and screenshots
└── images/            # Console, CloudShell, and architecture screenshots
```

---

## DynamoDB Schema Design

| Table Name           | Partition Key (`HASH`)     | Sort Key (`RANGE`)               | Provisioned Throughput |
| :------------------- | :------------------------- | :------------------------------- | :--------------------- |
| **`ContentCatalog`** | `Id` (`N` - Number)        | —                                | 1 RCU / 1 WCU          |
| **`Forum`**          | `Name` (`S` - String)      | —                                | 1 RCU / 1 WCU          |
| **`Post`**           | `ForumName` (`S` - String) | `Subject` (`S` - String)         | 1 RCU / 1 WCU          |
| **`Comment`**        | `Id` (`S` - String)        | `CommentDateTime` (`S` - String) | 1 RCU / 1 WCU          |

---

## Key AWS CLI Operations Used

- `aws dynamodb create-table` — Provisions tables with defined attribute types and key schemas.
- `aws dynamodb wait table-exists` — Halts script execution until table creation completes (`ACTIVE` state).
- `aws dynamodb batch-write-item` — Bulk-loads structured JSON items into tables.
- `aws dynamodb get-item` — Retrieves single items with options for `--consistent-read`, `--projection-expression`, and `--return-consumed-capacity`.
- `aws dynamodb transact-write-items` — Executes atomic `Put` and `Update` operations across multiple tables simultaneously.

---

## Full Step-by-Step Guide

For the complete walkthrough—including every terminal command, output verification, troubleshooting notes, and console screenshots—check out **[WALKTHROUGH.md](./WALKTHROUGH.md)**.
