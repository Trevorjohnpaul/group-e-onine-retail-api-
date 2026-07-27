# BCS 4103 Advanced Database Systems Project

# Optimizing PostgreSQL Database for Oracle Cloud (OCI) using Node.js

This is a project for BCS 4103 Advanced Database Systems where the system was designed, implemented and optimized using web-based PostgreSQL database with a Node.js back end application. It is developed in Node.js and Express.js to build a RESTful API that implements Create, Read, Update, and Delete (CRUD) operations on the data retrieved from UCI Machine Learning Repository. PostgreSQL is the key relational database used and it is deployed on Oracle Cloud Infrastructure (OCI), so that the data is accessed securely, reliably and is scalable.

The project involves designing an efficient database schema by implementing proper normalization, indexing, and optimized relationships to facilitate high-performance query operations. More than 10,000 records are inserted into the database to create a realistic workload and performance environment. The reason for using PostgreSQL connection pooling is to have a better communication between a database and the server, reduce connection overhead and get faster response times for concurrent requests.

Stored procedures are used to optimize and improve the performance of a database; triggers are created to run repetitive tasks and to implement business rules that ensure the consistency and integrity of data. Query optimization techniques are tested with the EXPLAIN ANALYZE command of PostgreSQL to see the difference in execution plan before and after optimization, and the result is an improvement that can be measured.

The RESTful API provides access to all records, a single record by ID, insertion, updating, and deletion. These endpoints are well documented and tested with the help of postman tool that will give developers a clear interface as well as test the functionality of API. Database security is also taken into account with this project, as secure environment variable management, parameterized SQL queries to avoid SQL injection and role-based access (where applicable) are implemented.

In summary, this project showcases the practical application of database design, deployment on cloud platforms, development of backend APIs, optimization of database queries, transaction management, and database security in a contemporary application structure. It is scalable, maintainable and demonstrates best practices in integrating PostgreSQL with the Node.js application on Oracle Cloud Infrastructure.

## Group Members

- Trevor Johnpaul
- Benita Kigen
- Lewis Mombo
- Nicholas Mutai
- Moreka Widen
