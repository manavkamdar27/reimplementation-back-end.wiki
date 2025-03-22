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

### Files modified

Below listed files have been modified in order to achieve the functionalities listed above:
1. TeamsParticipantsController
2. AssignmentTeam
3. MentoredTeam
4. TeamsParticipant

### TeamsParticipantsController

The changes made in this controller included refactoring the TeamsUsersController to TeamsParticipantsController. This name change reflects a very important feature that needs to be implemented:
A participant is compulsorily to be assigned a course or an assignment whereas a user is general purpose member who uses the expertiza platform. Helper methods and various other methods have been modified in this controller file. One other association that is also implemented simultaneously is that a participant is to be assigned only and only one team unless the participant is a mentor.

```ruby
def valid_participant?(user, assignment_or_course)
    if assignment_or_course.user_on_team?(user)
      flash[:error] = "This user is already assigned to a team for this #{assignment_or_course.class.name.downcase}."
      return false
    end

    participant = assignment_or_course.participants.find_by(user_id: user.id)
    unless participant
      flash[:error] = participant_not_found_message(user.name, assignment_or_course)
      return false
    end

    true
  end
```

Above method in the controller file implements this functionality where it checks whether a participant is assigned a team or not. If the participant is already assigned a team, it throws an error that the participant is already assigned a team. If not, it finds the participant id and accordingly assigns a team.