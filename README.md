# retail-banking-analytics-platform
An end-to-end retail banking analytics platform using PostgreSQL, Docker and dbt to deliver reliable, tested and reusable analytical datasets.

## Getting Started

### Prerequisites

- Git
- Docker Desktop with Docker Compose

### 1. Clone the repository

```bash
git clone <https://github.com/AkosuaKissiedu/retail-banking-analytics-platform>
cd retail-banking-analytics-platform
```

### 2. Start the environment

Ensure Docker Desktop is running, then execute:

```bash
docker compose up -d
```

This starts PostgreSQL and CloudBeaver and configures
the database connection automatically.

### 3. Access the database

Open http://localhost:8978 in your browser.

Log in to CloudBeaver using the default demo credentials:

- Username: adminanalytics
- Password: demopassword

Select the preconfigured Retail Banking database connection.

### 4. Verify connectivity

Execute the following SQL query:

```sql
SELECT current_user, current_database();
```

The expected results are `default_user` and `retail_bank`.

### 5. Stop the environment

To stop the containers while retaining their state:

```bash
docker compose stop
```

To remove the containers:

```bash
docker compose down
```

To completely reset the environment and remove its
Compose-managed volumes:

```bash
docker compose down -v
```

**Warning:** This last command deletes stored database data.

## Entity relationship diagram

This diagram shows how the banking tables relate to each other and whether each relationship is one-to-one or one-to-many.

![Retail bank ERD](<docs/data_model/Retail bank ERD.drawio.svg>)

## Data Dictionary

[View the data dictionary](docs/data_model/data_dictionary.md)
