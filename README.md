# JAVA-PROJECT-VITYARTHI
3.  [cite_start]**Configure Connection:** Open `DBConnection.java` and update the following fields with your MySQL credentials: [cite: 21]
    * [cite_start]`jdbcUsername`: Your MySQL username[cite: 22].
    * [cite_start]`jdbcPassword`: Your MySQL password[cite: 22].

---

## 📂 Project Structure
* [cite_start]**`DBConnection.java`**: Manages the connection logic to the MySQL database[cite: 26].
* [cite_start]**`UserDAO.java`**: The Data Access Object class containing methods for CRUD operations[cite: 27].
* [cite_start]**`UserForm.java`**: The main class that builds the Swing GUI and handles user interactions[cite: 28, 29].
* [cite_start]**`mysql-connector-j-9.4.0.jar`**: The official MySQL JDBC driver[cite: 30].

---

## 🚀 How to Run

### 1. Compile the Java Files
[cite_start]Use the `-cp` flag to include the JDBC driver in the classpath during compilation: [cite: 33, 34]
```bash
javac -cp .:mysql-connector-j-9.4.0.jar DBConnection.java UserDAO.java UserForm.java
```

### 2. Launch the Application
[cite_start]Run the main class (`UserForm`) while keeping the driver in the classpath: [cite: 35, 36]
```bash
java -cp .:mysql-connector-j-9.4.0.jar UserForm
