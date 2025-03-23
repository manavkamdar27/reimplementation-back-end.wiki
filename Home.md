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

### AssignmentTeam

The AssignmentTeam class is inherited from the Team class to include all functionalities present in the Team class. The primary purpose of this model is to depict the team members present for a given assignment or course. A lot of things could be achieved by having such a model and necessary methods have been devised to achieve them. Firstly, association rules have been established where each team can be assigned to multiple reviewers and can have multiple review responses. It defines rules for returning participants of a team, whether a participant is part of a team, assigning a reviewer to a team, drafting the review map when a reviewer reviews the work of the team, detailing participants of a team and if necessary, adding participants to a team, creating a new team and assigning a topic to the team, and lastly adding or modifying or deleting a hyperlink which represents the link to the work done by a particular team. 

Association rules are defined as below:
```Ruby
belongs_to :assignment, class_name: 'Assignment', foreign_key: 'parent_id'
  has_many :review_mappings, class_name: 'ReviewResponseMap', foreign_key: 'reviewee_id'
  has_many :review_response_maps, foreign_key: 'reviewee_id'
  has_many :responses, through: :review_response_maps, foreign_key: 'map_id'
```

### MentoredTeam

The MentoredTeam class is inherited from the AssignmentTeam class. The purpose of this class is to validating a team in regards to participants already present and adding a mentor to the team compulsorily and that too only once. One other feature achieved through this model is to automate the task of creating teams by importing the team member data from a csv file and validating at the same time whether a user can be added to the team based on the capacity of the team and whether the user exists or not. One other feature achieved through this is that of logging every action performed from above description.

### TeamsParticipant

The TeamsParticipant class is inherited from the ApplicationRecord class meaning that it is an active record model. This model manages the association between the participant and the teams including adding, removing and fetching participants from the team. It establishes relationships which state that each team can have many participants and one participant can have only one team. 

