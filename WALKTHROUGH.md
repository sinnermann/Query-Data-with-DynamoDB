# Database Project 2: Query Data with DynamoDB — Complete Walkthrough

In this second database-related project, I will:

- Upload tables and data into **Amazon DynamoDB** using **AWS CloudShell**.
- Query DynamoDB through both the **AWS Management Console** and **CloudShell**.
- Set up a **transaction** to edit **two tables at once**.

---

## Project Roadmap

1. **Step #1:** Log in with your IAM user
2. **Step #2:** Set up DynamoDB tables with AWS CLI
3. **Step #3:** Load data into your tables
4. **Step #4:** Run your first query in the Console
5. **Step #5:** Run queries with AWS CLI
6. **Step #6:** Set up a multi-table transaction

---

## Step 1: Log In with Your IAM User

To start the project, let’s first log in to our AWS account as an **IAM user** (not the root user).

> **Security Reminder:**
> In AWS, a user is a person or a computer that can interact with the AWS cloud. When you create an AWS account for the first time, the login you get is called the **root user**. AWS strongly recommends not using your root user for everyday tasks to protect your account from security breaches.
>
> Instead, you should create **IAM users**. If a root user is the master key to your AWS account, think of IAM users as key copies—they have separate usernames and passwords and can be restricted to limited access to your account's resources.

---

## Step 2: Set Up DynamoDB Tables with AWS CLI

Let's start with the most fundamental ingredient—a DynamoDB table! Once we have our tables, we can populate them with data and query them for insights. In this step, I will run commands inside **AWS CloudShell** to create four DynamoDB tables.

![DynamoDB Table Setup Architecture](images/query-architecture-diagram3.png)

At the top of your AWS Management Console, select the icon for **AWS CloudShell**:

![AWS CloudShell Icon in Console](images/CloudShellIcon.png)

AWS CloudShell is a browser-based shell inside your AWS Management Console—a ready-to-use space to run code. The great thing about AWS CloudShell is that it already has the **AWS CLI** pre-installed.

**AWS CLI (Command Line Interface)** is a tool that lets you create, delete, and update AWS resources using commands instead of clicking through the console. Normally, you would have to install AWS CLI locally on your computer, but CloudShell comes with it ready out of the box. Cloud engineers rely heavily on the CLI to automate tasks and manage cloud environments efficiently using scripts.

Wait about 30 seconds for your CloudShell environment to initialize, then run these commands to create four new tables:

```bash
aws dynamodb create-table \
  --table-name ContentCatalog \
  --attribute-definitions \
    AttributeName=Id,AttributeType=N \
  --key-schema \
    AttributeName=Id,KeyType=HASH \
  --provisioned-throughput \
    ReadCapacityUnits=1,WriteCapacityUnits=1 \
  --query "TableDescription.TableStatus"

aws dynamodb create-table \
  --table-name Forum \
  --attribute-definitions \
    AttributeName=Name,AttributeType=S \
  --key-schema \
    AttributeName=Name,KeyType=HASH \
  --provisioned-throughput \
    ReadCapacityUnits=1,WriteCapacityUnits=1 \
  --query "TableDescription.TableStatus"

aws dynamodb create-table \
  --table-name Post \
  --attribute-definitions \
    AttributeName=ForumName,AttributeType=S \
    AttributeName=Subject,AttributeType=S \
  --key-schema \
    AttributeName=ForumName,KeyType=HASH \
    AttributeName=Subject,KeyType=RANGE \
  --provisioned-throughput \
    ReadCapacityUnits=1,WriteCapacityUnits=1 \
  --query "TableDescription.TableStatus"

aws dynamodb create-table \
  --table-name Comment \
  --attribute-definitions \
    AttributeName=Id,AttributeType=S \
    AttributeName=CommentDateTime,AttributeType=S \
  --key-schema \
    AttributeName=Id,KeyType=HASH \
    AttributeName=CommentDateTime,KeyType=RANGE \
  --provisioned-throughput \
    ReadCapacityUnits=1,WriteCapacityUnits=1 \
  --query "TableDescription.TableStatus"
```

### Summary of Created Tables

- **`ContentCatalog` Table:** Uses a numeric (`N`) partition key called `Id`.
- **`Forum` Table:** Uses a string (`S`) partition key called `Name`.
- **`Post` Table:** Uses a partition key called `ForumName` and a sort key called `Subject`.
- **`Comment` Table:** Uses a partition key called `Id` and a sort key called `CommentDateTime`.

AWS CloudShell instructs the AWS CLI to communicate with DynamoDB and provision these tables:

![CloudShell Create Table Output](images/CLI.png)

> **Tips:**
>
> - If your terminal stops updating, press **Enter** on your keyboard to execute the last command.
> - If a **Safe Paste** warning dialog appears, select **Paste**.

### Verify Table Creation with `wait` Commands

Let's confirm those tables were actually created. Run these `wait` commands and wait until they all finish executing:

![DynamoDB Wait Commands](images/commandToCheck.png)

```bash
aws dynamodb wait table-exists --table-name ContentCatalog
aws dynamodb wait table-exists --table-name Forum
aws dynamodb wait table-exists --table-name Post
aws dynamodb wait table-exists --table-name Comment
```

When you run a `wait` command, you are telling your terminal to pause until a specific condition is met—in this case, _"do not finish running this command until the table is active and ready"_. `wait` commands prevent downstream commands from failing due to missing resources.

Now head into your **DynamoDB Console** and select the **Tables** tab to confirm all four new tables appear (refresh the page if you don't see them immediately):

![Four Active Tables in DynamoDB Console](images/tables.png)

> **Database Concept Reminder:**
> Amazon DynamoDB is a **non-relational (NoSQL), key-value database service**. Unlike relational databases that organize data into rigid rows and columns and rely on SQL, DynamoDB stores data as flexible **items** and **attributes** inside tables.

---

## Step 3: Loading Data into Tables

Now that our DynamoDB tables are set up, we can load sample data into them, inspect the items, and update attributes.

Head back into your **CloudShell** terminal, then download and unzip the sample dataset archive:

![Download and Unzip Commands](images/unzip.png)

```bash
curl -O https://googleapis.com
unzip nextworksampledata.zip
cd nextworksampledata
```

CloudShell provides **1 GB of persistent storage**, allowing you to save files and store automation scripts directly in your environment so you don't have to run AWS CLI commands line by line.

### Troubleshooting: File Replacement Prompt

Did you run into this prompt when running `unzip`?

![Unzip Replace Prompt Error](images/error.png)

This happens if files from a previous lab session still exist in your CloudShell storage. CloudShell asks which copy of the file you want to keep. Press **`y`** (or **`A`** for All) on the prompts to overwrite with the latest version:

![Confirming File Replacement with Y](images/SayYesToRelpace.png)

Run `ls` inside `nextworksampledata` to confirm all JSON files are extracted in your CloudShell environment:

![Listing Extracted JSON Files](images/seeContent.png)

### Inspecting the JSON Data Format

To inspect the contents of `Forum.json` directly in the terminal, run:

```bash
cat Forum.json
```

![Output of cat Forum.json](images/Forum.file.png)

The `cat` command prints file contents directly to your terminal screen for quick verification. Notice how `Forum.json` is structured specifically for DynamoDB's batch loader:

- `"Forum"`: Specifies the target DynamoDB table.
- `"PutRequest"`: Instructs DynamoDB to insert a new item into the `Forum` table.
- `"Item"`: Defines the attributes and data types (`"S"` for String, `"N"` for Number). Notice how the first item has five attributes (`Name`, `Category`, `Posts`, `Comments`, `Views`), while the second item only has three.

### Batch-Loading Data into All Four Tables

Load the data from all four JSON files into DynamoDB using the `batch-write-item` command:

![Batch Write Item Commands](images/loadingData.png)

```bash
aws dynamodb batch-write-item --request-items file://ContentCatalog.json
aws dynamodb batch-write-item --request-items file://Forum.json
aws dynamodb batch-write-item --request-items file://Post.json
aws dynamodb batch-write-item --request-items file://Comment.json
```

- `aws dynamodb batch-write-item` inserts multiple items into DynamoDB tables in a single API call.
- `--request-items file://FILENAME.json` instructs the CLI to read the payload from your local CloudShell directory.
- After each command, DynamoDB returns `"UnprocessedItems": {}` confirming every item was written successfully.

### Viewing and Exploring Loaded Data in the Console

1. Head back to the **DynamoDB Console**.
2. Select **Tables** (or **Explore items**) from the left-hand navigation panel.
3. Pick the **`ContentCatalog`** table and select **Explore table items**.

Our items are now on display:

![ContentCatalog Items in Console](images/contensOfContentCatalog.png)

Scroll through the columns and look at `ContentType`—some items are `Project` and others are `Video`. Click into a **Project** item (for example, `Id` = `1`) to view its attributes:

![Project Item Attributes](images/ItemAttributes.png)

Click **Save and close** when finished. Now open a **Video** item (for example, `Id` = `203`):

![Video Item Attributes](images/videoItem.png)

## Notice that `Difficulty` and `ProjectCategory` do not appear here. This highlights **DynamoDB's schema flexibility**: every item in a table can have its own unique set of attributes without requiring null placeholders across the rest of the table.

## Step 4: Running the First Query with the Console

Now that our tables are populated, let's extract insights using **Queries**.

1. Stay on the **`ContentCatalog`** table and select **Query** under **Scan or query items**.
2. Under **Partition key** (`Id`), enter **`201`**.

![Querying ContentCatalog Partition Key 201](images/IDPartKey.png)

> **How Partition Keys Work:**
> Think of a partition key as the primary filter DynamoDB uses to locate data partitions quickly. While partition key values don't have to be unique across all table designs (e.g., grouping items by `"Color"`), in `ContentCatalog`, each item has a unique `Id`, enabling instant lookup of a specific item.

3. Select **Run**. Only the matching item (`Id = 201`) is returned:

![Result of ContentCatalog Query](images/resultOfQuery.png)

### Querying with Both Partition Key and Sort Key (`Comment` Table)

Let’s query another table that uses a composite primary key:

1. From the **Tables** list on the left, select **`Comment`**.
2. Expand **Scan or query items** and select **Query**.

![Comment Table Partition and Sort Key View](images/CommentTable.png)

Notice there is now both a **Partition key** (`Id`) and a **Sort key** (`CommentDateTime`).

> **How Sort Keys Work:**
> A **sort key** is a secondary key used to refine and order results within a partition. You must still provide the partition key first to locate the partition, after which the sort key filters items inside that partition. Sort keys are optional at table creation, which is why `ContentCatalog` works with only a partition key.

Before running our filtered query, inspect all items in `Comment`:

![All Items in Comment Table](images/CommentItems.png)

This table stores comments left on posts—notice how each comment's `Id` matches the `ForumName/Subject` of the post in the `Post` table.

Now let's query for comments on the post `I have a question/Just Complete Project #7 Dependencies and CodeArtifacts` posted after **September 1, 2024**:

1. Under **`Id` (Partition key)**, enter:
   ```text
   I have a question/Just Complete Project #7 Dependencies and CodeArtifacts
   ```
2. Under **`CommentDateTime` (Sort key)**, change the dropdown from `Equal to` to **`Greater than`**.
3. Enter **`2024-09-01`** as the sort key value.
4. Select **Run**.

![Running Composite Key Query on Comment Table](images/runninQuery.png)

### Why You Cannot Query Without a Partition Key

Next, suppose we try to find all comments posted by `Wednesday Addams` by leaving the Partition key (`Id`) and Sort key (`CommentDateTime`) blank and only adding a **Filter** (`PostedBy = User Wednesday Addams`).

Clicking **Run** produces a validation error:

![Empty Partition Key Validation Error](images/partID.png)

In DynamoDB, a **Query** operation _requires_ a Partition Key value (otherwise, you would have to perform a full-table **Scan** or create a Global Secondary Index).

Let's supply the Partition key (`I have a question/Location of Documentation/ IAM User Setup for the projects.`), Sort key (`2024-09-15T19:58:22.947Z`), and the Filter (`PostedBy = Wednesday Addams`) and run the query again:

![Querying Comment Table for Wednesday Addams](images/QueringWednesday.png)

![Filtered Query Result for Wednesday Addams](images/QueringWednesday2.png)

As expected, this returns the matching comment posted by Wednesday Addams within that specific partition.

---

## Step 5: Running Queries with AWS CLI

In this step, we will retrieve items directly from our DynamoDB tables using **AWS CLI** commands in CloudShell.

![CLI Get-Item Architecture](images/query-architecture-diagram6.png)

Return to **AWS CloudShell** and run the following `get-item` command:

![AWS CLI get-item Command](images/command.png)

```bash
aws dynamodb get-item \
  --table-name ContentCatalog \
  --key '{"Id":{"N":"201"}}'
```

### Command Breakdown

- `aws dynamodb get-item`: Retrieves a single item from a DynamoDB table.
- `--table-name ContentCatalog`: Targets the `ContentCatalog` table.
- `--key '{"Id":{"N":"201"}}'`: Specifies the primary key where `Id` is a Number (`"N"`) with value `"201"`.

![Output of get-item for Id 201](images/res.png)

### Using Consistent Reads, Projections, and Capacity Metrics

Next, run this `get-item` command with additional query parameters:

![AWS CLI get-item with Consistent Read and Projection](images/command2.png)

```bash
aws dynamodb get-item \
  --table-name ContentCatalog \
  --key '{"Id":{"N":"101"}}' \
  --consistent-read \
  --projection-expression "Title, ContentType, Services" \
  --return-consumed-capacity TOTAL
```

![Output of get-item for Non-Existent Id 101](images/res2.png)

### Extra Options Explained

- `--consistent-read`: Requests a **strongly consistent read**, guaranteeing DynamoDB returns the most up-to-date data (which consumes twice the RCU of an eventually consistent read).
- `--projection-expression`: Limits the response to only the specified attributes (`Title`, `ContentType`, `Services`).
- `--return-consumed-capacity TOTAL`: Displays how many Read Capacity Units (RCUs) the operation consumed.

Notice that no `"Item"` was returned in the output above because there is no item with `Id = 101` in `ContentCatalog`. Run the command again using a valid `Id` (`202`) and a default eventually consistent read:

![AWS CLI get-item for Valid Id 202](images/command3.png)

```bash
aws dynamodb get-item \
  --table-name ContentCatalog \
  --key '{"Id":{"N":"202"}}' \
  --projection-expression "Title, ContentType, Services" \
  --return-consumed-capacity TOTAL
```

![Output of get-item for Valid Id 202](images/res3.png)

Notice how the valid item (`"Title": "Don’t miss out!"`) is returned while consuming only `0.5` CapacityUnits.

---

## Step 6: Setting Up a Transaction

For our grand finale, let's handle related data across multiple tables:

- Each **Forum** contains multiple **Posts**.
- Each **Post** contains multiple **Comments**.

![DynamoDB Transaction Architecture](images/query-architecture-diagram7.png)

Inspect the **`Forum`** table in the console—each forum tracks a count of `Posts` and `Comments`:

![Forum Table Before Transaction](images/tableForum.png)

When a user posts a new comment in the `Comment` table, the database must also increment the `Comments` count in the corresponding `Forum` item. If one write succeeds and the other fails, our counts fall out of sync.

To guarantee atomicity, run this **`transact-write-items`** command in AWS CloudShell:

![AWS CLI transact-write-items Command](images/com.png)

```bash
aws dynamodb transact-write-items \
  --client-request-token TRANSACTION1 \
  --transact-items '[
    {
      "Put": {
        "TableName": "Comment",
        "Item": {
          "Id": {"S": "Events/Do a Project Together - NextWork Study Session"},
          "CommentDateTime": {"S": "2024-9-27T17:47:30Z"},
          "Comment": {"S": "Excited to attend!"},
          "PostedBy": {"S": "User Wednesday"}
        }
      }
    },
    {
      "Update": {
        "TableName": "Forum",
        "Key": {"Name": {"S": "Events"}},
        "UpdateExpression": "ADD Comments :inc",
        "ExpressionAttributeValues": {":inc": {"N": "1"}}
      }
    }
  ]'
```

### How DynamoDB Transactions Work

A **transaction** groups multiple operations into an all-or-nothing unit of work—if any operation fails, the entire transaction rolls back so no partial updates are applied:

1. **`Put` on `Comment`:** Inserts the new comment made by `User Wednesday` on the `Events/Do a Project Together - NextWork Study Session` post.
2. **`Update` on `Forum`:** Atomically increments (`ADD Comments :inc`) the `Comments` attribute by `1` for the `Events` forum.

### Verifying the Transaction Results

Check the **`Forum`** table in the DynamoDB Console—the `Comments` count for `Events` has updated to **`1`**:

![Forum Table Updated After Transaction](images/Screenshot_1.png)

You can also verify the `Events` forum item directly in CloudShell using `get-item`:

![AWS CLI get-item Command for Events Forum](images/Screenshot_2.png)

```bash
aws dynamodb get-item \
  --table-name Forum \
  --key '{"Name": {"S": "Events"}}'
```

![Transaction Verification Output in CloudShell](images/Screenshot_3.png)

Finally, check the **`Comment`** table in the DynamoDB Console to confirm the fifth item (`Events/Do a Project Together - NextWork Study Session` posted by `User Wednesday`) is stored:

![Comment Table Updated with New Comment](images/Screenshot_4.png)

---

## Conclusion

That wraps up **Database Project 2**! Through this project, I provisioned DynamoDB tables via the AWS CLI, bulk-loaded JSON datasets, executed composite key and projected queries across both the Console and CloudShell, and implemented ACID transactions to keep related tables synchronized.
