## Tadpole DB Hub에 포함될 Apache Hive의 기능정리

## Tadpole Hive 
1. Intuitive web interface (Safari, Chrome, IE, Firefox, Opera)
2. hive connection management
3. local/remote hive server connection manage
4. DDL(Data Definition Language) with hive
 - CREATE, ALTER, DROP Table ( external Table )
 - Automatically create hive database from sample local data file(CSV,TSV)
5. DML(Data manipulation Language) support for Hive tables
 - File upload to local hadoop cluster
 - Load data to hive table
 - basic DML(select, insert ..) support
6. Database View (Tree, Table, Text)
7. Query support
 - show Query planner
 - executing query from console
 - connection to hadoop M/R web
 - Download query result
 - query grammar check
8. basic Data analysis support
 - create line chart from result
 - create column chart from result
9. HDFS Support
 - HDFS connection manager
 - File Create, Read, Upload(not update), Delete from HDFS
 - Web Console to hive server
10. MapReduce job tracking

## Tadpole hive cloud.
1. hive connection management
 - EC2 hive job flow connection management
2. DDL(Data Definition Language) with hive
 - CREATE, ALTER, DROP Table ( external Table )
 - Automatically create hive database from Amazon s3 (CSV, TSV)
3. DML(Data manipulation Language) support for Hive tables
 - File upload to Amazon S3
 - Load data to hive table
 - Database View (Tree, Table, Text)
4. Query support
 - show Query panner from EMR hive job
 - executing query from console
 - connection to AWS EMR hive job flow's ec2
 - Download query result
 - query grammar check
5. HDFS Support
 - HDFS connection manager ( EC2 )
 - Bucket management
 - File Create, Read, Upload(not update), Delete from S3
6. Web Console to hive server
7. MapReduce job tracking over EMR