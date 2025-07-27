**Patea** is a GTK-based educational application written in C that provides interactive lessons and tutorials for learning Linux and Pardus concepts. It features a terminal emulator, question/answer system, user management, and progress tracking.

## Table of Contents

- [Core Data Structures](#core-data-structures)
- [Module APIs](#module-apis)
  - [User Management](#user-management)
  - [Lesson System](#lesson-system)
  - [Tutorial System](#tutorial-system)
  - [Sound System](#sound-system)
  - [Terminal Integration](#terminal-integration)
  - [Utility Functions](#utility-functions)
- [Database Schema](#database-schema)
- [Constants and Defines](#constants-and-defines)

---

## Core Data Structures

### User Module (`user.h`)

#### `User`
Represents a user in the system.
```c
typedef struct {
    int id;           // Unique user identifier
    bool tutorial;    // Whether user has completed tutorial
    char* name;       // User's display name (dynamically allocated)
} User;
```

#### `UserDB`
Global database context for user management.
```c
typedef struct {
    size_t id_user;   // Currently active user ID
    da users;         // Dynamic array of User* pointers
    sqlite3* db;      // SQLite database connection
} UserDB;
```

### Lesson Module (`lesson.h`)

#### `LessonQuestion`
Represents a single question in a lesson.
```c
typedef struct {
    enum QUESTION_TYPE type;                              // Test or terminal question
    char question[LS_MAX_QUESTION_LEN];                  // Question text (200 chars max)
    char choice[LS_CHOICE_COUNT][LS_MAX_CHOICE_LEN];     // 4 multiple choice options (50 chars each)
    char image[LS_MAX_IMAGE_LEN];                        // Associated image filename (50 chars max)
    int answer;                                          // See 'Question Types' section
} LessonQuestion;
```

#### `LessonCategory`
Represents a lesson category for organization.
```c
typedef struct {
    size_t id;                                   // Category ID
    char name[LS_MAX_LESSON_NAME_LEN];          // Category name (16 chars max)
} LessonCategory;
```

#### `Lesson`
Represents a complete lesson with metadata.
```c
typedef struct {
    GtkWidget* bt;        // Associated UI button widget
    int id;               // Unique lesson identifier
    char* title;          // Lesson title (dynamically allocated)
    char* page_name;      // Internal page name (dynamically allocated)
    size_t question_count; // Total number of questions in lesson
    int category_id;      // Associated category ID
} Lesson;
```

#### `LessonDB`
Global database context for lesson management.
```c
typedef struct {
    sqlite3* db;     // SQLite database connection
    da lessons;      // Dynamic array of Lesson* pointers
} LessonDB;
```

#### `LessonState`
Tracks current lesson progress and state.
```c
typedef struct {
    Lesson* ls;              // Current lesson pointer
    LessonQuestion* qs;      // Current question pointer
    int correct_answers;     // Number of correct answers so far
    size_t q_pos;           // Current question position
} LessonState;
```

#### `UserDailyResult`
Is used to return the result of `lesson_get_daily_result()`.
```c
typedef struct {
    int solved;     // Number of questions solved today
    int correct;    // Number of questions answered correctly today
} UserDailyResult;
```

### Tutorial Module (`tutorial.h`)

#### `Tutorial`
Represents a tutorial step with text and image.
```c
typedef struct {
    int id;                              // Tutorial step ID
    char text[TT_MAX_TEXT_LEN];         // Tutorial text content (200 chars max)
    char image[TT_MAX_IMAGE_LEN];       // Associated image filename (200 chars max)
} Tutorial;
```

#### `TutorialDB`
Global database context for tutorial management.
```c
typedef struct {
    sqlite3* db;     // SQLite database connection
} TutorialDB;
```

### Sound Module (`sound.c`)

#### `SoundData` (Internal)
Internal structure for managing sound playback.
```c
typedef struct {
    ma_device* device;    // MiniAudio device handle
    ma_decoder decoder;   // Audio decoder
    gboolean in_use;     // Whether this slot is currently playing
    GBytes* bytes;       // Audio data bytes
} SoundData;
```

### Utility Module (`utils.h`)

#### `da` (Dynamic Array)
Generic dynamic array implementation.
```c
typedef struct {
    void** items;        // Array of pointers to items
    size_t count;        // Current number of items
    size_t capacity;     // Current array capacity
} da;
```

---

## Module APIs

### User Management

#### Initialization and Cleanup
- **`void user_init(sqlite3* db)`** - Initialize user system with database connection
- **`void user_free(void)`** - Free all allocated user data and cleanup

#### User Operations
- **`User* user_get_user(size_t id)`** - Get user by ID, returns NULL if not found
- **`da user_get_users(void)`** - Get dynamic array of all users
- **`void user_set_current(size_t id)`** - Set the currently active user
- **`size_t user_get_current(void)`** - Get the currently active user ID
- **`void user_update(const char* key, const char* value)`** - Update user field in database

### Lesson System

#### Initialization and Cleanup
- **`void lesson_init(sqlite3* db)`** - Initialize lesson system with database connection
- **`void lesson_free(void)`** - Free all allocated lesson data and cleanup

#### Lesson Retrieval
- **`da lesson_get_lessons(void)`** - Get dynamic array of all lessons
- **`Lesson* lesson_get_from_id(size_t id)`** - Get lesson by ID
- **`Lesson* lesson_get_from_name(const char* page_name)`** - Get lesson by page name
- **`da lesson_get_categories_alloc(void)`** - Get all lesson categories (caller must free)

#### Question Management
- **`LessonQuestion* lesson_get_question_alloc(size_t id, size_t pos)`** - Get specific question (caller must free)

#### Progress Tracking
- **`UserDailyResult lesson_get_daily_result(size_t user)`** - Get user's daily statistics
- **`void lesson_update_bt_texts(int user_id)`** - Update lesson button progress displays
- **`void lesson_set_user_result(int user_id, int lesson_id, int result)`** - Record lesson completion result

### Tutorial System

#### Initialization and Data Retrieval
- **`void tutorial_init(sqlite3* db)`** - Initialize tutorial system with database connection
- **`Tutorial* get_tutorial_alloc(size_t id)`** - Get tutorial step by ID (caller must free)

### Sound System

#### Initialization and Cleanup
- **`void sound_init(void)`** - Initialize MiniAudio engine and sound buffers
- **`void sound_uninit(void)`** - Cleanup sound system and free resources

#### Audio Playback
- **`void sound_play(GBytes* sound_data)`** - Play audio data asynchronously

### Terminal Integration

#### Terminal Management
- **`void term_spawn(GtkWidget* term)`** - Spawn bash shell in VTE terminal widget

#### Font Control Callbacks
- **`void cb_increase_term_font(GtkWidget* widget, gpointer data)`** - Increase terminal font size
- **`void cb_decrease_term_font(GtkWidget* widget, gpointer data)`** - Decrease terminal font size
- **`void cb_term_eof(GtkWidget* widget, gpointer data)`** - Handle terminal EOF events

### Utility Functions

#### String Operations
- **`bool starts_with(const char* text, const char* prefix)`** - Check if string starts with prefix

#### Dynamic Array Macros
- **`da_init(type, arr)`** - Initialize dynamic array for given type
- **`da_free(arr)`** - Free dynamic array and all contained items
- **`da_push(arr, type, item)`** - Add item to dynamic array, growing if needed

---

## Database Schema

<p align=center>
    <img width=70% src=https://github.com/user-attachments/assets/add3790d-7f68-4ec2-b4b0-cdaa125d198b />
</p>

The application uses SQLite with the following database tables defined in `sql/data.sql`:

### Database Tables

#### USERS
Stores user account information and tutorial completion status.
```sql
CREATE TABLE USERS (
    user_id INTEGER PRIMARY KEY,
    tutorial BOOLEAN DEFAULT false,    -- Whether user completed tutorial
    name VARCHAR(50)                   -- User display name
);
```

#### LESSON_CATEGORIES  
Organizes lessons into different subject categories.
```sql
CREATE TABLE LESSON_CATEGORIES (
    category_id INTEGER PRIMARY KEY,
    name VARCHAR(200)                  -- Category name (e.g., "Linux", "Pardus")
);
```

#### LESSONS
Contains lesson metadata and references to categories.
```sql
CREATE TABLE LESSONS (
    lesson_id INTEGER PRIMARY KEY,
    category_id INT NOT NULL DEFAULT 1,  -- Foreign key to LESSON_CATEGORIES
    title VARCHAR(48),                    -- Lesson display title
    page_name VARCHAR(50),                -- Internal page identifier
    question_count INT,                   -- Total questions in this lesson
    FOREIGN KEY (category_id) REFERENCES LESSON_CATEGORIES(category_id)
);
```

#### LESSON_QUESTIONS
Stores individual questions with choices and metadata.
```sql
CREATE TABLE LESSON_QUESTIONS (
    question_id INTEGER PRIMARY KEY,
    lesson_id INT,                        -- Foreign key to LESSONS
    question_pos INT,                     -- Position within lesson (0-based)
    question_type INT,                    -- 0=QUESTION_TEST, 1=QUESTION_TERMINAL
    question VARCHAR(200),                -- Question text
    choice1 VARCHAR(50),                  -- First choice/command
    choice2 VARCHAR(50),                  -- Second choice (test questions only)
    choice3 VARCHAR(50),                  -- Third choice (test questions only)
    choice4 VARCHAR(50),                  -- Fourth choice (test questions only)
    answer INT NOT NULL,                  -- Correct answer index or validation method
    image VARCHAR(50),                    -- Associated image resource path
    FOREIGN KEY (lesson_id) REFERENCES LESSONS(lesson_id)
);
```

#### LESSON_RESULTS
Tracks user completion results and progress.
```sql
CREATE TABLE LESSON_RESULTS (
    result_id INTEGER PRIMARY KEY,
    correct_count INT,                    -- Number of correct answers
    user_id INT,                          -- Foreign key to USERS
    lesson_id INT,                        -- Foreign key to LESSONS
    complete_time INT NOT NULL DEFAULT CURRENT_DATE,  -- Completion date
    UNIQUE(user_id, lesson_id),           -- One result per user per lesson
    FOREIGN KEY (user_id) REFERENCES USERS(user_id),
    FOREIGN KEY (lesson_id) REFERENCES LESSONS(lesson_id)
);
```

#### TUTORIAL
Contains tutorial steps with text and images.
```sql
CREATE TABLE TUTORIAL (
    id INTEGER PRIMARY KEY,
    text VARCHAR(200),                    -- Tutorial step text
    image VARCHAR(200)                    -- Associated image resource path
);
```

### SQL Query Macros in `sql.h`

The application uses a macro-based approach for database queries with two components per query:

#### Query Template Macros
Define the SQL statement with printf-style placeholders:

**User Queries:**
- `SQL_GET_USERS` - `"SELECT * FROM USERS;"`
- `SQL_UPDATE_USER` - `"UPDATE USERS SET %s = %s WHERE user_id = %zu;"`
- `SQL_UPDATE_USER_TUTORIAL_COMPLETE` - `"UPDATE USERS SET tutorial = 1 WHERE user_id = %d;"`

**Lesson Queries:**
- `SQL_GET_LESSONS` - `"SELECT * FROM LESSONS;"`
- `SQL_GET_LESSON_QUESTION` - `"SELECT * FROM LESSON_QUESTIONS WHERE lesson_id = %zu AND question_pos = %zu;"`
- `SQL_GET_LESSON_CATEGORIES` - `"SELECT * FROM LESSON_CATEGORIES;"`
- `SQL_INSERT_LESSON_RESULT` - Multi-line INSERT with ON CONFLICT handling for upsert behavior
- `SQL_GET_USER_DAILY_RESULT` - Complex query with CTEs to calculate daily statistics

**Tutorial Queries:**
- `SQL_GET_TUTORIAL` - `"SELECT * FROM TUTORIAL WHERE id = %zu;"`

#### SQL Execution Macro
The `sql_exec` macro provides unified database execution with error handling:

```c
#define sql_exec(db, func, data, fmt, ...)
```

**Parameters:**
- `db` - SQLite database connection
- `func` - Callback function to process results (NULL for non-SELECT queries)
- `data` - User data passed to callback function
- `fmt` - SQL template macro (e.g., `SQL_GET_USERS`)
- `...` - Parameters for the SQL template

**Behavior:**
1. Formats SQL string using `snprintf()` with provided parameters
2. Prints debug information showing query name and parameters
3. Executes query using `sqlite3_exec()`
4. Prints colored success/error status
5. Exits application with `g_error()` on database errors

**Example Usage:**
```c
// Simple query with no parameters
sql_exec(db, cb_user_load, NULL, SQL_GET_USERS);

// Parameterized query
sql_exec(db, cb_question_load, &question_ptr, SQL_GET_LESSON_QUESTION, lesson_id, question_pos);

// Update query with no result processing
sql_exec(db, NULL, NULL, SQL_INSERT_LESSON_RESULT, correct_count, user_id, lesson_id);
```

---

## Constants and Defines

### Lesson System Constants
```c
#define LS_MAX_QUESTION_LEN 200    // Maximum question text length
#define LS_MAX_CHOICE_LEN 50       // Maximum choice text length
#define LS_MAX_IMAGE_LEN 50        // Maximum image filename length
#define LS_MAX_LESSON_NAME_LEN 16  // Maximum lesson name length
#define LS_CHOICE_COUNT 4          // Number of multiple choice options
#define LS_PREFIX "lesson_"        // Lesson page name prefix
```

### Tutorial System Constants
```c
#define TT_MAX_TEXT_LEN 200        // Maximum tutorial text length
#define TT_MAX_IMAGE_LEN 200       // Maximum tutorial image filename length
```

### Terminal Constants
```c
#define TERM_FIFO "/tmp/patea"     // FIFO pipe for terminal communication
#define TERM_MIN_FONT_SCALE 0.4    // Minimum terminal font scale
#define TERM_FONT_SCALE_FACTOR 0.2 // Font scaling increment
```

### Application Constants
```c
#define TITLE "Patea"              // Application title
#define WIDTH 1200                 // Default window width
#define HEIGHT 800                 // Default window height
#define SOUND_BUF_SIZE 8          // Number of simultaneous sound channels
```

### UI Text Templates (Turkish)
```c
#define TX_MAIN_TITLE "Merhaba %s!"                    // Welcome message
#define TX_DAILY_RESULT "Bugün %d tane yeni soru çözdün!" // Daily progress
#define TX_LESSON_BUTTON "%s [%.0lf%%]"                // Lesson button format
#define TX_LESSON_RESULT "\n\n%d/%zu doğru cevapladın.\n\n" // Lesson results
```

### Utility Macros
```c
#define global static              // File-scope static variables
#define internal static            // Internal functions
#define local_persist static       // Function-scope static variables
#define da_cap_init 8             // Initial dynamic array capacity
```

---

## Question Types

The system supports two types of questions:

```c
enum QUESTION_TYPE {
    QUESTION_TEST,      // Multiple choice question with 4 options
    QUESTION_TERMINAL,  // Terminal-based practical exercise
};
```

### QUESTION_TEST
Traditional multiple choice questions with 4 possible answers. The user selects one option and gets immediate feedback.

**Answer Variable Usage**: The `answer` field contains an integer between [0, 3] representing the index of the correct choice in the `choice` array.

### QUESTION_TERMINAL
Practical exercises where the user must execute commands in the integrated terminal. The system monitors terminal output through a FIFO pipe to verify correct completion.

**Answer Variable Usage**: The `answer` field determines the validation method:

- **`answer == 2`**: **Command Monitoring Mode**
  - The system reads commands from the FIFO pipe (`/tmp/patea`) 
  - Terminal commands are captured via `PROMPT_COMMAND` in the bash shell (configured in `term_spawn()`)
  - The executed command is compared against `choice[0]`
  - If the command matches exactly (e.g., user types `cd ..` and `choice[0]` contains `cd ..`), the question is marked correct

- **`answer == 1`**: **System Validation Mode**
  - The system executes each non-empty command in the `choice` array using `system()`
  - All commands must return exit code 0 (success) for the question to be marked correct
  - This mode validates the end state rather than the specific command used
  - Useful for questions where multiple commands could achieve the same result

**FIFO Implementation**: The terminal uses a named pipe at `/tmp/patea` where each command executed by the user is written. The application reads from this pipe to monitor user actions in real-time.

---

## Architecture Overview

Patea follows a modular architecture:

1. **Main Application** (`patea.c`) - GTK application entry point, UI setup, and coordination
2. **User Management** (`user.c/h`) - User accounts, authentication, and progress tracking  
3. **Lesson System** (`lesson.c/h`) - Educational content, questions, and scoring
4. **Tutorial System** (`tutorial.c/h`) - Guided introductory content
5. **Sound System** (`sound.c/h`) - Audio feedback using MiniAudio
6. **Terminal Integration** (`terminal.c/h`) - VTE terminal for practical exercises
7. **Utilities** (`utils.c/h`) - Common data structures and helper functions
8. **Database Layer** (`sql.h`) - SQLite query templates and database operations

The application uses GTK3 for the UI, SQLite for data persistence, VTE for terminal emulation, and MiniAudio for sound effects. All modules communicate through well-defined APIs and share a common SQLite database for state management.
