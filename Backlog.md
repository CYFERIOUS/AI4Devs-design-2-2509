# Product Backlog: LTI-Compliant Software

## Product Vision

To create a flexible and secure LTI-compliant application that enhances the learning experience by seamlessly integrating with educational platforms and streamlines related workflows like recruitment assessments.

---

## Epics and User Stories

### Epic 1: LTI 1.3 Core Compliance

*   **User Story:** As an instructor, I want to launch the tool from my LTI 1.3 compliant LMS so that I can access its features via single sign-on.
    *   **Acceptance Criteria:**
        *   The tool correctly implements the LTI 1.3 launch flow.
        *   Authentication is handled via OAuth2 and OpenID Connect.
        *   The user is successfully redirected and logged into the tool from the LMS without needing to enter credentials again.

*   **User Story:** As a student, I want my course context (e.g., course name, my role) to be passed from the LMS to the tool so that the tool can provide a personalized experience.
    *   **Acceptance Criteria:**
        *   The tool correctly receives and parses the LTI context information sent by the LMS.
        *   The tool's UI or content reflects the context of the course from which it was launched.

*   **User Story:** As a system administrator, I want to ensure all communication between the LMS and the tool is secure using JWTs and TLS to protect sensitive data.
    *   **Acceptance Criteria:**
        *   All data exchange between the tool and the LMS is encrypted using TLS.
        *   JSON Web Tokens (JWTs) are used to sign and verify messages to ensure data integrity and authenticity.

### Epic 2: Tool & Content Provisioning

*   **User Story:** As an instructional designer, I want to embed content and activities from the tool directly into my courses within the LMS.
    *   **Acceptance Criteria:**
        *   The tool supports the LTI Deep Linking specification to allow for content selection.
        *   Instructional designers can select and embed content through a user-friendly interface that is presented within the LMS.

*   **User Story:** As an instructor, I want to be able to select and configure a specific tool (e.g., an assessment) for my course.
    *   **Acceptance Criteria:**
        *   The tool provides a configuration interface accessible to instructors.
        *   Configuration settings (e.g., due dates, grading policy) are saved and applied on a per-course, per-activity basis.

### Epic 3: ATS Integration for Pre-employment Assessment

*   **User Story:** As a recruiter, I want to initiate a skills assessment for a job candidate from our ATS to streamline the hiring process.
    *   **Acceptance Criteria:**
        *   An API or integration point is available for the ATS to trigger an assessment.
        *   Candidate information is securely passed from the ATS to the assessment tool.

*   **User Story:** As a recruiter, I want to view a candidate's assessment results directly within the ATS to make faster, more informed hiring decisions.
    *   **Acceptance Criteria:**
        *   The tool securely sends assessment results (e.g., score, completion status) back to the ATS upon completion.
        *   Results are displayed in a clear and understandable format within the ATS candidate profile.

*   **User Story:** As a job candidate, I want a seamless and straightforward experience when taking a pre-employment assessment.
    *   **Acceptance Criteria:**
        *   The transition from the ATS to the assessment tool is smooth and requires minimal clicks.
        *   Instructions for the assessment are clear, and the interface is intuitive and easy to use on modern web browsers.

## Future Considerations (Potential Future Epics)

*   **Feature:** Expand the library of available tools and content that can be provided by the application.
*   **Feature:** Develop deeper, certified integrations with specific major LMS platforms (e.g., Canvas, Moodle, Blackboard).
*   **Feature:** Develop deeper integrations with specific major ATS platforms (e.g., Greenhouse, Lever).
*   **Feature:** Implement an administrator dashboard with advanced reporting and analytics on tool usage and user performance.
*   **Feature:** Add support for other 1EdTech standards, such as Caliper for learning analytics, to provide richer data to the institution.
