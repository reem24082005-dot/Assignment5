# Lab 6: TDD, BDD & Refactoring — Deliverables

## Task A1: Coverage Question
**Does 100% coverage prove the code is correct?**
No, 100% test coverage only proves that every line of code was executed during testing, not that all edge cases, missing requirements, or logical errors have been caught.

---

## Task C1: Code Smells in `legacy_invoice.py`

| Smell | Where | Principle it breaks |
| :--- | :--- | :--- |
| Long `if/elif` chain on `kind` | Loop body and after loop in `make_invoice` | **OCP (Open/Closed Principle):** Adding a new student type requires modifying existing function code. |
| Multiple responsibilities (calculating, formatting, writing file, printing) | Inside `make_invoice` | **SRP (Single Responsibility Principle):** The function has more than one reason to change. |
| Direct dependency on file system (`open(...)`) | Inside `make_invoice` | **DIP (Dependency Inversion Principle):** High-level logic depends directly on low-level file I/O instead of an abstraction. |
| Magic numbers (`1200`, `0.5`, `2000`, `5000`) | Fee calculation branches | **Readability / Maintainability:** Hardcoded literals obscure business rules. |
| File opened without `with` statement | `f = open(...)` | **Resource Management:** Risk of resource/file handle leak if an exception occurs before `f.close()`. |

---

## Part D: Team Project Gherkin Scenarios

**User Story:** As a user, I want to log into my account so that I can access my dashboard.

```gherkin
Feature: User Authentication

  Scenario: Successful login with valid credentials (Happy Path)
    Given the user is on the login page
    When the user enters a valid email and password
    And clicks the login button
    Then the user should be redirected to the dashboard

  Scenario: Login refused with wrong password (Refused / Error Case)
    Given the user is on the login page
    When the user enters a valid email and an incorrect password
    And clicks the login button
    Then an error message "Invalid email or password" should be displayed
    And the user remains on the login page

  Scenario Outline: Login validation for empty fields (Edge Case)
    Given the user is on the login page
    When the user leaves "<field>" empty and clicks login
    Then a validation message "<message>" should appear

    Examples:
      | field    | message              |
      | email    | Email is required    |
      | password | Password is required |
