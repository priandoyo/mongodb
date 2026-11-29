# MongoDB: Experiment with NoSQL

A beginner-friendly, hands-on experiment with **MongoDB Atlas and Python**, using a synthetic banking graduate-recruitment dataset.

This workshop explores what makes MongoDB different from traditional relational databases: flexible document structures, arrays, optional fields, and dynamic updates.

**Notebook:** [mongodb.ipynb](mongodb.ipynb)  
**Repository:** https://github.com/priandoyo/mongodb

---

## 1. Workshop Overview

| Item | Description |
|---|---|
| Workshop | Experiment with MongoDB |
| Level | Beginner |
| Duration | 30–45 minutes |
| Database | MongoDB Atlas |
| Programming Language | Python |
| Python Library | PyMongo |
| Analysis Library | Pandas |
| Case Study | Banking Graduate Recruitment |
| Dataset | 12 synthetic candidates |

### Learning Objectives

By completing this experiment, participants will learn how to:

1. Connect Python to MongoDB Atlas.
2. Create a database and collection.
3. Insert JSON-like candidate documents.
4. Understand MongoDB's flexible document structure.
5. Query values inside arrays.
6. Find documents containing optional fields.
7. Add new attributes dynamically.
8. Display MongoDB documents using Pandas.

---

## 2. Understanding MongoDB: NoSQL vs RDBMS

MongoDB is a **NoSQL document database**. Unlike traditional relational databases, which primarily organize information into tables consisting of rows and columns, MongoDB stores data as BSON documents inside collections.

### Traditional relational database

A conventional employee or candidate table might look like this:

| Name | Age | University | Major | GPA |
|---|---:|---|---|---:|
| Andi | 23 | UGM | Computer Science | 3.85 |
| Budi | 24 | ITB | Informatics | 3.70 |

### MongoDB document

The same candidate can be represented as:

```json
{
  "name": "Andi",
  "age": 23,
  "university": "UGM",
  "major": "Computer Science",
  "gpa": 3.85,
  "skills": ["Python", "SQL", "AI"],
  "certifications": ["AWS"]
}
```

Another candidate can have a different structure:

```json
{
  "name": "Citra",
  "age": 22,
  "university": "UI",
  "major": "Accounting",
  "gpa": 3.90,
  "internship": "Bank Indonesia"
}
```

Both documents can be stored in the same MongoDB collection, even though they contain different fields.

**Key concept:** MongoDB provides a flexible document model. Not every document needs to have exactly the same structure.

Note that MySQL and PostgreSQL also support JSON data types. The difference is that MongoDB uses documents as its primary data model, making nested structures, arrays, and varying fields natural to work with.

---

## 3. Prerequisites

Before starting, prepare:

- A Google account for Google Colab.
- A MongoDB Atlas account.
- An Atlas cluster.
- A MongoDB database user and password.
- A MongoDB Atlas connection string.

### 3.1 Configure MongoDB Atlas

1. Open [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Select your project and cluster.
3. Navigate to **Security → Database Access**.
4. Create or verify your database user.
5. Navigate to **Security → Network Access**.
6. Add an IP access rule that permits your Google Colab environment to connect.

For a temporary workshop, `0.0.0.0/0` can be used to allow connections from any IP address. However, this is less secure. Use a strong database password and remove the broad access rule after the workshop.

### 3.2 Get the MongoDB connection string

1. Open your cluster in MongoDB Atlas.
2. Click **Connect**.
3. Select **Drivers**.
4. Choose **Python**.
5. Copy the connection string.

It should look similar to:

```text
mongodb+srv://<username>:<password>@<cluster-hostname>/
```

Replace the username and password placeholders with your database credentials.

**Security:** Never publish your actual MongoDB URI, password, or credentials on GitHub.

---

## 4. Open Google Colab

Open the notebook:

[Open mongodb.ipynb](https://github.com/priandoyo/mongodb/blob/main/mongodb.ipynb)

To run it:

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Open notebook**.
3. Choose the **GitHub** tab.
4. Enter `priandoyo/mongodb`.
5. Select `mongodb.ipynb`.
6. Run the notebook cells sequentially.

---

## 5. Step-by-Step Experiments

### Step 1 — Install Python libraries

Install the required Python packages.

```python
!pip install -q --upgrade pymongo dnspython certifi
```

Libraries:

- **PyMongo:** Python driver for MongoDB.
- **dnspython:** Supports DNS SRV lookups for MongoDB Atlas connections.
- **certifi:** Provides trusted CA certificates for TLS verification.

### Step 2 — Connect to MongoDB Atlas

```python
from pymongo import MongoClient
from getpass import getpass
import certifi

MONGO_URI = getpass("MongoDB Atlas URI: ")

client = MongoClient(
    MONGO_URI,
    tls=True,
    tlsCAFile=certifi.where(),
    serverSelectionTimeoutMS=20000
)

result = client.admin.command("ping")

print("MongoDB connection successful!")
print(result)
```

Expected output:

```text
MongoDB connection successful!
{'ok': 1.0}
```

The `ping` command confirms that Python can communicate with your MongoDB deployment.

### Step 3 — Create database and collection

```python
db = client["recruitment_demo"]

employees = db["candidates"]

employees.delete_many({})
```

This creates or selects:

- Database: `recruitment_demo`
- Collection: `candidates`

MongoDB automatically creates the database and collection when data is first inserted.

**Note:** `delete_many({})` removes all existing documents from this collection. Use a dedicated workshop collection.

### Step 4 — Create the candidate dataset

The workshop uses 12 synthetic banking recruitment candidates.

Each candidate has five basic attributes:

- Name
- Age
- University
- Major
- GPA

Some candidates have additional attributes:

- Skills
- Certifications
- Internship experience
- Languages

Example:

```python
candidates = [

    {
        "name": "Andi",
        "age": 23,
        "university": "UGM",
        "major": "Computer Science",
        "gpa": 3.85,
        "skills": ["Python", "SQL", "AI"],
        "certifications": ["AWS"]
    },

    {
        "name": "Budi",
        "age": 24,
        "university": "ITB",
        "major": "Informatics",
        "gpa": 3.70,
        "skills": ["Java", "Python"]
    },

    {
        "name": "Citra",
        "age": 22,
        "university": "UI",
        "major": "Accounting",
        "gpa": 3.90,
        "internship": "Bank Indonesia"
    }
]
```

The actual notebook contains all 12 candidate records.

Notice that:

- Andi has skills and certifications.
- Budi has skills but no certifications.
- Citra has internship experience.
- Other candidates have different combinations of attributes.

This variation is intentional.

Insert the dataset:

```python
employees.insert_many(candidates)

print("Inserted:", employees.count_documents({}))
```

Expected output:

```text
Inserted: 12
```

### Step 5 — Inspect a MongoDB document

Retrieve one candidate:

```python
from pprint import pprint

pprint(employees.find_one())
```

This displays the complete document, including arrays and optional fields.

Unlike a conventional relational table, MongoDB documents can contain different attributes.

### Step 6 — Display data using Pandas

MongoDB can also work with Python's data analytics ecosystem.

```python
import pandas as pd

df = pd.DataFrame(
    list(employees.find({}, {"_id": 0}))
)

display(df)
```

This converts MongoDB documents into a Pandas DataFrame.

Because candidates have different attributes, some cells will contain `NaN`. This is expected because some documents do not contain those fields.

---

## 6. MongoDB Query Experiments

Now let's demonstrate some interesting MongoDB features.

### Experiment 1 — Query values inside arrays

Find candidates who have Python skills.

```python
list(employees.find({
    "skills": "Python"
}, {
    "_id": 0,
    "name": 1,
    "skills": 1
}))
```

MongoDB can directly search for an individual value inside an array.

There is no need to create a separate skills table just to demonstrate this basic query.

### Experiment 2 — Find documents with optional fields

Find candidates who have certifications.

```python
list(employees.find({
    "certifications": {"$exists": True}
}, {
    "_id": 0,
    "name": 1,
    "certifications": 1
}))
```

The `$exists` operator checks whether a particular field is present.

Not every candidate has a certification field, but MongoDB can still query those that do.

---

## 7. Additional Exercises

Try the following queries independently.

### Exercise 1 — Find candidates with GPA above 3.80

```python
list(employees.find(
    {"gpa": {"$gt": 3.80}},
    {
        "_id": 0,
        "name": 1,
        "university": 1,
        "gpa": 1
    }
))
```

### Exercise 2 — Find candidates from ITB

```python
list(employees.find(
    {"university": "ITB"},
    {
        "_id": 0,
        "name": 1,
        "major": 1,
        "gpa": 1
    }
))
```

### Exercise 3 — Find candidates with internship experience

```python
list(employees.find(
    {"internship": {"$exists": True}},
    {
        "_id": 0,
        "name": 1,
        "internship": 1
    }
))
```

### Exercise 4 — Add a new field dynamically

Imagine the bank introduces an AI assessment score.

Add a new field to Andi's document:

```python
employees.update_one(
    {"name": "Andi"},
    {
        "$set": {
            "ai_score": 92
        }
    }
)
```

Now find candidates with an AI assessment score:

```python
list(employees.find(
    {"ai_score": {"$exists": True}},
    {
        "_id": 0,
        "name": 1,
        "ai_score": 1
    }
))
```

No collection-wide table schema change is required.

### Exercise 5 — Combine multiple conditions

Find candidates from UGM with GPA of at least 3.80.

```python
list(employees.find(
    {
        "university": "UGM",
        "gpa": {"$gte": 3.80}
    },
    {
        "_id": 0,
        "name": 1,
        "university": 1,
        "gpa": 1
    }
))
```

---

## 8. What Makes MongoDB Different?

| Feature | Traditional relational model | MongoDB |
|---|---|---|
| Primary structure | Tables, rows, columns | Collections, documents |
| Document fields | Usually defined by table schema | Can vary between documents |
| Nested objects | Related tables or JSON columns | Native embedded documents |
| Arrays | Related tables or JSON | Native arrays |
| Optional attributes | Nullable columns or separate structures | Fields can simply be absent |
| Query language | SQL | MongoDB Query Language |

The important lesson is not that MySQL cannot store flexible data. MySQL also supports JSON columns, and relational databases can model arrays using related tables.

The difference is that MongoDB makes documents, nested structures, arrays, and flexible fields its primary data model.

### Key concepts demonstrated

1. **Document:** A BSON record containing fields and values.
2. **Collection:** A group of documents.
3. **Flexible schema:** Documents in the same collection can have different fields.
4. **Array:** A field can contain multiple values, such as skills and certifications.
5. **Query:** Search documents using fields, arrays, and field existence.
6. **Dynamic update:** Add new attributes using `$set`.

---

## 9. Suggested Workshop Schedule

| Time | Activity |
|---|---|
| 5 minutes | Introduction to NoSQL and MongoDB |
| 5 minutes | Connect Google Colab to MongoDB Atlas |
| 10 minutes | Insert 12 candidate documents |
| 5 minutes | Inspect documents and display with Pandas |
| 10 minutes | Experiment with array and optional-field queries |
| 5–10 minutes | Add a new field and complete exercises |

**Total duration: approximately 40–45 minutes.**

---

## 10. Project Structure

```text
mongodb/
├── README.md
└── mongodb.ipynb
```

- `README.md` — Workshop overview, setup instructions, explanations, and exercises.
- `mongodb.ipynb` — Executable Google Colab / Jupyter Notebook containing the Python experiments.

---

## 11. Security Notes

- Never commit MongoDB Atlas credentials or connection strings to GitHub.
- Use `getpass()` to enter the connection string interactively.
- Use a dedicated database and collection for experiments.
- Avoid using production or confidential candidate data.
- Restrict the Atlas IP access list to trusted source IPs.
- Remove broad temporary rules such as `0.0.0.0/0` after the workshop.
- Use appropriately scoped database users rather than administrator credentials for routine applications.

---

## 12. References

- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [MongoDB Query Documents](https://www.mongodb.com/docs/manual/tutorial/query-documents/)
- [MongoDB BSON Types](https://www.mongodb.com/docs/manual/reference/bson-types/)
- [PyMongo Documentation](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/)
- [Google Colab](https://colab.research.google.com/)

---

**Experiment with MongoDB** — A practical introduction to NoSQL document databases using Python and a synthetic banking recruitment dataset.
