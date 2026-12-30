# Designing an ERD for a Medical Clinic

## Objective
This project turns a short set of business rules for a medical clinic into a fully labeled Entity-Relationship Diagram (ERD). The diagram shows how patients, doctors, appointments, diagnoses, and treatments are stored and linked in a relational database. Getting these links right matters because a clinic's records need to stay accurate, connected, and protected.

## Skills Learned
- Turning written business rules into entities, attributes, and relationships
- Choosing primary and foreign keys for each table
- Setting cardinality and optionality on both sides of a relationship
- Deciding when an entity is strong or weak based on its dependency on another entity
- Using consistent naming conventions for tables, attributes, and relationships
- Checking my own design with an AI tool without copying its answers

## Tools Used
- Lucid (diagram tool used to draw the ERD)
- Lucid AI (used to create the starting empty diagram)
- Claude (AI tool used to check the diagram for missing pieces)
- Canvas (learning platform where Lucid is accessed)

## Steps

### Part 1: Reading the Business Rules
I read the clinic scenario and identified the main pieces of data. A patient can make many appointments with one or more doctors, and a doctor can accept many appointments. Each appointment has one doctor and one patient. Each appointment also yields a diagnosis and, when needed, a treatment.

### Part 2: Drawing the ERD
I built the diagram in Lucid with four strong entities and two weak entities. The Patient, Doctor, and Appointment tables are strong entities, and the Diagnosis and Treatment tables are weak entities, since each one depends on an appointment. Appointments hold the links to the patient and doctor, and each diagnosis and treatment carries the appointment ID as part of its key. I also labeled the cardinalities and optionality on both sides of each relationship.

![Ref 1: The completed ERD for the medical clinic, with Patient, Doctor, Appointment, Diagnosis, and Treatment tables and their relationships.](images/ref1.png)
*Ref 1: The completed ERD for the medical clinic, with Patient, Doctor, Appointment, Diagnosis, and Treatment tables and their relationships.*

### Part 3: Using AI Tools Responsibly
I used Lucid AI to create the empty diagram, then added the entities, attributes, keys, and relationships myself. After that, I used Claude to check my work and catch anything I had missed, especially the cardinality decisions. I did not copy its answers. I used it as a second check, which helped me catch small mistakes before submitting.
