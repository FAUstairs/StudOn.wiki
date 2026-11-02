# Test and Question Architecture

## Overview

This page documents findings from investigating the implementation of tests and questions in StudOn.

The investigation focuses on three main areas:

- **Database structure:** How tests, questions, answer options, and student responses are stored and linked in MariaDB.
- **PHP implementation:** The relevant classes and methods responsible for managing these objects.
- **Question editing interface:** How questions are created and edited through the GUI and how these operations relate to the underlying code.

## 1. Database Structure

### 1.1 Database Overview

To investigate how tests and questions are stored, a sample test named `Database investigation` was created in a local ILIAS environment.

The test has the following identifiers:

| Property | Value |
|---|---|
| Object ID (`obj_id`) | 318 |
| Test ID (`test_id`) | 1 |
| Question | What is 2+2? |
| Question set type | `FIXED_QUEST_SET` |

The investigation identified several tables relevant to tests and questions:

| Table | Purpose |
|---|---|
| `object_data` | General information about ILIAS objects |
| `tst_tests` | Test records and their properties |
| `tst_test_question` | Association between tests and questions |
| `qpl_questions` | General question information |
| `qpl_qst_sc` | Single-choice question settings |
| `qpl_a_sc` | Single-choice answer options |
| `usr_data` | User information |
| `tst_active` | Test participation |
| `tst_solutions` | Saved student answers |
| `tst_test_result` | Points awarded for individual questions |
| `tst_pass_result` | Overall results for a test attempt |

### 1.2 Relationship Between Tests, Questions, and Answers

#### Test Objects

The `object_data` table stores general information about ILIAS objects, such as their title and type.

The `tst_tests` table stores test-specific information, with `test_id` as its primary key. It also contains `obj_fi`, which corresponds to `obj_id` in `object_data`.

The relationship is:

```sql
object_data.obj_id = tst_tests.obj_fi
```

For the sample test `Database investigation`, `obj_id = 318` and `test_id = 1`.

This means that a test has both a general ILIAS object ID and an internal test ID.

#### Questions and Answer Options

The `tst_test_question` table connects tests to their questions through `test_fi`, which corresponds to `test_id` in `tst_tests`.

Similarly, `tst_test_question` has a column `question_fi`, which corresponds to `question_id` in `qpl_questions`.

The relationships are:

```sql
tst_tests.test_id = tst_test_question.test_fi
tst_test_question.question_fi = qpl_questions.question_id
```

The `qpl_questions` table stores general question information, such as the question title, text, and points.

For single-choice questions, two additional tables are used:

- `qpl_qst_sc` stores question-specific settings, such as whether the answer options should be shuffled and whether images are allowed.
- `qpl_a_sc` stores the available answer options and their associated points.

Both tables contain `question_fi`, which corresponds to `question_id` in `qpl_questions`.

```sql
qpl_questions.question_id = qpl_qst_sc.question_fi
qpl_questions.question_id = qpl_a_sc.question_fi
```

For the sample question with `question_id = 1`, we found `shuffle = 1` and `allow_images = 0` in `qpl_qst_sc`.

This means that we can trace a test to its questions and then to their specific settings and available answer options.

(TODO: investigate how other question types are stored.)

#### Figure: Relationship between tests, questions, and single-choice data

```mermaid
flowchart LR
    A["<b>tst_tests:</b><br/>test_id"] -->|test_id = test_fi| B["<b>tst_test_question:</b><br/>test_fi<br/>question_fi"]
    B -->|question_fi = question_id| C["<b>qpl_questions:</b><br/>question_id"]
    C -->|question_id = question_fi| D["<b>qpl_a_sc:</b><br/>question_fi<br/>answertext<br/>points"]
    C -->|question_id = question_fi| E["<b>qpl_qst_sc:</b><br/>question_fi<br/>shuffle<br/>allow_images"]
```

This figure shows how a test is connected to its questions through `tst_test_question`, and how single-choice questions are connected to their settings and answer options through `qpl_qst_sc` and `qpl_a_sc`.

#### Example SQL Query

The following query retrieves the questions and their single-choice answer options for a specific test:

```sql
SELECT t.test_id, q.question_id, a.*
FROM tst_tests AS t
JOIN tst_test_question AS tq
    ON t.test_id = tq.test_fi
JOIN qpl_questions AS q
    ON tq.question_fi = q.question_id
JOIN qpl_a_sc AS a
    ON q.question_id = a.question_fi
WHERE t.test_id = 1;
```

This was investigated using the sample test `Database investigation`, with `test_id = 1` and the question "What is 2+2?".

### 1.3 Test Participation

The `tst_active` table stores information about users who have started a test.

Each participation record is identified by `active_id`. The table also contains `test_fi`, which corresponds to `test_id` in `tst_tests`, and `user_fi`, which corresponds to `usr_id` in `usr_data`.

The relationships are:

```sql
tst_tests.test_id = tst_active.test_fi
usr_data.usr_id = tst_active.user_fi
```

This allows us to identify which users have participated in a particular test.

#### Example SQL Query

The following query retrieves the participants associated with a specific test:

```sql
SELECT t.test_id, a.active_id, a.user_fi, u.login
FROM tst_tests AS t
JOIN tst_active AS a
    ON t.test_id = a.test_fi
LEFT JOIN usr_data AS u
    ON a.user_fi = u.usr_id
WHERE t.test_id = 1;
```

### 1.4 Student Answers

While `tst_active` stores information about which students participated in a test, `tst_solutions` stores the answers they saved.

The `tst_solutions` table contains `active_fi`, which corresponds to `active_id` in `tst_active`, and `question_fi`, which corresponds to `question_id` in `qpl_questions`.

The relationships are:

```sql
tst_active.active_id = tst_solutions.active_fi
qpl_questions.question_id = tst_solutions.question_fi
```

The actual answers are stored in the columns `value1` and `value2`. How these values are used depends on the question type.

This allows us to trace a student's saved answers back to their participation record and the corresponding questions.

#### Example SQL Query

The following query retrieves the saved answers for students who participated in a particular test:

```sql
SELECT a.user_fi, s.question_fi,
       s.pass, s.value1, s.value2
FROM tst_active AS a
JOIN tst_solutions AS s
    ON a.active_id = s.active_fi
WHERE a.test_fi = 1;
```

(TODO: investigate how `value1` and `value2` represent answers for different question types.)

### 1.5 Test Results and Scoring

The results of a test are stored in two tables:

- `tst_test_result` stores the points awarded for individual questions.
- `tst_pass_result` stores the overall points and maximum possible points for a test attempt.

Both tables are connected to `tst_active` through `active_fi`, which corresponds to `active_id`.

```sql
tst_active.active_id = tst_test_result.active_fi
tst_active.active_id = tst_pass_result.active_fi
```

The `pass` column identifies the test attempt and allows the results to be associated with the corresponding attempt.

(TODO: investigate how grading is handled in the PHP code.)

## 2. PHP Code Structure

### 2.1 Relevant Modules

The implementation of tests and questions is mainly located in two modules:

- `Modules/Test/` handles test management, including test configuration, participation, and results.
- `Modules/TestQuestionPool/` handles questions, their properties, and the interfaces used to create and edit them.

### 2.2 Relevant PHP Classes

| Class | File | Purpose |
|---|---|---|
| `ilObjTest` | `Modules/Test/classes/class.ilObjTest.php` | Manages test objects |
| `assQuestion` | `Modules/TestQuestionPool/classes/class.assQuestion.php` | Base class for questions |
| `assQuestionGUI` | `Modules/TestQuestionPool/classes/class.assQuestionGUI.php` | Base GUI class for questions |
| `assSingleChoice` | `Modules/TestQuestionPool/classes/class.assSingleChoice.php` | Handles single-choice questions |
| `assSingleChoiceGUI` | `Modules/TestQuestionPool/classes/class.assSingleChoiceGUI.php` | Handles the single-choice question editing interface |

### 2.3 Relevant Methods

| Method | Purpose |
|---|---|
| `ilObjTest::createQuestionGUI()` | Creates a question-specific GUI object and optionally loads an existing question |
| `assQuestionGUI::_getQuestionGUI()` | Creates the appropriate question GUI object in the inspected authoring workflows |
| `assQuestion::createNewQuestion()` | Creates an initial question record |
| `assQuestion::saveQuestionDataToDb()` | Saves general question information |
| `assQuestionGUI::save()` | Handles the question-saving action |
| `assSingleChoiceGUI::writePostData()` | Validates and processes the submitted form data |
| `assSingleChoice::saveToDb()` | Saves general and single-choice-specific question data |
| `assSingleChoice::loadFromDb()` | Loads single-choice question data |
| `assSingleChoiceGUI::editQuestion()` | Builds the question editing form |

## 3. GUI and Question Editing

### 3.1 Question Editing Interface

The question editing interface is handled by the GUI classes in `Modules/TestQuestionPool/`.

The `assQuestionGUI` class provides functionality shared between question types, while `assSingleChoiceGUI` extends it with functionality specific to single-choice questions.

For single-choice questions, `assSingleChoiceGUI::editQuestion()` constructs the editing form using `ilPropertyFormGUI`.

The method calls `addBasicQuestionFormProperties()` to add general question fields before adding the single-choice-specific settings and answer options.

When a new question is created, `assQuestion::createNewQuestion()` inserts an initial record into `qpl_questions` and assigns a question ID before the editing form is displayed.

### 3.2 Saving a Question

When a question is saved, `assQuestionGUI::save()` calls `assSingleChoiceGUI::writePostData()` to process the submitted form data.

The form is rebuilt and validated before the submitted values are transferred to the question object. If validation fails, the question is not saved through the main saving workflow.

For single-choice questions, `assSingleChoice::saveToDb()` then handles saving the question data through several methods:

| Method | Database table | Purpose |
|---|---|---|
| `saveQuestionDataToDb()` | `qpl_questions` | Inserts or updates general question information |
| `saveAdditionalQuestionDataToDb()` | `qpl_qst_sc` | Saves single-choice settings |
| `saveAnswerSpecificDataToDb()` | `qpl_a_sc` | Saves the answer options |
| `assQuestion::saveToDb()` | `qpl_questions` | Updates additional question information, such as lifecycle, owner, and timestamp |

The single-choice settings and answer options are deleted and reinserted when saved, while general question information is updated in `qpl_questions`.

#### Figure: Question Editing and Saving

```mermaid
flowchart TD
    A["<b>Question Editing Form</b><br/>assSingleChoiceGUI::editQuestion()"]
    B["<b>Save Action</b><br/>assQuestionGUI::save()"]
    C["<b>Process Form Data</b><br/>assSingleChoiceGUI::writePostData()"]
    V{"Validation successful?"}
    X["Return without saving<br/>Show validation errors"]
    D["<b>Save Question</b><br/>assSingleChoice::saveToDb()"]
    E["<b>General Question Data</b><br/>qpl_questions"]
    F["<b>Single-Choice Settings</b><br/>qpl_qst_sc"]
    G["<b>Answer Options</b><br/>qpl_a_sc"]
    H["<b>Additional Question State</b><br/>assQuestion::saveToDb()"]

    A -->|"User submits Save (separate request)"| B
    B --> C
    C --> V
    V -->|No| X
    V -->|Yes| D
    D -->|"saveQuestionDataToDb()"| E
    E -->|"saveAdditionalQuestionDataToDb()"| F
    F -->|"saveAnswerSpecificDataToDb()"| G
    G --> H
```

The figure provides a simplified overview of the question editing and saving workflow based on the inspected PHP source code.

### 3.3 Adding New Question Fields

Note: Adding a new field to the editing form does not automatically mean that its value will be saved.

The submitted value also needs to be read from the form and passed to the question object. For general question fields, this is handled by `writeQuestionGenericPostData()` in `assQuestionGUI`.

The value then needs to be stored in MariaDB and loaded again when the question is edited.

Therefore, adding new fields requires changes to both the GUI and the corresponding methods for saving and loading the data.

(TODO: investigate where the learning objective and competency level fields should be added.)