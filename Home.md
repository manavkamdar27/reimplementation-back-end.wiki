# CSC/ECE 517 Spring 2025/OSS Project E2516

## E2516. Reimplement teams_users_controller.rb

This wiki page provides a detailed description about the Expertiza based OSS Project.

### About Expertiza

Expertiza is an open-source project implementation for an educational platform. It hosts a lot of functionalities: the professor can create assignments for the students; the students can submit their assignments supported across multiple file formats and also review assignments uploaded by other students; the students can form team and work together for an assignment or a project. This platform provides synchronicity to the professor as well as students to effectively manage their work. 

### Current Project

Through this project, we have reimplement a controller component, namely, teams_users_controller. The entire component is shifted to another controller, namely teams_participants_controller. It now achieves below mentioned functionalities:
1. The code change now follows the SOLID and DRY principles
2. All associations and references between participants and assignments and courses have been modified
3. Clear distinction between "general user" and "assignment participant"
4. Improved code readability by integrating helper methods