### Hive vs SQL
|**SQL**|**Hive**|
|:-------|:--------|
|ETL (Extract Transform Load)|ELT(Extract Load Transform)|
|Schema enforced on Write | Schema enforced on Read|
|No serialized data support | Good serialized data support |
|Good for small data |Good for large data|
|SQL Supports Structured | Supports structured and semi-structured|

```
1. Serialization and deserialization formats are known as SerDes. Hive allows the framework to read and write data in certain format. These formats parse the structured or unstructured data bytes stored in HDFS in accordance with the schema definition of Hive tables. Hive provides a set of built-in SerDes and also allows the user to create custom SerDes based on their data definition. These are as follows:
* LazySimpleSerDe (Hive default SerDes format)
* RegexSerDe
* AvroSerDe
* OrcSerDe
* ParquetHiveSerDe
* JSONSerDe
* CSVSerDe
```
### What is the Hive default metastore?
Hive has default db - Derby database to store the metadata, which is the central repository of Apache Hive metadata. It stores metadata for Hive tables (like their schema and location) and partitions in a relational database. It also provides client access to this information with the help of metastore service API
### Why Hive does not store metadata information in hdfs?
Hive stores metadata information in the metastore using RDBMS instead of HDFS. The main reason for choosing RDBMS is to achieve low latency because HDFS read/write operations are time consuming processes.
### What are the default types of tables in Hive?
Hive supports two types of tables:
1. Managed table - When table dropped, backend directory associated with the table is deleted as well. Use if for staging purpose.
2. External Table - When table dropped, backend directory associated with the table would still exist. Use it for target system
### How do you load data in Hive?
* `LOAD DATA LOCAL INPATH '/home/cloudera/datasets/customers.csv' into table customers; # Local file path`
* `LOAD DATA INPATH '/user/cloudera/datasets/customers.csv' into table customers; # HDFS path`
### How do you skip header rows from a table in Hive?
```
CREATE EXTERNAL TABLE employee (
name STRING,
job STRING,
dob STRING,
id INT,
salary INT)
ROW FORMAT DELIMITED FIELDS TERMINATED By '_' STORED AS TEXTFILE
LOCATION '/user/data'
TBLPROPERTIES("skip.header.ine.count"="2");
```
### What is the difference between Sort By and Order By?
We should use `sort by` instead of 'order by' when we have to sort huge datasets because `sort by` clause sorts the data using mulitple reducers whereas order by sorts all of the data together using a single reduce. Therefore using `order by` against large volume of inputs will take lot of time to execute..
### Why do we perform partitioning in Hive?
In a Hive table, partitioning provides granularity. Hence, by scanning only relevant partitioned data instead of the whole dataset it reduces the query latency.
### What are the different types of partitions available in Hive?
We have two types of partitions - **Static Partition and Dynamic Partition**. 

Static load partition: in this partition, we provide the partition name to which the data must be loaded, and we are manually providing the partition:
```
CREATE EXTERNAL TABLE partitioned_table(
 state varchar(255),
 capital varchar(255),
 language varchar(255)
)
partitioned by (country varchar(100))
row format delimited fields terminated by ','
stored as textfile
location '/user/cloudera/partitioned_dir'
load data local inpath '/home/cloudera/country/India' into table partitioned_table
partition(country='IND');
load data local inpath '/home/cloudera/country/America' into table partitioned_table
partition(country='US');
```
