Welcome to Momentum Backend

Momentum is a personal fitness and workout tracking app. This backend powers the application, allowing users to log workouts, track exercises, sets, repetitions, and weights, and view their progress over time.

## ER Diagram
<img width="880" height="1013" alt="Momentum DB Diagram" src="https://github.com/user-attachments/assets/72b11872-3a51-461e-b3fa-03cbe866db87" />

| Table                 | Description                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| **users**             | Stores user profile information such as name, email, age, gender, and height.                         |
| **workout_sessions**  | Represents a single workout session logged by a user, including start/end time, notes, and timestamp. |
| **exercises**         | Master list of all exercises with muscle category and description.                                    |
| **workout_exercises** | Join table linking exercises to sessions; one session can have many exercises.                        |
| **exercise_set**      | Stores sets for each exercise in a session, including set number, repetitions, and weight used.       |

## API Documentation
---

### 1. Users
- **GET /users/{id}** – Get user profile  
- **POST /users** – Create a new user  
- **PUT /users/{id}** – Update user profile  
- **DELETE /users/{id}** – Delete user  

---

### 2. Workout Sessions
- **GET /sessions/{userId}** – List all sessions for a user  
- **POST /sessions** – Create a new workout session  
- **GET /sessions/{sessionId}** – Get session details  
- **PUT /sessions/{sessionId}** – Update session  
- **DELETE /sessions/{sessionId}** – Delete session  

---

### 3. Exercises
- **GET /exercises** – List all exercises  
- **POST /exercises** – Create a new exercise (admin use)  

---

### 4. Add/Update Exercises and Sets in a Session

- **POST /sessions/{sessionId}/exercises** - This endpoint **handles both adding exercises to a session and recording all sets** in one request.
- **GET /sessions/{sessionId}/exercises** - Returns all exercises for a session along with their sets 
