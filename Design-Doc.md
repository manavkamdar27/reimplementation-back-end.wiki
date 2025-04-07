# CSC/ECE 517 Spring 2025/OSS Project E2516

## E2516. Reimplement teams_users_controller.rb

### About Expertiza

Expertiza is an open-source platform designed to support education by streamlining assignment management. It offers a wide range of features: instructors can create and manage assignments, while students can submit their work in various file formats. One unique aspect is the peer review system, where students can review each other’s submissions. It also supports team-based work, allowing students to collaborate on assignments or projects. Overall, the platform helps both professors and students stay organized and work more efficiently.

### Overview

Our goal for this project is to reimplement the TeamUsersController and change it to TeamsParticipantsController thereby strictly following DRY and SOLID principles. Presently, the TeamsUsersController is responsible for managing the interactions between teams and participants. Teams are associated with assignments and courses while participants are associated with these.

As of now, the controller achieves below mentioned functionalities:
1. Listing team members
2. Adding participants to teams
3. Removing participants from teams
4. Updating participants' duties within teams
5. Providing autocomplete suggestions for participant names when adding new members
6. Bulk deletion of team members

For the next project deliverable, we plan to achieve below mentioned functionalities:
1. Modifying the TeamsUsersController to TeamsParticipantsController and respectively modifying the associations and related methods and classes
2. We plan to achieve separation of concerns between models and classes and aim to minimize coupling
3. More test cases and test suites will be implement to test the robustness and effectiveness of the changes modified
4. Achieving code readability and maintainability by providing descriptive comments wherever necessary and maintaining consistent naming conventions for variables

### Problem Description

Currently our controller presents with below mentioned major issues:
1. **Incorrect Association Representation**: The TeamsUser model links a User with a Team , not taking into consideration whether the User is assigned with a course or an assignment and generating ambiguity.
2. **Violation of SOLID/DRY Principles**: The methods in the controllers are very long and contain unnecessary logic and redundant code
3. **Tight Coupling**: Currently, there is a business logic code that resides in the model whereas it should have been placed in the controller. This results in a higher coupling and introduces difficulties in the future while modifying code.
4. **Inconsistent code quality:** Many places in the code have inconsistent naming conventions for the variables. 
5. **Insufficient Testing:** Currently, testing has not been performed to a great extent and so the effectiveness of the existing codebase cannot be determined.

### Scope of Work

The current work will involve the below implementation effort:
1. **Model Refactoring**
* Replace TeamsUsers controller with TeamsParticipants
* Update the database association structure to link TeamsParticipant with Partipant and Team
2. **Controller Redesign**
* Reimplementing a new TeamsParticipantsController which handles associations between teams and participants and achieves all functionalities listed in above section
* Ensure controller actions focus on request/response handling and delegating business logic to models
3. **Create Method Refactor**
* Breaking down create method in the controller into smaller, reusable, testable private methods
* Eliminate code duplication and unnecessary nesting
4. **Model Enhancements**
* Using the concept of polymorphism to clearly handle team membership and association rules
* Introducing checks related to whether a user is part of multiple teams and ensuring this is satisfied only in case of a mentor who can be assigned multiple teams
5. **Code Quality Improvements**
* Ensuring consistent naming conventions for variables
* Descriptive comments to make code more reliable and understandable
* Applying code best practises throughout codebase to ensure consistency
6. **Testing**
* Including RSpec tests for each controller method (e.g. index, create, delete etc.)
* Implement tests in models wherever additional business logic has been added
* Perform manual testing to ensure feature completeness and correctness
7. **Documentation**
* A detailed documentation providing the behavior of the controller and what it tries to achieve 
* It should also include the associations between different entities and model and controller interactions