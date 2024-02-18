Welcome to the Conecta_EAFIT wiki!

<img width="277" alt="image" src="https://github.com/Conecta-EAFIT/Conecta_EAFIT/assets/111206283/5ddfce96-38f6-4d39-8cad-b04cac9bb05c">


# 1 Introduction.

## 1.1 purpose:

The purpose of the "Conecta" project is to provide a centralized platform for university students to find and rate professors based on their teaching quality, course material, and overall learning experience. This platform aims to enhance transparency and facilitate informed decision-making for students when selecting courses and professors for their academic journey. By leveraging user-generated reviews and ratings, Conecta seeks to create a community-driven ecosystem that fosters academic excellence and helps students make the most out of their educational experience.

## 1.2 Scope:

a) The software product to be produced is named "Conecta."

b) "Conecta" will serve as a comprehensive platform designed to assist EAFIT students in finding and evaluating professors. Key functionalities include:

   Providing a searchable database of professors from the university.
   Allowing students to rate and review professors based on methodology, teaching quality, course material, and overall learning experience.
   Offering a user-friendly interface for browsing and comparing professors based on ratings and reviews.
   Enabling students to make informed decisions when selecting courses and professors for their academic studies.

c)

Benefits:
    Empowering students to make informed decisions about their academic choices.
    Enhancing transparency in the educational system by providing access to peer-reviewed information about professors.
    Fostering a community-driven platform where students can share their experiences and insights.
Objectives:
   To create a centralized database of professors across universities.
   To facilitate the evaluation and comparison of professors based on various criteria.
   To improve the overall quality of education by promoting accountability and transparency.
   Goals:
   Increase student satisfaction and success rates by facilitating better professor selection.
   Build a robust community of users actively contributing to the platform through reviews and ratings.

d) This scope aligns with the overarching goal of providing a user-friendly and efficient solution for students to navigate the complexities of university course selection, consistent with the objectives outlined in higher-level specifications.


## 1.3 Product overview:
    ### 1.3.1 Product perspective:

       a) System Interfaces:
          - "Conecta" will interface with the university's internal systems to manage the database of professors. This interface will allow 
          the university to add, delete, and modify professor information as well as handle user management functions such as banning users if 
          necessary.

       b) User Interfaces:
          - The user interface of "Conecta" will be a web-based platform accessible to students. It will provide functionalities for signing 
          in, browsing professors, viewing their backgrounds and specialties, and reading reviews. Additionally, there will be a feature to 
          submit reviews, with the constraint of allowing users to review a professor only once.

       c) Hardware Interfaces:
          - As "Conecta" is a web-based Django project, it will operate on standard web servers and require typical hardware resources for 
          hosting a website. 

       d) Software Interfaces:
          - "Conecta" will be developed using the Django framework, which will interact with the university's internal systems for managing 
          the professor database, at first this will be simulated by a postgressql database made by us. Additionally, it may integrate with 
          authentication systems for user sign-in.

       e) Communications Interfaces:
          - Communication interfaces for "Conecta" will primarily involve HTTP/HTTPS protocols for interaction between clients (students' web 
          browsers) and the server hosting the "Conecta" application.

       f) Memory:
          - Memory requirements will depend on the scale of the application and the expected concurrent user load. However, typical memory 
          resources for hosting web applications should be sufficient.

       g) Operations:
          "Conecta" will operate as a web application, requiring routine maintenance tasks such as backups, updates, and monitoring to ensure 
           its smooth operation. 

       h) Site Adaptation Requirements:
          - "Conecta" will need to be adapted to align with EAFIT University's branding and possibly integrate with existing authentication 
          systems used by the university. Additionally, moderation tools will need to be provided to enforce community guidelines and ensure 
          respectful behavior on the platform, Every user must enter with their eafit mail to ensure security. Plus we are going to use Epik 
          and Eafit color palette.


     ### 1.3.2 Product functions:
       

      1. User Registration and Authentication:
         - Allow users (students) to create accounts or sign in using existing credentials.
         - Implement authentication mechanisms to ensure secure access to the platform.

      2. Professor Database Management:
         - Provide administrators (university staff) with the capability to add, delete, and update professor profiles.
         - Include features for categorizing professors based on departments, specialties, or other relevant criteria.

      3. Professor Profile Viewing:
         - Enable users to search and browse through the database of professors.
         - Display detailed profiles for each professor, including background information, specialties, academic achievements, and courses   
           taught.

      4. Review Submission and Management:
         - Allow registered users to submit reviews for professors they have taken courses with.
         - Enforce constraints to ensure that each user can review a professor only once.
         - Provide moderation tools for administrators to review and manage user-submitted reviews, including the ability to flag 
           inappropriate content.

      5. Rating System:
         - Implement a rating system for users to evaluate professors based on teaching quality, course material, communication, and other 
           relevant factors.
         - Aggregate ratings to generate an overall score for each professor, facilitating comparison and decision-making for users.

      6. User Interaction:
         - Enable users to interact with professor profiles by liking, saving, or sharing them.
         - Allow users to comment on reviews and engage in discussions about professors and courses.

      7. Search and Filtering:
         - Implement robust search functionality, allowing users to search for professors by name, department, specialty, or course.
         - Provide filtering options to refine search results based on user preferences and criteria.


    1.3.3 User Characteristics:
       The intended users of Conecta Eafit are primarily students and university administrators at the University.

      1. Students**:
          - Educational Level: Varied, ranging from undergraduate to graduate students pursuing different academic disciplines.
          - Experience: May have varying levels of experience with online platforms and rating systems.
          - Technical Expertise: Generally proficient in basic computer skills and web browsing. Technical expertise may vary, with some 
            students being more adept at navigating online interfaces than others.
          - Usability Considerations: The platform should be intuitive and easy to use, catering to users with varying levels of technological 
            proficiency. Clear navigation, straightforward interfaces, and user-friendly design elements are essential to ensure accessibility 
            and usability for all students.

      2. University Administrators:
          - Educational Level: Typically possess higher education qualifications, including degrees and professional certifications relevant 
            to their roles within the university administration.
          - Experience: Have experience in managing educational systems, databases, and administrative tasks within a university setting.
          - Technical Expertise: Proficient in using administrative tools and software systems relevant to their roles. They may have advanced 
            technical skills related to database management and system administration.
          - Usability Considerations: The platform should provide efficient administrative tools and functionalities tailored to the needs 
            of university staff. Interfaces should be well-organized and facilitate smooth navigation, allowing administrators to manage 
            professor profiles, user accounts, and platform content effectively.



