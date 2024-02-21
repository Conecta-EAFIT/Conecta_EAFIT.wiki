# Welcome to the Conecta_EAFIT Wiki!

![Conecta EAFIT Logo](https://github.com/Conecta-EAFIT/Conecta_EAFIT/assets/111206283/5ddfce96-38f6-4d39-8cad-b04cac9bb05c)

## 1. Introduction

### 1.1 Purpose

The purpose of the "Conecta" project is to provide a centralized platform for EAFIT University students to find and rate professors based on their teaching quality, course material, and overall learning experience. This platform aims to enhance transparency and facilitate informed decision-making for students when selecting courses and professors. By leveraging user-generated reviews and ratings, Conecta seeks to create a community-driven ecosystem that fosters academic excellence and assists students in maximizing their educational experience.

### 1.2 Scope

- **Product Name**: The software product to be produced is named "Conecta."
- **Functionality**:
  - Providing a searchable database of EAFIT University professors.
  - Allowing students to rate and review professors based on various criteria.
  - Offering a user-friendly interface for browsing and comparing professors.
  - Enabling informed decision-making in course and professor selection.
- **Benefits**:
  - Empowers students with information to make better academic choices.
  - Enhances transparency with access to peer-reviewed professor information.
  - Fosters a community-driven platform for sharing educational experiences.
- **Objectives and Goals**:
  - To establish a comprehensive database of university professors.
  - To facilitate evaluation and comparison of professors.
  - To improve education quality through transparency and accountability.
  - To increase student satisfaction and success in course selection.

### 1.3 Product Overview

#### 1.3.1 Product Perspective

- **System Interfaces**: "Conecta" will interface with EAFIT University's internal systems for managing professor data and user accounts.
- **User Interfaces**: A web-based platform providing functionalities for user registration, professor browsing, and review submission.
- **Hardware and Software Interfaces**: Hosted on standard web servers, using the Django framework and interacting with a PostgreSQL database.
- **Communications Interfaces**: Utilizes HTTP/HTTPS for client-server communication.
- **Memory and Operations**: Standard memory resources for web hosting; requires routine maintenance for smooth operation.
- **Site Adaptation Requirements**: Adapts to EAFIT University's branding and integrates with its authentication systems; includes moderation tools for community guideline enforcement.

#### 1.3.2 Product Functions

- **User Registration and Authentication**: Secure platform access with account creation and sign-in functionalities.
- **Professor Database Management**: Admin tools for profile management and categorization.
- **Professor Profile Viewing**: Detailed professor profiles with academic backgrounds and user reviews.
- **Review Submission and Management**: Constraints to ensure meaningful feedback and moderation tools for content management.
- **Rating System**: A comprehensive rating system for evaluating teaching quality and course material.
- **User Interaction**: Features for engaging with profiles and reviews, including commenting and discussion forums.
- **Search and Filtering**: Advanced search functionality to find professors by various criteria.

#### 1.3.3 User Characteristics

- **Students**: Varied educational levels with general proficiency in web navigation and a need for intuitive platform usability.
- **University Administrators**: Experienced in educational administration, requiring efficient management tools for platform content.

#### 1.3.4 Limitations


a) **Regulatory Policies**
- Compliance with data protection regulations imposed by the university or local privacy laws may limit options regarding data handling, storage, and user consent mechanisms.

b) **Interfaces to Other Applications**
- Integration with existing university systems or databases could impose constraints on data formats, protocols, and security requirements, limiting options for data exchange and interoperability.

c) **Control Functions**
- Requirements for access control, authentication, and authorization mechanisms may limit options for user management, session handling, and role-based permissions.

d) **Quality requirements**
- Quality requirements related to reliability, performance, scalability, and maintainability may limit options for technology stack selection, architectural design, and development methodologies.

e) **Safety and security considerations**
- Security requirements related to user data protection, authentication mechanisms, encryption standards, and vulnerability management may limit options for technology selection, system architecture, and development practices.

f) **University policies**
- Eafit would most likely not appreciate insults and blatant disrespe.ct directed to their teacher on a public website, so there are limitations on what people can write and their actions on the platform.


### 1.4 Definitions

- **EAFIT**: EAFIT University (originally the acronym in Spanish: Escuela de Administración, Finanzas e Instituto Tecnológico, «School of Administration, Finance and Technological Institute») 

- **HTTP**: Hypertext Transfer Protocol is an application protocol for distributed, collaborative, hypermedia information systems that allows users to communicate data on the World Wide Web


## 2. References

### A) Sample Input/Output Formats, Cost Analysis, User Surveys

- **Input/Output Formats**: Profiles for professors, comments, and ratings.
- **Cost Analysis**: Currently no cost; future scalability will prompt cost reevaluation.
- **User Surveys**: Positive initial feedback from potential platform users, including professors and students.

### B) Supporting Information

- **Need for Platform**: Addresses the lack of a comprehensive platform for accessing professor information at EAFIT University.
- **Current Information Sources**: Limited information available on the official EAFIT website.

### C) Problems Solved by the Software

- **User Uncertainty**: Aims to resolve student uncertainty in professor selection by providing access to reviews and ratings.
- **Existing Solutions**: Currently, information gathering is limited to word-of-mouth among students.

### D) Special Packaging Instructions

- **Restrictions**: No special packaging restrictions at this time.
- **Installation Requirements**: As a web-based platform, "Conecta EAFIT" requires no installation, enhancing user accessibility.

**Requirements Consideration**: The information provided in sections A-D is considered part of the requirements for the "Conecta EAFIT" project, ensuring a comprehensive understanding of the project scope, objectives, and user needs.
__
## 3. Specific requirements
### Necessary:

- **Login and registration**: Essential for controlling user access and authentication.
- **Filter results**: Necessary to allow users to find relevant information based on their specific criteria.
- **Access each result**: Essential to allow users to access additional details or more specific information about each result.
### Implementation Free:

- **Rate from 1 to 5 stars**: This requirement focuses on the action to be taken (rating) without specifying how the functionality should be implemented.
- **Provide written reviews**: It states the action (providing reviews) without detailing how the reviews are collected or displayed, allowing flexibility in implementation.
### Unambiguous:

- All elements can be expressed clearly and understandably, so there is no ambiguity in their understanding.

#### 3.1 External interfaces

##### Inputs:

- **Name of item**: User Input
- **Description of purpose**: Allows users to interact with the system by providing data or commands.
- **Source of input**: Entered or selected by the user via the user interface.
- **Valid range, accuracy, and/or tolerance**: Depends on the specific data being inputted; should be validated according to system requirements.
- **Units of measure**: Depends on the nature of the input data.
- **Timing**: Input is provided as needed during user interaction with the system.
- **Relationships to other inputs/outputs**: Inputs may trigger various system responses or actions.
- **Screen formats/organization**: Input fields, buttons, dropdown menus, etc., organized within the user interface.
- **Window formats/organization**: N/A (unless specific to the system).
- **Data formats**: Textual, numerical, date/time, etc., based on the type of data being inputted.
- **Command formats**: If applicable, commands issued by the user should follow a predefined format.
- **End messages**: N/A

##### Outputs:
- **Name of item**: System Response
- **Description of purpose**: Provides feedback, results, or outcomes to the user based on their interactions or queries.
- **Destination of output**: Displayed to the user via the user interface or provided through other channels (e.g., email, file export).
- **Valid range, accuracy, and/or tolerance**: Should accurately reflect the requested information or action performed by the user.
- **Units of measure**: Depends on the nature of the output data.
- **Timing**: Output is generated in response to user actions or system processes.
- **Relationships to other inputs/outputs**: Outputs may trigger further user actions or inform subsequent system behavior.
- **Screen formats/organization**: Result displays, notifications, alerts, etc., organized within the user interface.
- **Window formats/organization**: N/A (unless specific to the system).
- **Data formats**: Structured data formats (JSON, XML, CSV), textual information, graphical representations, etc.
- **Command formats**: N/A
- **End messages**: Success messages, error messages, confirmation messages, etc., provided to the user as necessary.

#### 3.2 Functions

##### Necessary

- The system must allow users to log in with a username and password to access their accounts.
- The system must allow users to register for a new account with a unique username and a valid email address.
- The system must allow users to rate products or services on a scale of 1 to 5 stars.
- The system must provide an admin interface for managing products, users, and orders.
- The system must allow users to add items to a shopping cart for later purchase.
- The system must allow users to filter search results based on various criteria (e.g., price range, category).
- The system must generate an order confirmation email with details of the purchase after a user completes an order.

##### Implementation Free

- The system must provide a search feature that allows users to find specific items without specifying the underlying search algorithm.
- The system must support multiple languages for the user interface without affecting the underlying functionality.
- The system must provide sorting options for search results (e.g., by price, popularity) without specifying the sorting algorithm.
- The system must provide a recommendation feature based on user preferences without specifying the recommendation algorithm.
- The system must support integration with third-party payment gateways without being tied to a specific payment provider.
- The system must allow users to customize their profile settings (e.g., notification preferences) without specifying the user interface design.
- The system must support data encryption for sensitive user information (e.g., passwords, payment details) without specifying the encryption algorithm.

##### Unambiguous

- The system must display an error message if the user attempts to submit a form with invalid input fields.
- The system must generate a confirmation email with a unique verification link when a user successfully registers for a new account.
- The system must display a success message after a user successfully submits a form with valid input fields.
- The system must display a confirmation prompt before processing a user's order to prevent accidental purchases.
- The system must provide real-time updates on the availability of items in the inventory when users add them to their shopping carts.
- The system must display an error message if a user attempts to access a restricted page without proper authorization.

#### 3.3 Usability Requirements

- **Effectiveness**: The system must enable users to complete common tasks, such as searching and purchasing products, within a reasonable time frame and with accuracy.

- **Efficiency**: The system must minimize the number of steps and actions required for users to perform key tasks, such as adding a product to the shopping cart or completing the checkout process.

- **User Satisfaction**: The system must provide a pleasant and satisfying user experience, with intuitive design, clear navigation, and visually appealing elements.

- **Ease of Learning**: The system must be easy for new users to learn, with self-explanatory features, help guides, and tutorials that facilitate familiarity with the platform.

- **Accessibility**: The system must be accessible to users with disabilities, complying with web accessibility standards and providing customization options such as font size adjustments and compatibility with screen readers.

#### 3.4 Performance Requirements

- **Static numerical requirements**:
  - Support about 500 devices simultaneously while running.
  - Support approximately slightly more users than devices while running.
  - Manage the number of teacher profiles including: their detailed information, photo, rating, comments, etc. In addition to the number of student profiles that have been registered.

- **Dynamic numerical requirements**:
  - Support as many teacher profile searches as possible at the same time without affecting performance.
  - Show in real time any change in the information of the different profiles.
  - Compatibility with most popular browsers.
  - The program response time must be less than three seconds.
  - Provide error messages to the user during the interaction facilitating the understanding of the problem.

#### 3.5 Logical Database Requirements
- Information on teachers should include fields for first names, last names, academic titles, areas of specialization and contact details.
- Student comments should capture relevant information, such as the content of the comment, the date, and the score associated with the teacher.
- Information on the academic load of professors should be updated at least once a semester to accurately reflect their scheduling and responsibilities.
- Administrators and academic coordinators must have full access to the database to manage and update teacher and course information.
- Students should have read-only access to faculty and course information to obtain details relevant to their choice of courses.
- The database should include separate entities for teachers, courses and student comments, establishing relationships to associate which teacher each comment belongs to and which course each teacher is associated with.
- Historical records of faculty information, such as changes in academic load, should be retained to allow for retrospective analysis and tracking of developments over time.

#### 3.6 Design Contraints

- Integrate a specific content management system for the presentation of teacher profiles.
- The database that stores teachers' information must comply with data privacy regulations established by local and national legislation.
- The system must keep records of changes in teacher information, maintaining a version history accessible for internal audits.
- Critical system data, such as faculty profiles and student comments, must be regularly backed up in an online repository and be subject to university data retention policies.
- The system must be compatible with the most common web browsers (Chrome, Firefox, Safari, etc.) to ensure a consistent experience for users regardless of the browser they use.
