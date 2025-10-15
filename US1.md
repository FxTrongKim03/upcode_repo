# User Story: As a user, I want to enter my question into the system to get quick support information

Acceptance Criteria:

- Given that I am on the FAQ Helper page, when I enter a valid question (e.g., "How do I reset my password?") and click submit, then the system displays a confirmation message within 5 seconds.

- The system should validate the input for a minimum of 5 characters.

- A success notification should appear with the text "Question submitted successfully."
- The input field should clear after submission.

- Given that I am on the FAQ Helper page, when I enter an invalid question (e.g., less than 5 characters), then the system shows an error message.

- The error message should say "Please enter at least 5 characters."

- The input field should remain unchanged to allow correction.
- The submit button should be disabled until the input meets the minimum length.

- Given that I am on the FAQ Helper page, when I enter a very long question (e.g., 500 characters) and submit, then the system truncates the question to 250 characters and notifies me of the truncation.

- The notification should read "Question truncated to 250 characters due to length limit."

- The truncated question should be processed and submitted successfully.
- A warning icon should appear next to the notification to highlight the action.

DoD:

- The input field is fully functional and validates user input.
- The submit functionality works and displays appropriate feedback.
- The system handles edge cases (e.g., long inputs) as specified.
- The code is tested and reviewed by the developer.

Effort Estimate: 5 story points (or approximately 4-6 hours) based on the need for input validation, UI feedback, and edge case handling.
