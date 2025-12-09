📚 CrudAssignment: Book Management System
Developer: Akash Shekargouda Patil

This is a comprehensive Full-Stack CRUD (Create, Read, Update, Delete) application developed using the Spring Boot framework to manage a book inventory. The project successfully demonstrates end-to-end data flow and layered architectural design.

🚀 Technical Stack
Category	Technology	Purpose
Backend Framework	Spring Boot 3	Core application engine for rapid development.
Data Persistence	Spring Data JPA (Hibernate)	Database access and Object-Relational Mapping (ORM).
Database	MySQL	Reliable relational data storage.
Front-end Templating	Thymeleaf (HTML)	Dynamic view rendering and seamless backend integration.
Build Tool	Maven	Dependency and build management.

Export to Sheets
💻 Architectural Design & Impact
The application is engineered on the MVC (Model-View-Controller) pattern, focusing on clear separation of tasks, which is key for scalability.

Persistence Engineered: Engineered the persistence layer using Spring Data JPA, which streamlines data access logic by abstracting all raw SQL (e.g., using repository.save() for all INSERT and UPDATE operations).

Controller Logic: Implemented all application logic within the BookController, utilizing core Spring principles like Dependency Injection (@Autowired) to manage dependencies cleanly.

CRUD Endpoints: Designed dedicated RESTful-style endpoints (/insert, /fetch, /edit/{id}, /delete/{id}) to handle all four fundamental database operations, ensuring robust data management.

Data Model: Created the Book Entity (@Entity) to map directly to the MySQL schema, facilitating seamless and error-free data handling.

🛠️ Setup and Run Instructions
Database: Ensure your local MySQL server is running and the bookdb database exists. Update the password in application.properties.

Dependencies: Ensure all Maven dependencies are downloaded (mvn install if necessary).

Run: Execute the main class: CrudAssignmentApplication.java.

Access: The application will be running on port 8080. Access it via: http://localhost:8080