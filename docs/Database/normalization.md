???+ "Fundamentals"

    ???+ "What is Normalization"
        Normalization is the process of organizing a database so that each piece of information is stored in only one place.

    ???+ "Why do we need normalization?"
        We need normalization so that we can prevent storing redundant data in database. Also it is needed to prevent anomalies in database. 

    ???+ "What problems does normalization solve?"
        Normalization solves problems like - update anomaly, insert anomaly, delete anomaly, data redundancy. 

    ???+ "What is data redundancy?"
        Data redundancy is storing same data in multiple places in a database.

    ???+ "Why is data redundancy problematic?"

        Data redundancy is problematic because it can lead to several issues:

        - **Update anomaly** — We have to remember to update every copy of the data.
        - **Data inconsistency** — Updating data in one place without updating other copies creates inconsistencies.
        - **Wasted storage** — Storing the same data repeatedly uses more storage than necessary.

    ???+ "What is a relation/table in the relational model?"

        A relation/table is a set of columns(attributes) and rows(tuples) that stores data about a single entity. In the column we have categories/properties and in the rows we have data.

    ???+ "What is entity"
        An entity is a real-world object or concept a table represents - e.g., a customer, order, or product.

    ???+ "What is a tuple/row?"
        A tuple/row is a single record in a table.

    ???+ "What is an attribute/column?"
        What is an attribute/column?
    
    ???+ "What is a domain?"
        A domain is set of all permissible/allowed values that an attribute can hold - e.g., Age might be restricted to positive integers.
    
    ???+ "What is a primary key?"

        A primary key is a column (or set of columns) that uniquly identifies each row in a table. 
        
        Primary key follows two strict rules: 
        
        - Unique: No two rows can have the same value
        - It can never be empty or NULL

    ???+ "What is a composite key?"

        A composite key is a candidate or primary key made up of two or more columns combined to uniquely identify a row. It is used when no single column is unique on its own.

        **Example:** 

        In a `Course_Enrollment` table:

        - `Student_ID` repeats (a student takes many courses).
        - `Course_ID` repeats (a course has many students).
        - **`{Student_ID, Course_ID}` combined** is unique and forms the composite key.

    ???+ "What is a candidate key?"

        A candidate key is any column (or set of columns) that *could* uniquely identify each row - one of them gets chosen as the primary key, the rest are alternate keys.

        We can think of candidate keys as the “candidates” eligible to become the primary key - unique and not NULL. 

        Candidate keys do not include any extra unnecessary columns.

    ???+ "What is the difference between a candidate key and a primary key?"

        A candidate key is any minimal set of columns that could uniquely identify a row - a table can have several. The primary key is the one candidate key actually chosen to uniquely identify rows in that table.

