# Snowflake SQL and Stored Procedures Documentation 
 
## Table of Contents 
1. Snowflake SQL Overview(#snowflake-sql-overview) 
2. Supported SQL Features(#supported-sql-features) 
3. Unsupported SQL Features(#unsupported-sql-features) 
4. Data Types(#data-types) 
5. SQL Functions(#sql-functions) 
6. Stored Procedures(#stored-procedures) 
7. Best Practices(#best-practices) 
8. Performance Optimization(#performance-optimization) 
9. Security Best Practices(#security-best-practices) 
 
## Snowflake SQL Overview 
 
Snowflake uses ANSI SQL with extensions and some limitations. It's a cloud-native data warehouse that separates compute and storage, enabling elastic scaling and concurrent workloads. 
 
### Key Characteristics 
- **ACID Compliant**: Full ACID transaction support 
- **Multi-cluster Architecture**: Automatic scaling of compute resources 
- **Time Travel**: Query historical data up to 90 days 
- **Zero-copy Cloning**: Instant database/schema/table cloning 
- **Semi-structured Data**: Native JSON, AVRO, XML, Parquet support 
 
## Supported SQL Features 
 
### Core SQL Statements 
```sql 
-- Data Definition Language (DDL) 
CREATE DATABASE, SCHEMA, TABLE, VIEW, INDEX 
ALTER DATABASE, SCHEMA, TABLE, VIEW 
DROP DATABASE, SCHEMA, TABLE, VIEW 
TRUNCATE TABLE 
COMMENT ON 
 
-- Data Manipulation Language (DML) 
SELECT, INSERT, UPDATE, DELETE, MERGE 
WITH (Common Table Expressions) 
COPY INTO (Bulk loading) 
 
-- Data Control Language (DCL) 
GRANT, REVOKE 
CREATE ROLE, DROP ROLE 
CREATE USER, ALTER USER, DROP USER 
 
-- Transaction Control 
BEGIN, COMMIT, ROLLBACK 
SAVEPOINT, ROLLBACK TO SAVEPOINT 
``` 
 
### Advanced SQL Features 
```sql 
-- Window Functions 
ROW_NUMBER(), RANK(), DENSE_RANK() 
LAG(), LEAD(), FIRST_VALUE(), LAST_VALUE() 
SUM() OVER, COUNT() OVER, AVG() OVER 
 
-- Analytical Functions 
PIVOT, UNPIVOT 
QUALIFY clause 
SAMPLE clause 
CONNECT BY (Hierarchical queries) 
 
-- Set Operations 
UNION, UNION ALL 
INTERSECT, EXCEPT 
MINUS (Oracle compatibility) 
``` 
 
### Joins and Subqueries 
```sql 
-- All standard joins supported 
INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN 
CROSS JOIN, NATURAL JOIN 
LATERAL JOIN (for table functions) 
 
-- Subqueries 
Correlated and non-correlated subqueries 
EXISTS, NOT EXISTS 
IN, NOT IN, ANY, ALL 
``` 
 
### Semi-structured Data Support 
```sql 
-- JSON Functions 
PARSE_JSON(), TRY_PARSE_JSON() 
JSON_EXTRACT_PATH_TEXT() 
FLATTEN() - table function for arrays/objects 
GET(), GET_PATH() 
 
-- Variant Data Type 
CREATE TABLE json_table (data VARIANT); 
SELECT data:name::STRING FROM json_table; 
SELECT data['address']['city']::STRING FROM json_table; 
``` 
 
## Unsupported SQL Features 
 
### SQL Server/Oracle Specific Features 
```sql 
-- NOT SUPPORTED: 
BULK INSERT (use COPY INTO instead) 
SELECT INTO (use CREATE TABLE AS SELECT) 
OUTPUT clause in DML statements 
@@ROWCOUNT, @@ERROR system variables 
GOTO statements 
Labels and GOTO 
TRY...CATCH blocks (use exception handling in stored procedures) 
 
-- Cursors (limited support) 
-- Use SQL operations or stored procedures instead 
DECLARE CURSOR, OPEN, FETCH, CLOSE cursors in SQL 
``` 
 
### MySQL Specific Features 
```sql 
-- NOT SUPPORTED: 
LIMIT with OFFSET syntax (use LIMIT n OFFSET m) 
AUTO_INCREMENT (use IDENTITY or sequences) 
INSERT IGNORE (use INSERT ... ON CONFLICT) 
REPLACE INTO (use MERGE instead) 
Multiple table UPDATE/DELETE 
``` 
 
### PostgreSQL Specific Features 
```sql 
-- NOT SUPPORTED: 
RETURNING clause in INSERT/UPDATE/DELETE 
Array data types (use VARIANT for arrays) 
Custom aggregate functions 
Recursive CTEs with specific PostgreSQL syntax 
LATERAL subqueries (but LATERAL JOIN supported) 
``` 
 
### General Limitations 
```sql 
-- NOT SUPPORTED: 
User-defined functions (UDFs) - Limited JavaScript UDFs only 
Triggers 
Check constraints 
Foreign key constraints (syntax accepted but not enforced) 
Materialized views (use streams and tasks instead) 
Full-text search indexes 
Spatial/Geographic data types (limited GEOGRAPHY support) 
``` 
 
## Data Types 
 
### Numeric Data Types 
```sql 
-- Exact Numeric 
NUMBER(precision, scale)  -- Up to 38 digits precision 
DECIMAL, NUMERIC (aliases for NUMBER) 
INTEGER, INT, BIGINT, SMALLINT, TINYINT 
BYTEINT 
 
-- Approximate Numeric 
FLOAT, FLOAT4, FLOAT8 
DOUBLE, DOUBLE PRECISION 
REAL 
``` 
 
### String Data Types 
```sql 
-- Fixed Length 
CHAR(n), CHARACTER(n) 
 
-- Variable Length 
VARCHAR(n), STRING  -- Up to 16MB 
TEXT (alias for VARCHAR) 
 
-- Binary 
BINARY(n)           -- Fixed length binary 
VARBINARY(n)        -- Variable length binary up to 8MB 
``` 
 
### Date/Time Data Types 
```sql 
DATE                -- Date only 
TIME                -- Time without timezone 
TIMESTAMP_LTZ       -- With local timezone 
TIMESTAMP_NTZ       -- Without timezone (default) 
TIMESTAMP_TZ        -- With timezone 
``` 
 
### Semi-structured Data Types 
```sql 
VARIANT             -- JSON, AVRO, XML, Parquet 
OBJECT              -- JSON objects only 
ARRAY               -- JSON arrays only 
``` 
 
### Boolean and Other Types 
```sql 
BOOLEAN             -- TRUE, FALSE, NULL 
GEOGRAPHY           -- Geospatial data (limited support) 
``` 
 
## SQL Functions 
 
### String Functions 
```sql 
-- Supported 
CONCAT(), SUBSTR(), LENGTH(), TRIM() 
UPPER(), LOWER(), INITCAP() 
REPLACE(), TRANSLATE() 
SPLIT(), SPLIT_PART() 
REGEXP_REPLACE(), REGEXP_SUBSTR() 
LEFT(), RIGHT(), REVERSE() 
LTRIM(), RTRIM() 
CHARINDEX(), POSITION() 
``` 
 
### Numeric Functions 
```sql 
-- Mathematical 
ABS(), CEIL(), FLOOR(), ROUND() 
MOD(), POWER(), SQRT() 
SIN(), COS(), TAN(), ASIN(), ACOS(), ATAN() 
LOG(), LN(), EXP() 
SIGN(), TRUNC() 
 
-- Aggregate 
SUM(), AVG(), COUNT(), MIN(), MAX() 
STDDEV(), VARIANCE() 
MEDIAN(), PERCENTILE_CONT(), PERCENTILE_DISC() 
``` 
 
### Date/Time Functions 
```sql 
-- Current Date/Time 
CURRENT_DATE(), CURRENT_TIME(), CURRENT_TIMESTAMP() 
SYSDATE(), GETDATE() 
 
-- Date Manipulation 
DATEADD(), DATEDIFF() 
DATE_TRUNC(), DATE_PART() 
EXTRACT() 
TO_DATE(), TO_TIME(), TO_TIMESTAMP() 
 
-- Formatting 
TO_CHAR(), TO_VARCHAR() 
``` 
 
### Conditional Functions 
```sql 
CASE WHEN ... THEN ... ELSE ... END 
IFF(condition, true_value, false_value) 
IFNULL(), NVL(), COALESCE() 
NULLIF() 
GREATEST(), LEAST() 
``` 
 
### Conversion Functions 
```sql 
CAST(expression AS data_type) 
expression::data_type 
TO_NUMBER(), TO_DECIMAL() 
TO_BOOLEAN() 
TRY_CAST(), TRY_TO_NUMBER() 
``` 
 
## Stored Procedures 
 
### Basic Stored Procedure Syntax 
```sql 
CREATE OR REPLACE PROCEDURE procedure_name(parameter_list) 
RETURNS data_type 
LANGUAGE SQL 
AS 
$$ 
DECLARE 
    variable_declarations; 
BEGIN 
    procedure_body; 
    RETURN result; 
END; 
$$; 
``` 
 
### Supported Languages 
```sql 
-- SQL Stored Procedures 
LANGUAGE SQL 
 
-- JavaScript Stored Procedures 
LANGUAGE JAVASCRIPT 
 
-- Python Stored Procedures (Snowpark) 
LANGUAGE PYTHON 
``` 
 
### SQL Stored Procedure Features 
```sql 
-- Variable Declaration 
DECLARE 
    var1 INTEGER; 
    var2 STRING DEFAULT 'default_value'; 
    var3 DATE := CURRENT_DATE(); 
 
-- Control Flow 
IF condition THEN 
    statements; 
ELSEIF condition THEN 
    statements; 
ELSE 
    statements; 
END IF; 
 
-- Loops 
FOR variable IN cursor LOOP 
    statements; 
END FOR; 
 
WHILE condition DO 
    statements; 
END WHILE; 
 
-- Exception Handling 
DECLARE 
    exception_variable EXCEPTION; 
BEGIN 
    statements; 
EXCEPTION 
    WHEN exception_variable THEN 
        error_handling; 
END; 
``` 
 
### Cursors in Stored Procedures 
```sql 
CREATE OR REPLACE PROCEDURE cursor_example() 
RETURNS VARCHAR 
LANGUAGE SQL 
AS 
$$ 
DECLARE 
    cur CURSOR FOR SELECT column1, column2 FROM table1; 
    rec RECORD; 
BEGIN 
    OPEN cur; 
    FOR rec IN cur DO 
        -- Process each row 
        INSERT INTO result_table VALUES (rec.column1, rec.column2); 
    END FOR; 
    CLOSE cur; 
    RETURN 'Success'; 
END; 
$$; 
``` 
 
### JavaScript Stored Procedures 
```javascript 
CREATE OR REPLACE PROCEDURE js_procedure(param1 FLOAT) 
RETURNS FLOAT 
LANGUAGE JAVASCRIPT 
AS 
$$ 
    var result = PARAM1 * 2; 
    var sql_command = "INSERT INTO table1 VALUES (" + result + ")"; 
    var stmt = snowflake.createStatement({sqlText: sql_command}); 
    stmt.execute(); 
    return result; 
$$; 
``` 
 
### Python Stored Procedures (Snowpark) 
```python 
CREATE OR REPLACE PROCEDURE python_procedure(session) 
RETURNS STRING 
LANGUAGE PYTHON 
RUNTIME_VERSION = '3.8' 
PACKAGES = ('snowflake-snowpark-python') 
HANDLER = 'main' 
AS 
$$ 
def main(session): 
    df = session.table("source_table") 
    result = df.count() 
    return f"Row count: {result}" 
$$; 
``` 
 
## Best Practices 
 
### SQL Query Best Practices 
 
#### 1. Use Appropriate Data Types 
```sql 
-- Good: Use specific data types 
CREATE TABLE customer ( 
    id INTEGER, 
    name VARCHAR(100), 
    email VARCHAR(255), 
    created_date DATE 
); 
 
-- Avoid: Using generic types unnecessarily 
CREATE TABLE customer ( 
    id VARCHAR,  -- Should be INTEGER 
    name VARCHAR,  -- Should specify length 
    email VARCHAR, 
    created_date TIMESTAMP  -- Should be DATE if time not needed 
); 
``` 
 
#### 2. Optimize WHERE Clauses 
```sql 
-- Good: Put most selective conditions first 
SELECT * FROM large_table  
WHERE status = 'ACTIVE'  
  AND category_id = 100 
  AND created_date > '2023-01-01'; 
 
-- Good: Use clustering keys in WHERE clauses 
SELECT * FROM clustered_table  
WHERE cluster_key_column = 'value'; 
``` 
 
#### 3. Use JOINs Efficiently 
```sql 
-- Good: Use appropriate JOIN types 
SELECT c.name, o.order_date 
FROM customers c 
INNER JOIN orders o ON c.id = o.customer_id 
WHERE o.order_date >= '2023-01-01'; 
 
-- Avoid: Cartesian products 
SELECT c.name, o.order_date 
FROM customers c, orders o 
WHERE c.id = o.customer_id;  -- Use explicit JOIN instead 
``` 
 
#### 4. Leverage Window Functions 
```sql 
-- Good: Use window functions for analytical queries 
SELECT  
    employee_id, 
    salary, 
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) as rank 
FROM employees; 
 
-- Instead of correlated subqueries when possible 
``` 
 
#### 5. Use LIMIT for Development 
```sql 
-- Good: Use LIMIT during development 
SELECT * FROM large_table  
WHERE complex_condition 
LIMIT 100; 
 
-- Add ORDER BY for consistent results 
SELECT * FROM table1  
ORDER BY id  
LIMIT 100; 
``` 
 
### Table Design Best Practices 
 
#### 1. Choose Appropriate Table Types 
```sql 
-- Permanent tables for long-term data 
CREATE TABLE permanent_table ( 
    id INTEGER, 
    data VARCHAR(100) 
); 
 
-- Temporary tables for session-specific data 
CREATE TEMPORARY TABLE temp_processing ( 
    id INTEGER, 
    temp_data VARCHAR(100) 
); 
 
-- Transient tables for intermediate results 
CREATE TRANSIENT TABLE staging_data ( 
    id INTEGER, 
    processed_data VARCHAR(100) 
); 
``` 
 
#### 2. Implement Clustering 
```sql 
-- Cluster large tables on frequently filtered columns 
CREATE TABLE large_fact_table ( 
    date_key DATE, 
    customer_id INTEGER, 
    product_id INTEGER, 
    amount DECIMAL(10,2) 
)  
CLUSTER BY (date_key, customer_id); 
 
-- Monitor clustering effectiveness 
SELECT SYSTEM$CLUSTERING_INFORMATION('table_name', '(date_key, customer_id)'); 
``` 
 
#### 3. Use Appropriate Compression 
```sql 
-- Snowflake automatically compresses data, but you can optimize: 
-- Store similar data together 
-- Use appropriate data types 
-- Consider column ordering for better compression 
``` 
 
### Performance Best Practices 
 
#### 1. Warehouse Sizing 
```sql 
-- Right-size warehouses based on workload 
CREATE WAREHOUSE small_wh WITH  
    WAREHOUSE_SIZE = 'SMALL' 
    AUTO_SUSPEND = 60 
    AUTO_RESUME = TRUE; 
 
CREATE WAREHOUSE large_wh WITH  
    WAREHOUSE_SIZE = 'LARGE' 
    AUTO_SUSPEND = 60 
    AUTO_RESUME = TRUE; 
``` 
 
#### 2. Use Result Caching 
```sql 
-- Enable result caching (enabled by default) 
ALTER SESSION SET USE_CACHED_RESULT = TRUE; 
 
-- Identical queries will use cached results for 24 hours 
``` 
 
#### 3. Optimize Data Loading 
```sql 
-- Use COPY INTO for bulk loading 
COPY INTO target_table 
FROM @stage_name/file.csv 
FILE_FORMAT = (TYPE = 'CSV' FIELD_DELIMITER = ',' SKIP_HEADER = 1); 
 
-- Use multi-table INSERT for complex ETL 
INSERT ALL 
    INTO table1 (col1, col2) VALUES (col1, col2) 
    INTO table2 (col1, col3) VALUES (col1, col3) 
    WHEN col4 = 'A' THEN INTO table3 (col1, col4) VALUES (col1, col4) 
SELECT col1, col2, col3, col4 FROM source_table; 
``` 
 
### Stored Procedure Best Practices 
 
#### 1. Error Handling 
```sql 
CREATE OR REPLACE PROCEDURE safe_procedure(param1 INTEGER) 
RETURNS VARCHAR 
LANGUAGE SQL 
AS 
$$ 
DECLARE 
    result VARCHAR DEFAULT ''; 
    error_msg VARCHAR; 
BEGIN 
    -- Validate input parameters 
    IF param1 IS NULL OR param1 <= 0 THEN 
        RETURN 'ERROR: Invalid parameter value'; 
    END IF; 
     
    -- Main logic with exception handling 
    BEGIN 
        INSERT INTO target_table SELECT * FROM source_table WHERE id = param1; 
        result := 'Success: ' || SQL%ROWCOUNT || ' rows processed'; 
    EXCEPTION 
        WHEN OTHER THEN 
            error_msg := SQLERRM; 
            RETURN 'ERROR: ' || error_msg; 
    END; 
     
    RETURN result; 
END; 
$$; 
``` 
 
#### 2. Use Parameters and Variables 
```sql 
CREATE OR REPLACE PROCEDURE parameterized_proc( 
    p_start_date DATE, 
    p_end_date DATE, 
    p_batch_size INTEGER DEFAULT 1000 
) 
RETURNS VARCHAR 
LANGUAGE SQL 
AS 
$$ 
DECLARE 
    v_processed_count INTEGER DEFAULT 0; 
    v_batch_count INTEGER DEFAULT 0; 
    v_sql VARCHAR; 
BEGIN 
    -- Use parameters in dynamic SQL 
    v_sql := 'DELETE FROM staging_table WHERE process_date BETWEEN '''  
             || p_start_date || ''' AND ''' || p_end_date || ''''; 
    EXECUTE IMMEDIATE v_sql; 
     
    -- Use variables for calculations 
    v_processed_count := SQL%ROWCOUNT; 
    v_batch_count := CEIL(v_processed_count / p_batch_size); 
     
    RETURN 'Processed ' || v_processed_count || ' rows in ' || v_batch_count || ' batches'; 
END; 
$$; 
``` 
 
#### 3. Modular Design 
```sql 
-- Create utility procedures for common tasks 
CREATE OR REPLACE PROCEDURE log_message(p_message VARCHAR) 
RETURNS VARCHAR 
LANGUAGE SQL 
AS 
$$ 
BEGIN 
    INSERT INTO process_log (log_time, message)  
    VALUES (CURRENT_TIMESTAMP, p_message); 
    RETURN 'Logged: ' || p_message; 
END; 
$$; 
 
-- Use utility procedures in main procedures 
CREATE OR REPLACE PROCEDURE main_process() 
RETURNS VARCHAR 
LANGUAGE SQL 
AS 
$$ 
DECLARE 
    v_result VARCHAR; 
BEGIN 
    CALL log_message('Starting main process'); 
     
    -- Main processing logic here 
    INSERT INTO target_table SELECT * FROM source_table WHERE status = 'NEW'; 
     
    v_result := 'Processed ' || SQL%ROWCOUNT || ' rows'; 
    CALL log_message(v_result); 
     
    RETURN v_result; 
END; 
$$; 
``` 
 
## Performance Optimization 
 
### Query Optimization Techniques 
 
#### 1. Use Query Profiler 
```sql 
-- Enable query profiling 
ALTER SESSION SET QUERY_TAG = 'performance_analysis'; 
 
-- Analyze query performance 
SELECT * FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY()) 
WHERE query_tag = 'performance_analysis' 
ORDER BY start_time DESC; 
``` 
 
#### 2. Optimize JOIN Operations 
```sql 
-- Good: Filter before joining 
WITH filtered_orders AS ( 
    SELECT customer_id, order_date, amount 
    FROM orders  
    WHERE order_date >= '2023-01-01' 
) 
SELECT c.name, fo.order_date, fo.amount 
FROM customers c 
INNER JOIN filtered_orders fo ON c.id = fo.customer_id; 
 
-- Use appropriate JOIN order (smaller table first when possible) 
``` 
 
#### 3. Use Clustering and Partitioning 
```sql 
-- Monitor clustering effectiveness 
SELECT SYSTEM$CLUSTERING_INFORMATION('large_table', '(date_column)'); 
 
-- Re-cluster if needed 
ALTER TABLE large_table CLUSTER BY (date_column, status); 
``` 
 
### Data Loading Optimization 
 
#### 1. Bulk Loading Best Practices 
```sql 
-- Use appropriate file formats 
-- Parquet and ORC are most efficient 
COPY INTO target_table 
FROM @my_stage/data.parquet 
FILE_FORMAT = (TYPE = 'PARQUET'); 
 
-- Use parallel loading 
COPY INTO target_table 
FROM @my_stage 
PATTERN = '.*\.csv' 
FILE_FORMAT = my_csv_format; 
``` 
 
#### 2. Incremental Loading 
```sql 
-- Use streams for change data capture 
CREATE STREAM order_stream ON TABLE orders; 
 
-- Process incremental changes 
INSERT INTO orders_history  
SELECT *, CURRENT_TIMESTAMP as processed_time 
FROM order_stream  
WHERE METADATA$ACTION = 'INSERT'; 
``` 
 
## Security Best Practices 
 
### Access Control 
```sql 
-- Create roles with least privilege 
CREATE ROLE data_analyst; 
CREATE ROLE data_engineer; 
CREATE ROLE admin_role; 
 
-- Grant specific permissions 
GRANT SELECT ON DATABASE analytics TO ROLE data_analyst; 
GRANT INSERT, UPDATE, DELETE ON SCHEMA staging TO ROLE data_engineer; 
 
-- Use role hierarchy 
GRANT ROLE data_analyst TO ROLE data_engineer; 
``` 
 
### Data Protection 
```sql 
-- Use masking policies for sensitive data 
CREATE MASKING POLICY ssn_mask AS (val STRING)  
RETURNS STRING -> 
CASE  
    WHEN CURRENT_ROLE() IN ('ADMIN_ROLE') THEN val 
    ELSE 'XXX-XX-' || RIGHT(val, 4) 
END; 
 
-- Apply masking policy 
ALTER TABLE customers MODIFY COLUMN ssn  
SET MASKING POLICY ssn_mask; 
``` 
 
### Row-Level Security 
```sql 
-- Create row access policy 
CREATE ROW ACCESS POLICY customer_policy AS (customer_region STRING)  
RETURNS BOOLEAN -> 
    CURRENT_ROLE() = 'ADMIN_ROLE'  
    OR CURRENT_USER() = 'MANAGER' 
    OR customer_region = CURRENT_REGION(); 
 
-- Apply row access policy 
ALTER TABLE customers ADD ROW ACCESS POLICY customer_policy ON (region); 
``` 
 
### Monitoring and Auditing 
```sql 
-- Monitor query activity 
SELECT  
    user_name, 
    role_name, 
    query_text, 
    start_time, 
    end_time, 
    total_elapsed_time 
FROM snowflake.account_usage.query_history 
WHERE start_time >= DATEADD(day, -1, CURRENT_TIMESTAMP) 
ORDER BY start_time DESC; 
 
-- Monitor login activity 
SELECT  
    user_name, 
    client_ip, 
    login_time, 
    first_authentication_factor, 
    second_authentication_factor 
FROM snowflake.account_usage.login_history 
WHERE login_time >= DATEADD(day, -7, CURRENT_TIMESTAMP) 
ORDER BY login_time DESC; 
``` 
 
### Best Practices Summary 
 
1. **Query Design**: Use appropriate JOINs, WHERE clauses, and data types 
2. **Table Design**: Implement clustering, choose appropriate table types 
3. **Performance**: Right-size warehouses, use result caching, optimize data loading 
4. **Stored Procedures**: Implement error handling, use parameters, modular design 
5. **Security**: Apply least privilege, use masking policies, implement monitoring 
6. **Maintenance**: Regular clustering maintenance, monitor query performance, clean up unused objects 
 
This documentation provides a comprehensive overview of Snowflake SQL capabilities, limitations, and best practices. Always refer to the official Snowflake documentation for the most up-to-date information and specific version features. 