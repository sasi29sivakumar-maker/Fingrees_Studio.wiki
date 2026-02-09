Overview of the Project: (MinorToMajorAccountConversion) is a banking application designed to automate the conversion of minor bank accounts into major accounts when the account holder reaches the eligible age. The system eliminates manual processing by automatically calculating the customer’s age using their Date of Birth (DOB) and applying predefined business rules to determine account eligibility.

## Business Rules
- Eligibility Age: 18 years
* Conversion Condition:

* Age ≥ 18 → Convert to MAJOR Account
Purpose of the Project

* Automate minor-to-major account conversion

* Reduce manual intervention and errors

### Table Structure

| Field Name      | Data Type    | Constraints                      | Description |
|-----------------|--------------|----------------------------------|-------------|
| account_id      | BIGINT       | Primary Key, Auto Increment      | Unique identifier for each account |
| customer_id     | BIGINT       | Foreign Key, NOT NULL            | References CUSTOMER.customer_id |
| account_number  | VARCHAR(20)  | NOT NULL, UNIQUE                 | Bank account number |
| account_type    | VARCHAR(30)  | NOT NULL, DEFAULT 'MINOR'        | Account type (MINOR / MAJOR) |
| account_status  | VARCHAR(30)  | NOT NULL, DEFAULT 'ACTIVE'       | Account status |


### Ensure accurate age-based validation
| Field Name      | Data Type    | Constraints                      | Description |
|-----------------|--------------|----------------------------------|-------------|
| customer_id     | BIGINT       | Primary Key, Auto Increment      | Unique identifier for each customer |
| customer_name   | VARCHAR(100) | NOT NULL                         | Full name of the customer |
| date_of_birth   | DATE         | NOT NULL                         | Customer’s date of birth |
| gender          | VARCHAR(15)  | NOT NULL                         | Gender of the customer |
| phone_no        | VARCHAR(15)  | NOT NULL                         | Contact phone number |
| email           | VARCHAR(100) | —                                | Email address |
| address         | VARCHAR(50)  | —                                | Residential address |
| aadhar_no       | VARCHAR(50)  | NOT NULL                         | Aadhaar number of the customer |

---

## Sample Data

### CUSTOMER Table

| customer_id | customer_name | date_of_birth | gender | phone_no | email | address | aadhar_no |
|------------|---------------|---------------|--------|----------|-------|---------|-----------|
| 1 | sasi | 2008-03-15 | Male | 9876543210 | sasi@gmail.com | Chennai | 1234-5678-9012 |
| 2 | bharani | 2000-07-20 | Male | 9123456780 | bharani@gmail.com | Madurai | 2345-6789-0123 |
| 3 | sanjay | 2010-11-05 | Male | 9988776655 | sanjay@gmail.com | Coimbatore | 3456-7890-1234 |

---

### ACCOUNT Table

| account_id | customer_id | account_number | account_type | account_status |
|-----------|-------------|----------------|--------------|----------------|
| 101 | 1 | ACC100001 | MINOR | ACTIVE |
| 102 | 2 | ACC100002 | MAJOR | ACTIVE |
| 103 | 3 | ACC100003 | MINOR | ACTIVE |

---


