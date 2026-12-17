# Student 28 - FSD-II Practical Exam

## Program 1 (E09): Display Student Data Using JSTL Core Tags

Folder: `Student28_P1`

Create a JSP page that displays a collection of student records supplied by a servlet. Use JSTL Core tags: c:forEach to iterate through records, c:if to conditionally display a message, c:choose/c:when/c:otherwise to show a category or alternate message, and c:out to display values. Show a friendly message when the collection is empty. Avoid Java scriptlets in the JSP.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H04): Hospital Patient, Doctor and Appointment System Using JDBC DAO

Folder: `Student28_P2`

Create a Java console application for hospital administration using JDBC and the DAO pattern. Define Patient, Doctor and Appointment model classes with corresponding DAO classes. Support adding/listing patients and doctors, booking an appointment between existing patient and doctor records, searching patients by ID, and listing appointments for a selected patient. Store data in MySQL with suitable primary/foreign keys, use PreparedStatement, validate references and prevent invalid bookings. Demonstrate the complete workflow through a menu-driven main() method; no GUI is required.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
