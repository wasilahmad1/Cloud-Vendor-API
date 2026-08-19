# VendorHub
## Enterprise Vendor Management System
A small web service that keeps details about cloud vendors (for example: AWS, Azure, GCP, or any service provider).
It stores their ID, name, address, phone number in a database (MySQL) and allows anyone to interact with it using REST APIs.

**Controller Layer**
This is the entry gate of your project.

It listens to requests coming from outside (like a browser, Postman, or frontend app).

**Example**: If someone wants vendor details with ID 123, they send GET /vendors/123 → the controller receives it.

It does not decide what to do itself, but passes the request to the Service layer.

**Service (Business) Layer**
This is the brain of your application.

It contains the business logic: rules, validations, conditions.

Example: "If vendor is not found in the database, throw an exception and show a proper message."

It communicates with both the controller (above it) and the database layer (below it).

**Repository (Database) Layer**
This is the storage assistant.

It directly talks to the MySQL database.

If service layer says “find vendor by ID,” repository layer will query the database and return results.


**How the request flows (real example)**
Imagine you want details of vendor ID=101:

Client (Postman/browser) sends → GET /vendors/101.

Controller receives it → asks Service layer.

Service layer applies rules:

"Does vendor exist?"
If not, throw a VendorNotFoundException.

If yes, return the data.

Repository actually goes to MySQL and fetches the data.

Response flows back → Service → Controller → Client.
So the client finally sees vendor details.


**What CRUD operations you will support**
CRUD = Create, Read, Update, Delete.

Create → POST /vendors (add new vendor)

Read all → GET /vendors (see all vendors)

Read one → GET /vendors/{id} (see vendor by ID)

Update → PUT /vendors/{id} (change vendor details)

Delete → DELETE /vendors/{id} (remove vendor)



**Exception Handling (why it matters)**
Without exception handling, if a vendor is missing, you’ll get a big ugly error stack trace (not useful to a user).

So you add custom exception handling:

If vendor doesn’t exist, return a clean message like:
"Vendor not found with ID: 101"
along with a proper status code (404 Not Found).

This makes your API professional and user-friendly.

**Tools used:-**
Spring Boot: Framework that makes building APIs easy.

MySQL: Database where vendors are stored.

Postman/Browser: To test your APIs.

**So in short, Cloud Vendor API project is:**
A Spring Boot project with 3 layers (Controller, Service, Repository).

It talks to MySQL to manage vendors.

It exposes CRUD REST APIs.

It includes Exception Handling and Custom Responses for a professional API design.
