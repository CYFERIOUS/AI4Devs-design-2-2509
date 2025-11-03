# Project Tickets (Based on Future User Stories)

This document lists the development tickets derived from the future user stories.

---

### Epic: Expanded Tool and Content Library

- [ ] **TICKET-001:** Implement support for multiple new assessment types.
  - *Description:* Develop the framework and implementation for new assessment formats, including simulations, coding exercises, and collaborative projects.

- [ ] **TICKET-002:** Create a library of interactive content modules.
  - *Description:* Build a variety of reusable content modules such as interactive videos, case studies, and virtual labs that instructional designers can embed in courses.

### Epic: Deep LMS-Specific Integrations

- [ ] **TICKET-003:** Implement automatic grade sync for Canvas.
  - *Description:* Develop a service that automatically passes grades and detailed feedback from the tool to the Canvas gradebook using the Canvas API.

- [ ] **TICKET-004:** Create a one-click Moodle installation plugin.
  - *Description:* Package the application as a Moodle plugin and publish it to the Moodle plugin directory to allow for simplified installation and configuration.

- [ ] **TICKET-005:** Implement UI theme adaptation for Blackboard.
  - *Description:* Create a theming engine that detects when the tool is launched from Blackboard and applies styles that match the Blackboard UI for a seamless look and feel.

### Epic: Deep ATS-Specific Integrations

- [ ] **TICKET-006:** Develop configurable assessment packages for Greenhouse.
  - *Description:* Build functionality to allow recruiters to create and assign different sets of assessments for various job roles and pipeline stages within Greenhouse.

- [ ] **TICKET-007:** Implement detailed assessment result breakdowns for Lever.
  - *Description:* Enhance the ATS integration to send a multi-dimensional breakdown of assessment results to Lever, providing deeper insights than a single score.

### Epic: Administrator Dashboard and Advanced Analytics

- [ ] **TICKET-008:** Create an administrator dashboard with usage reporting.
  - *Description:* Design and build a web-based dashboard for administrators to view reports on tool usage, popular content, and user engagement across the institution.

- [ ] **TICKET-009:** Implement instructor-facing analytics on student performance.
  - *Description:* Develop an analytics view for instructors that provides insights into student performance, including question-level analysis, time spent, and common struggle points.

### Epic: Support for Additional 1EdTech Standards

- [ ] **TICKET-010:** Implement Caliper analytics event emission.
  - *Description:* Instrument the application to emit Caliper v1.2 events for all significant user interactions and send them to a configured endpoint.

- [ ] **TICKET-011:** Add support for xAPI to connect to a Learning Record Store (LRS).
  - *Description:* Implement an xAPI (Tin Can) layer to send detailed learning activity data to an external LRS, allowing for comprehensive tracking.
