# Capstone-Software Requirements Document
### Course: COMPSCI 4ZP6A: Capstone Project
### Members:
Noa Barsky-400142243

Connor Hewick-400129482

Akram Elwazani-400137397

Razi Syed-001431093

Afzal Chishti-40088475

### Instructor: 
Dr. Jacques Carette

### Date: 
2020-10-19

***
# Table of Contents

- [1. Introduction](#1-introduction)
  * [1.1. Document Purpose](#11-document-purpose)
  * [1.2 Product Scope](#12-product-scope)
  * [1.3 Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
  * [1.4 References](#14-references)
- [2. Product Overview](#2-product-overview)
  * [2.1 Product Perspective](#21-product-perspective)
  * [2.2 Product Functions](#22-product-functions)
  * [2.3 Product Constraints](#23-product-constraints)
  * [2.4 User Characteristics](#24-user-characteristics)
  * [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
  * [2.6 Apportioning of Requirements](#26-apportioning-of-requirements)
- [3. Requirements](#3-requirements)
  * [3.1 External Interfaces](#31-external-interfaces)
  * [3.2 Functional Requirements](#32-functional-requirements)
  * [3.3 Quality of Service](#33-quality-of-service)
  * [3.4 Compliance](#34-compliance)
  * [3.5 Design and Implementation](#35-design-and-implementation)
- [4. Verification](#4-verification)
- [5. Risks](#5-risks)
***

# 1. Introduction

## 1.1. Document Purpose

The purpose of this document is to provide a comprehensive description of the Python Learning application from all aspects. This includes the product scope, as in what the application will do and how it will be expected to perform; the purpose, including relevant benefits, objectives, goals; and detailed requirements, from a user interface, software, and hardware perspective. It will therefore lay the framework that the development team will follow, providing critical information pertaining to development, quality assurance, operations, and maintenance, ensuring everyone is on the same page throughout the development life cycle. It will also serve as the basis upon which future product lifecycle decisions are made, including when to add a feature and when to retire one. Ultimately it will minimize overall development time, miscommunication, and errors, and ensure a quality product that satisfies all requirements and is easily maintainable.
 
The intended audience includes the following stakeholders:

Dr. Jacques Carette: 
* Associate Professor, Department of Computing and Software
* Instructor for the 4ZP6 computer science capstone course 
* All deliverables will be determined by, submitted to and graded by him
 
Dr. Kevin Browne:
* Assistant Professor, Department of Computing and Software
* The client who will be overseeing the project and guiding design and development decisions
 
The Development Team:
* Afzal Chishti, Akram Elwazani, Connor Hewick, Noa Barsky, Razi Syed
* The individuals responsible for gathering requirements; designing, developing and documenting the solution; conducting internal and external testing; and prototyping and demoing the application

The Target User:
* The target user base are students at McMaster who are learning to code and taking the CS 1MD3 course. Since there are lots of students around the world taking introductory coding courses, the audience is expected to expand to anyone learning Python. The target user is not of a specific age range nor gender.

## 1.2 Product Scope

The project will result in a Python Learning application version 1.0. It will be a product that tackles the task of educating people and in particular first-year university students in their first programming course. For a majority of students, programming is a new endeavour for them in terms of the knowledge but more importantly also the application of the knowledge. One of the key aspects that students are unable to experience is the act of actually coding numerous programs on their own to test their understanding of a concept. This application is made for the purpose of tackling that issue and giving students, in particular, that opportunity to get the repetition of applying theoretical knowledge they learn in course to solving a problem. 

## 1.3 Definitions, Acronyms and Abbreviations

**AODA**: Accessibility for Ontarians with Disabilities Act

**FIPPA**: Freedom of Information and Protection of Privacy Act

**CI**: Continuous Integration

**CD**: Continuous Delivery

## 1.4 References

https://www.ontario.ca/laws/statute/90f31

https://reactstrap.github.io/components/navbar/

https://skulpt.org/ 

https://material-ui.com/components/lists/

https://www.researchgate.net/profile/Per_Runeson/publication/2383083_Combining_Scenario-based_Requirements_with_Static_Verification_and_Dynamic_Testing/links/00b7d52306ee7d77a9000000/Combining-Scenario-based-Requirements-with-Static-Verification-and-Dynamic-Testing.pdf

https://www.guru99.com/static-dynamic-testing.html

# 2. Product Overview

## 2.1 Product Perspective

The application is a new, self-contained product that tackles the task of educating people about basic programming concepts in Python. For a majority of students, programming is a new endeavour for them in terms of the knowledge but more importantly also the application of the knowledge. One of the key criteria that students are unable to experience and get a feel for in the course is the act of actually coding numerous programs on their own to test their understanding of a concept. This application is made for the purpose of tackling that issue and giving students in particular that opportunity to get the repetition and opportunities of applying theoretical knowledge they learn to solving a problem.

## 2.2 Product Functions

The major function would be to dynamically recommend a problem to the user based on their prior experience regarding the problems they solved. However, users should also be able to just choose a problem from the problem set as well. In addition, when users are solving a problem they have multiple options in addition to solving the problem like reading a summary of the concepts the problem covers and being able to change the difficulty of the problem to an easier or more difficult problem on the same set of topics. The main feature of the application that makes it different from the countless other resources for Python learning is the recommendation of a problem. This in addition with the help that will be provided for each problem makes the application of the knowledge more difficult but ensures the users have a good grasp on the topic.

## 2.3 Product Constraints

The product while it works with almost all web browsers is tailored to work with Chrome version 86, Safari version 13, Firefox version 81 and Edge version 86. Furthermore, it would be made to fit the criteria of having high usability by ensuring high availability as well as the ability to customize views at specific points. In addition, it would have to meet the standards of the FIPPA and AODA. Furthermore, some more constraints would be to ensure this product is an open-source product that can be used and added to by anyone in the future.

## 2.4 User Characteristics

The major user class that would use this product would-be students. Students would be the class for users whose purpose is to learn Python and its concepts through the solving of problems. Students can use this to identify their problem areas and can then focus on those specific areas to ensure they have a good understanding of the topic. Since this is an open-source project, there will be few other user classes whereas, with similar sites such as Hackerrank and Leetcode, companies such as Google, Microsoft, Amazon could be a user class that utilizes the product for the interviewing process. In this case, the only other major user class could be an administrator who is in charge of adding new problems and tutorials to the site. 

## 2.5 Assumptions and Dependencies

The project has numerous assumptions and dependencies. Some of the assumptions would be that the price of hosting the site can fit the budget which has since been resolved as the team has been able to use AWS free tier and will continue to do so for the course of the year. The lack of containerization could have resulted in operating system issues when sharing the code as the entire team isn’t on the same operating system however that has since been resolved since the product is now being bundled in a container prior to deploying on AWS. Some dependencies would be using a pre-built Python IDE such as Skulpt that Dr.Browne brought to our attention as building a Python IDE would be a project by itself and would then result in the features of the product being severely reduced. After some research, the team has decided to move forward with using Skulpt as our in-built Python IDE for the application. Another assumption that could come back to cost us is our lack of planning out the estimates for how long certain tasks take as well as how busy the team will be at certain points which can negatively impact the amount of work they are able to put into the project. Another assumption is that when we are able to implement some CI/CD tools to ensure that the changes we make will not break the website. Breaking of the master branch for the site can be rather costly and has to be something that is caught early on in our process. Due to the importance the team placed on CI/CD being setup, it has been setup with CircleCI after much research and discussion to ensure that errors are caught as early as possible.

## 2.6 Apportioning of Requirements

This is not applicable to this project.

# 3. Requirements

## 3.1 External Interfaces

### 3.1.1 User interfaces

Introduction:

This section will cover all aspects of user interface design, technologies, requirements, and design decisions. The user interface will be divided up into the site’s different webpages, then those webpages will be broken down into reusable React.js (React) components. Since none of us are UI designers we will be using components from the popular Ant React library. Using pre-made React libraries will allow for a professional-looking site without re-inventing the “design wheel”. While actual implementation and in-depth designs are not included in this document there are wireframe diagrams to provide a rough idea of what the site will look like.

Interface Between User and Product:

The Python Practice Engine will be an online platform. Since it is a web application users will interface with it through a browser. As a result, the site needs to be compatible with the following browsers: Google Chrome, Safari, Firefox, and Microsoft Edge. While Internet Explorer is not yet at end-of-life it will be in a few months and therefore it is not worth making the site compatible with it. Since the site will have an in-browser IDE users will predominantly be accessing the site through a Desktop computer rather than a mobile phone. Although the dynamic aspect of the website allows for the IDE to fit on smaller screens as well as inputting code, the remainder of the design of the application will not be optimized for smaller screens. As well, this site is intended to be used by students who are learning Python for the first time, so users should be comfortable using web browsers and computers in general. While there is an assumed level of technical skills the site should still be easy and intuitive to use.

Usability requirements:

_Outlined below are some usability requirements alongside their informal definition. Beneath each category of requirements are features that will be found in our capstone project._

* **Learnability**: How quickly the user can pick up how to use the site
  * There will be relatively few features, so users will only need to learn how to use the in-browser IDE
  * The IDE will follow a similar design to popular IDE’s like Eclipse and Visual Studio. There will be a play button at the top, the code will run, and then there will be a success message if all cases have passed or an error message if cases fail or there are compilation errors.
  * After completing one question it will become clear how to navigate the site because all questions will follow the same workflow. The workflow will roughly be: write code -> compile code -> see if test cases pass -> move onto next question or re-try the current one. 
* **Accessibility**: How accessible is the site for users with disabilities.
  * Using alternate text for any images displayed
  * Assure the UI is responsive, so users which larger to smaller screen settings can still use and read the site
  * Making colours high-contrast, so users with visual impairments can see easily read the text displayed
  * Making the IDE window resizable
  * Enabling ARIA labels, so users with screen readers can navigate the site
  * Error Tolerance: Assuring that there are minimal errors within the site and the site fails gracefully
  * Assuring that any potential failures are accounted for and the error message is detailed so that users can understand that it is the site that failed, not them. 
* **Subjective satisfaction**: How nice is the site to use?
  * Using pre-made React libraries will make the site look and feel professional. Ant was made by professional designers and teams, so it meets modern web design standards. It will make the site feel legitimate and modern.
  * There will be fun and encouraging messages whenever a user moves on to the next question, so the site is fun to use and feels like a game.
* **Functionality**: What the application can do
  * Compile Python code and run test cases
  * Have a list of Python questions users can do in which the help is tailor made for the problem 
  * Recommend an appropriate problem for user
  * Have a concept graph to represent which questions need to be completed before the user can move onto the next concept

**Convenience requirements**: 

* User accounts
* Showing a user’s progress, (i.e. where they are in the concept graph)
* Having an admin view where Dr. Browne can 
  - Upload new questions through a UI rather than having to manually add new questions to the database
  - Add new concepts through UI

**React**:

To build the front-end or the user interface we will be using React.JS. React has become the standard web framework for creating reusable web components. The amazing thing about React is that developers are able to create their own React libraries reuse components rather than copying and pasting HTML to recreate the same component. While we will be using external libraries there will be a lot of customization, so in the end, we will create our own library of React components that are a mix of external components and customized components. 

**React Libraries**:

We will be using the Ant Design Library and the react-router-dom library. Using a mix of these two libraries will allow us to customize the design while still keeping it consistent and easy to navigate around. Also using Ant’s grid layout will assure that the design is responsive.  

_Software components_:

<ins>Web Pages</ins>:

_Below we have outlined the different pages that our site will contain. Each page has a description, a diagram of what it might look like, and its purpose._
 
<ins>Landing Page</ins>:

**Description**: 

The landing page will be the first page a user sees when they navigate to the site. It will have a simple welcome message, a description of the site, and a place where users can login or register. 
 
**Purpose**:

The landing page will be the very first page users see when they visit the site, so it’s important that it contains a blurb about what the site is and why users should sign up for it. It should also draw users to the signup button so that they start using the site.

**Diagram**:
![LandingPage](https://user-images.githubusercontent.com/8367234/99606481-d8fb7e00-29d7-11eb-9865-7d1a12330ec8.png)

<ins>Login Page</ins>:

**Description/Purpose:**
The login page is what a user will see when they click the login button. It will allow users with accounts to sign in.
 

**Diagram**:
![Login Page](https://user-images.githubusercontent.com/8367234/99606484-d9941480-29d7-11eb-93df-d209348025ee.png)

<ins>Registration Page</ins>:

**Description/Purpose:**
This is the page users are directed to when you click sign-up and it will allow users to create an account. There is also a signup button on the login page, so users can make an account if they don’t have one yet. Furthermore, there is a forgot password button that can be used in the scenario to reset the password for a particular existing user.

**Diagram**:
![RegistrationPage](https://user-images.githubusercontent.com/8367234/99606490-da2cab00-29d7-11eb-9a9e-462025bfd477.png)

<ins>Account Landing Page</ins>:

**Description**: 
This is the page users will see when they log into their account. It will be personal to each account based on the progress they have made through the questions. 
 
**Purpose**:
This is a landing page that provides users with quick shortcuts to questions they need to do next, tutorials, and other resources.

**Diagram**:
![AccountLandingPage](https://user-images.githubusercontent.com/8367234/99606478-d862e780-29d7-11eb-9044-9a10f2ec93f7.png)

<ins>Questions homepage</ins>:

**Description/Purpose:**
This will be a page that has a link to all the questions available on the site. The questions will be categorized by the topic they cover and go in order from easiest to hardest.

**Diagram**:
![QuestionsHomepage](https://user-images.githubusercontent.com/8367234/99606489-da2cab00-29d7-11eb-8741-5fef6740f202.png)

<ins>In-Browser/IDE</ins>:

**Description/Purpose:**
This is the in-browser Python IDE. It compiles Python code that is written in the text-editor portion. We will be using the plugin-in Skulpt to implement this in-browser IDE. This page will also run the test cases to see if the question passes. On the left of the text editor, there will be a box that shows the question and to the right, there will be a tutorial on the topic to help users. 

**Diagram**:
![ProblemPage](https://user-images.githubusercontent.com/8367234/99606487-d9941480-29d7-11eb-8995-0f5a7c539b19.png)

**React Components**:

_Outlined below are some of the React components that will be used across the site for different pages. It’s important to mention this because these React components will come together to create the React pages._

_Question_:

**Description**:
The question component will be used whenever a question is clicked, it still displayed the question title and description. 

![Question](https://user-images.githubusercontent.com/8367234/99606488-d9941480-29d7-11eb-8455-719202f7b622.png)

_Navbar_:

**Description**:
The navbar component will be used across the site. It makes sense to make it a component since it will make it more reusable. We will be using the pre-made navbar (menu component) from AntReact.JS, and each tab on the navbar will be wrapped in a react-router NavLink component.

![Navbar](https://user-images.githubusercontent.com/25377291/104536004-392c2c00-55e5-11eb-8fdb-605374c08988.png)

Source: https://ant.design/components/menu/#components-menu-demo-horizontal

_In-Browser IDE_:

**Description**:
We will be using Skulpt which is an in-browser Python interpreter. Creating a new Python interpreter for the browser from scratch is a project within itself, so it makes the most sense to utilize tools that have already been made. 


![IDE](https://user-images.githubusercontent.com/8367234/99606480-d8fb7e00-29d7-11eb-8f9d-920207ea9255.png)

Source: https://skulpt.org/

_Lists_:

**Description**:
There will be lots of list-like components throughout the site, so it is important to pick a list component to be used throughout. Using the same React components throughout is very important to maintaining a persistent design.

![Lists](https://user-images.githubusercontent.com/25377291/104537550-29faad80-55e8-11eb-909b-4f7cc793d280.png)

### 3.1.2 - Hardware Interfaces
Since this is a web-based application it is portable and not hardware dependent. 

### 3.1.3 - Software Interfaces
**Databases:**

We will be using a relational database to store data about: user accounts (passwords, usernames, and emails), questions, tutorials, and any other writing on the site. The database we will be using in MySQL 8.0.21. MySQL is open-source and many members of the group have experience with it. As well, it is very popular, so there are lots of online resources and integrates well with Node.JS and Amazon Web Services. Database endpoint: db-pythonlearning.c6yi2fa1chsl.ca-central-1.rds.amazonaws.com 

**Python:**
The in-browser IDE will only support Python since users will be students learning Python. Only versions of Python3 will be supported because Python2 has officially reached end-of-life. 

**API's:**
_In order to keep our application more organized, each API will do one thing and fetch one set of data. These four API’s are a preliminary outline of the potential API’s needed._
* User data API: An API that fetches data from the Users table, including verifying a user has an account and adding new users when they register. 
* Content API: An API that fetches all the content for the landing page and any other blurbs.
* Tutorial API: An API that fetches all the data for the tutorials on the site. Code reference: https://github.com/Python-Practice-Engine/src/blob/main/back-end/index.js#L55 
* Question API: An API that fetches all the data for the questions, including the question description, the question’s test cases, and any other information pertaining to the question.  Code reference: https://github.com/Python-Practice-Engine/src/blob/main/back-end/index.js#L33
  - Would entail some specific question api to the questions database such as 
    - retrieving an easier question for same concept 
    - Retrieving a tougher question for same concept
    - Filter questions based on concepts
    - Filter questions based on concepts and difficulty

**Tools:**
Below are some of the tools that will be used throughout the project.
- React.JS
- Node.JS
- MySQL
- Skulpt
- Github

## 3.2 Functional Requirements

| ID:FR-1 | Type: Functional |
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to match an interaction in the “Questions” menu with the correct response. |
| **Rationale:** | Without the ability to do so the user would not be able to properly interact with the difficulty-adjustment functionality of the system. |
| **Fit Criterion:** | When the user interacts with the “Questions” menu, the system takes the input and determines the appropriate action to be done and response to be shown back to the user.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/QuestionsCollapse.jsx |

| ID:FR-2 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to match an interaction in the “Code”/”IDE” screen with the correct response. |
| **Rationale:** | Without the ability to do so the user would not be able to write their answer to the system provided question. |
| **Fit Criterion:** | The “Code” screen should not only allow the user to type out the program solution, but also give them the ability to execute that code and display the results in the “result” screen. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/Skulpt.jsx |

| ID:FR-3 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to match an interaction in the “Help” screen with the correct response. |
| **Rationale:** | Without the ability to do so the user would not be able to select the concept with which they require further explanation or assistance. |
| **Fit Criterion:** | The system should take the user’s input and determine which of the displayed concepts, related to the programming problem, they require further help with. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** |  |

| ID:FR-4 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must provide a Python programming question/problem to the user. |
| **Rationale:** | Without the ability to do so the system would not be able to function, as its primary purpose is to teach the user the Python programming language through continuous practice. |
| **Fit Criterion:** | The system should be able to display the current problem it is expecting a result for in the “Question” screen for the user to view.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/IDE.jsx#L97-99 |

| ID:FR-5 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to grade the difficulty of its questions/problems. |
| **Rationale:** | This operational requirement is fundamental for the self-adjustment portion of the system, without the ability to do so it would be unable to adjust the difficulty of the problems to the user’s skill level. |
| **Fit Criterion:** | An internal grading scheme, based upon the difficulty of the problem. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** |  |

| ID:FR-6 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to grade the skill of the user’s response to a given problem. |
| **Rationale:** | This operational requirement is fundamental for the self-adjustment portion of the system, without the ability to do so it would be unable to determine the user’s skill level. |
| **Fit Criterion:** | An internal grading scheme, based upon the concept graph and other internal logic.|
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** |  |

| ID:FR-7 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to evaluate the user’s skill level.  |
| **Rationale:** | Without the ability to determine the user’s skill level, the system would be unable to determine the difficulty of the next problem. |
| **Fit Criterion:** | An internal grading scheme, based upon all the user’s previous solutions grades. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** |  |

| ID:FR-8 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to match the overall user’s skill level with the appropriate difficulty of the next problem to be provided. |
| **Rationale:** | This is the fundamental self-adjustment component of the system, without it it would be unable to gradually increase the user’s understanding of the concepts. |
| **Fit Criterion:** | A mapping correlation between the user’s evaluated skill level and the difficulty grade of the problems it has at its disposal.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** |  |

| ID:FR-9 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to create a program solution to the provided problem. |
| **Rationale:** | Without the ability to do so the practice problems provided would not be answerable by the user.  |
| **Fit Criterion:** | A basic Python IDE centred on the “Code” screen. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/IDE.jsx |

| ID:FR-10 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to execute a program solution to the provided problem. |
| **Rationale:** | Without the ability to do so the user would be unable to test their solution. |
| **Fit Criterion:** | A Python interpreter to execute the code.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/Skulpt.jsx#L70-L107 |

| ID:FR-11 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to commit a program solution to the provided problem. |
| **Rationale:** | Without the ability to do so the system would be unable to evaluate the validity of the solution. |
| **Fit Criterion:** | A Python interpreter to execute the code coupled with some mapping of the given solution to the expected answer.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/Skulpt.jsx#L109-L156 (Work-In-Progress) |

| ID:FR-12 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to determine whether the user’s program solution is a valid solution to the problem it provided.  |
| **Rationale:** | Without the user would be unable to determine whether their solution is correct, which would impede their ability to learn through the practice.  |
| **Fit Criterion:** | Some internal mapping between the result of the solution’s execution to an expected correct answer for the problem. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/Skulpt.jsx#L109-L156 (Work-In-Progress) |

| ID:FR-13 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to prompt the system for help in the “Help” screen. |
| **Rationale:** | Allows the user to seek aid when stuck in a specific problem, or seek aid in understanding the relationship between a programming concept and the current problem.  |
| **Fit Criterion:** | Buttons within the “Help” screen, labelled with relation to a concept used in the current problem. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

| ID:FR-14 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to provide the correct tutorial for the prompted help. |
| **Rationale:** | Allows the user the ability to view their sought aid/help with the specific concept they need help in. |
| **Fit Criterion:** | A pop-up with the provided tutorial for the concept within. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/TutorialContent.jsx |

| ID:FR-15 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to generate hierarchy map or graph the programming concepts of Python. |
| **Rationale:** | Without this structure grading, the difficulty of the problem and the user’s solution would not be able to be correlated to each other, used in self-adjustment.  |
| **Fit Criterion:** | An internal structure to scale the difficulty of the problem as well as behave as a hierarchy for the concepts used in the problem and user solution. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** |  |

| ID:FR-16 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to display the results of the user’s solution to the “Result” screen.  |
| **Rationale:** | Without the ability to do so the user would be unable to personally test their solution. |
| **Fit Criterion:** | A mapping between the execution of the user’s solution to a command-line interface in the “Result” screen. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/Skulpt.jsx#L28-L35 |

| ID:FR-17 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to manually adjust the difficulty of the problems being provided by the system.   |
| **Rationale:** | Provides the user with personal customizability. |
| **Fit Criterion:** | A toggle/counter that can be incremented or decremented, which represents the difficulty setting that the system has assigned to the current problem. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/Skulpt.jsx#L174-L194, https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/IDE.jsx#L74-L82 |

| ID:FR-18 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to see all programming concepts related to the current problem.   |
| **Rationale:** | Provides the user with an overview of the current question. |
| **Fit Criterion:** | Labels listed/graphed in the “Help” screen. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | https://github.com/Python-Practice-Engine/src/blob/main/front-end/src/components/TutorialContent.jsx |

### 3.2.1 Requirements Out of Scope

| ID:FR-19 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to create an account. |
| **Rationale:** | Without the ability to do so an individual user would not be able to track their progress across site visits or after they close the tab. |
| **Fit Criterion:** | The system must store user information: username, password, progress, etc.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

| ID:FR-20 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be allowed to log in to their accounts if they wish to. |
| **Rationale:** | Without the ability to do so the user would not have access to their progress.  |
| **Fit Criterion:** | A simple login screen, which takes the user input, username and password, and has the system retrieve their account.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

| ID:FR-21 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The user must be able to logout of their account. |
| **Rationale:** | Without the ability to do so the user would be unable to switch accounts on a given device.  |
| **Fit Criterion:** | A logout button within the user interface.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

| ID:FR-22 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to retrieve the user’s information on the profile screen. |
| **Rationale:** | Without the ability to do so the user would be unable to access their progress and information. |
| **Fit Criterion:** | The system accesses and retrieves internal data for the user.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

| ID:FR-23 | Type: Functional|
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to display the user’s information on the profile screen. |
| **Rationale:** | Without the ability to do so the user would be unable to view their progress.  |
| **Fit Criterion:** | The system formats and displays the retrieved account’s information. |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

| ID:FR-24 | Type: Functional |
| -----------| --------- |
| **PUC:** N/A | **Originator:** Akram Elwazani |
| **Description:** | The system must be able to store user accounts.  |
| **Rationale:** | Without the ability to do so the user would be unable to login or view their progress, making account creation pointless. |
| **Fit Criterion:** | Accounts and account information must be stored in a database for retrieval in other functional requirements.  |
| **Priority:** | **Supporting Material:** N/A|
| **Code Reference** | |

## 3.3 Quality of Service
### 3.3.1 Performance Requirements

**Speed and Latency**
| ID:PR-1 | Type: Non-functional Requirements (Speed and Latency)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | The responsiveness of the menu is no greater than 3 seconds when transitioning from one web page to another. |
| **Rationale:** | Having input delay on a menu slows down the effective learning rate of the user. |
| **Fit Criterion:** | Use in-app logging to measure the amount of time to serve the desired web page. |
| **Priority:** | High |

| ID:PR-2 | Type: Non-functional Requirements (Speed and Latency)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | No end-to-end response time of a given API should exceed 3 seconds. |
| **Rationale:** | Having a response delay slows down the effective learning rate of the user. |
| **Fit Criterion:** | Use in-app logging to measure the response time of API. |
| **Priority:** | Medium |

| ID:PR-3 | Type: Non-functional Requirements (Speed and Latency)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | The input delay of the integrated python interpreter should not exceed 5ms. |
| **Rationale:** | Having input delay on a menu slows down the effective learning rate of the user. |
| **Fit Criterion:** | Use in-app logging to measure the delay of the python interpreter. |
| **Priority:** | Medium |

| ID:PR-4 | Type: Non-functional Requirements (Speed and Latency)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Queries to databases to retrieve question data and tutorial data should not exceed 3 seconds in response time. |
| **Rationale:** | Having a response delay slows down the effective learning rate of the user. |
| **Fit Criterion:** | Use in-app logging to measure the query response time. |
| **Priority:** | Medium |

| ID:PR-5 | Type: Non-functional Requirements (Speed and Latency)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Internal functions and processes (e.g. grading process) should not take more than 5 seconds to execute and complete in between sample questions. |
| **Rationale:** | Having a response delay slows down the effective learning rate of the user. |
| **Fit Criterion:** | Use in-app logging to measure the executing function time. |
| **Priority:** | Low |

**Precision or Accuracy**
| ID:PR-6 | Type: Non-functional Requirements (Precision or Accuracy)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Output captured by the python interpreter must be a sequence of ASCII characters. |
| **Rationale:** | The output will be compared to a stored value so the output must be readable for the comparison. |
| **Fit Criterion:** | Store output in a String object. |
| **Priority:** | Medium |

| ID:PR-7 | Type:  Non-functional Requirements (Precision or Accuracy)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Comparison of code output and stored correct answers are considered equal by means of comparing as string values. |
| **Rationale:** | To ensure only true correct answers are marked as correct and avoid any false sense of learning. |
| **Fit Criterion:** | Use the string value comparison method. (Note: do not use reference comparison.) |
| **Priority:** | Medium |

| ID:PR-8 | Type:  Non-functional Requirements (Precision or Accuracy)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | The clickable button area must be exactly the size of the button’s displayed border. |
| **Rationale:** | So the user doesn’t experience unexpected actions and transitions. |
| **Fit Criterion:** | Use React components existing on click event handler. |
| **Priority:** | High |

**Robustness or Fault Tolerance**
| ID:PR-9 | Type: Non-functional Requirements (Robustness or Fault Tolerance)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | When an error is thrown to the user the error code should be displayed along with a meaningful description of the error. |
| **Rationale:** | A meaningful description can indicate to a user if the error was thrown on the client-side (for them to possibly fit) or server-side. |
| **Fit Criterion:** | When using throw statements in code, include a description of the context the error was thrown in. |
| **Priority:** | High |

| ID:PR-10 | Type: Non-functional Requirements (Robustness or Fault Tolerance)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Commands executed in the python interpreter do not crash and freeze the functionality of the interpreter. |
| **Rationale:** | If the interpreter cannot handle a set of commands the user will be more inclined to use a system interpreter instead of the app. |
| **Fit Criterion:** | Use a ping to detect the responsiveness of the python interpreter. |
| **Priority:** | High |

| ID:PR-11 | Type: Non-functional Requirements (Robustness or Fault Tolerance)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | In the result of a crash, users completed problems and progress is not lost. |
| **Rationale:** | If previously completed you have learned the concept and that real learning progress is not lost if the app crashes. |
| **Fit Criterion:** | Save/upload user progress to the data store after a problem is completed successfully. |
| **Priority:** | High |

| ID:PR-12 | Type: Non-functional Requirements (Robustness or Fault Tolerance)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Services should be stateless |
| **Rationale:** | Enables resiliency, and ability for any service instance to execute any task |
| **Fit Criterion:** | All information for another service call should be included in payload |
| **Priority:** | High |

**Capacity:**
| ID:PR-13| Type: Non-functional Requirements (Capacity)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | IDE syntax highlighting |
| **Rationale:** | Ensures that user is aware if their code has any syntactical errors |
| **Fit Criterion:** | Highlighting for valid conditionals, variables, loops should all be different |
| **Priority:** | High |

| ID:PR-14 | Type: Non-functional Requirements (Capacity)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | The system should allow exactly one user to be signed in at a given time on a given device. |
| **Rationale:** | The purpose of the app is directed towards independent learning and not group learning. |
| **Fit Criterion:** | Use in-app logic to track the state and if a user is signed in or not. |
| **Priority:** | Very high |

**Scalability and Extensibility:**
| ID:PR-15 | Type: Non-functional Requirements (Scalability and Extensibility)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Increasing the cloud resources behind the app should not lower the performance of the app. |
| **Rationale:** | The reason to allocate more resources is for improved performance. |
| **Fit Criterion:** | Compare response times pre and post resource upgrade. |
| **Priority:** | Very high |

| ID:PR-16 | Type: Non-functional Requirements (Scalability and Extensibility) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Ability to add features and functionality as React components. |
| **Rationale:** | As development cycles happen the goal is to increase the functionality and features of the app. |
| **Fit Criterion:** | Through component-based design and natural architecture of React. |
| **Priority:** | Very High |

**Longevity:**
| ID:PR-17 | Type: Non-functional Requirements (Longevity)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Ability to stay open on a web page for at least 2 hours straight. |
| **Rationale:** | Labs during 1MD3 may be 2 hours long so the app should last the entire lab. |
| **Fit Criterion:** | Measure elapsed time through in-app logging. |
| **Priority:** | High |

### 3.3.2 Security Requirements
| ID:SR-1 | Type: Non-functional Requirements (Security)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Commands executed in python interpreter cannot access system files on the user’s machine. |
| **Rationale:** | The app is browser-based and has no business interacting with the user’s system. |
| **Fit Criterion:** | Use standard security conventions. |
| **Priority:** | Very high |

| ID:SR-2 | Type: Non-functional Requirements (Security)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Stored user data can only be accessed through our own backend through a secure connection. |
| **Rationale:** | So unauthorized personnel cannot obtain user data. |
| **Fit Criterion:** | Use standard security conventions. |
| **Priority:** | Very high |

| ID:SR-3 | Type: Non-functional Requirements (Security) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | User data shall not be sent over HTTP without encryption. |
| **Rationale:** | To prevent data from being stolen unauthorized users intercepting packets. |
| **Fit Criterion:** | Encrypt data before building and sending any API calls over HTTP. |
| **Priority:** | Very high |

### 3.3.3 Reliability and Availability Requirements
| ID:RAR-1 | Type: Non-functional Requirements (Reliability and Availability)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | The system should be available to public users unless it is scheduled downtime for maintenance. |
| **Rationale:** | The system should only be unavailable if it is intentionally made unavailable. |
| **Fit Criterion:** | Use hosting service to ensure full availability. |
| **Priority:** | High |

| ID:RAR-2 | Type: Non-functional Requirements (Reliability and Availability)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Any errors or crashes fatal to the system should be repaired by shutting down and restarting each service. |
| **Rationale:** | Turning it off and back on again is go-to troubleshooting. |
| **Fit Criterion:** | Services startup in a safe state and perform health checks. |
| **Priority:** | High |

### 3.3.4 Operational and Environmental Requirements

**Release Requirements**
| ID:OER-1 | Type: Non-functional Requirements (Release)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | The app should be supported using recent versions of Google Chrome, Safari, Firefox, and Microsoft Edge. |
| **Rationale:** | Support the most popular browser to coincide with availability goals. |
| **Fit Criterion:** | Check the users running version of browser.|
| **Priority:** | Very high |

**Expected Physical Environment**
_There is no expected physical environment for this project._

**Adaptability Requirements**
| ID:OER-2 | Type: Non-functional Requirements (Adaptability)|
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | Ability to update the python interpreter to the newest version available. |
| **Rationale:** | Updates to programming language happen and the integrated interpreter must update with that to stay relevant. |
| **Fit Criterion:** | Compare Python interpreter version against the most recent stable version. |
| **Priority:** | High |

**Cultural Requirements:**
| ID:CR-1 | Type: Non-functional Requirements (Cultural) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | The application must not purposefully offend/discriminate against any cultural or religious group |
| **Rationale:** | No cultural or religious group should be offended or discriminated against |
| **Fit Criterion:** | Controversial content is not used nor displayed to the players |
| **Priority:** | High |

## 3.4 Compliance
| ID:CO-1 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | The website shall adhere to all requirements of the Accessibility for Ontarians with Disabilities Act (AODA) by meeting the WCAG 2.0 Level AA guidelines |
| **Rationale:** | Must be followed or else face legal action |
| **Fit Criterion:** | The websites must follow the guidelines imposed by WCAG 2.0 Level AA |
| **Priority:** | Very high |

| ID:CO-2 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Any and all personal information that is stored will comply with “Freedom of Information and Protection of Privacy Act” (FIPPA), this is Ontario-focused would change to have to allow GDPR, CCPA and more in the case the website is accessible to global users |
| **Rationale:** | Must be followed or else some legal actions or fines may be taken |
| **Fit Criterion:** | All standards are followed |
| **Priority:** | High |

| ID:CO-3 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Shall adhere to standards set by the professors and the teaching assistant |
| **Rationale:** | The university, professor and teaching assistants expect these standards to be followed.  |
| **Fit Criterion:** | All standards are followed |
| **Priority:** | High |

| ID:CO-4 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Comply with all terms and conditions of the Creative Commons license |
| **Rationale:** | Any entity that does not comply with the terms and conditions of the Creative Commons license is subject to legal action |
| **Fit Criterion:** | The project follows all terms and conditions outlined by the Creatives Commons License guidelines |
| **Priority:** | High |

| ID:CO-5 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Adhere to all terms and conditions set out by the course and McMaster University’s Academic Integrity regulations |
| **Rationale:** | The conditions and terms set by McMaster must be satisfied to ensure successful completion of the course |
| **Fit Criterion:** | The project follows all terms and conditions outlined by McMaster and the course |
| **Priority:** | Very high |

| ID:CO-6 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Adhere to all terms and conditions set by the supervisor, Dr.Browne |
| **Rationale:** | To meet the goals of the client/supervisor is the sole reason the product is being created |
| **Fit Criterion:** | The product meets the goals of the supervisor |
| **Priority:** | Very High |

| ID:CO-7 | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | Adhere to all terms and conditions set by third-party products (Sculpt IO, frameworks, etc) |
| **Rationale:** | Third-party assets can have various requirements to use them in projects |
| **Fit Criterion:** | The product will follow all terms of usage and referencing for third party products |
| **Priority:** | High |

## 3.5 Design and Implementation
### 3.5.1 Installation
No installation, in particular, is required for using the application since the end goal would be to have a publicly accessible website. The website will be best supported on certain browsers and such as Chrome, Safari, Firefox and Edge. In addition, the site will be best supported on particular versions of the browser. Some particular constraints would be to ensure that users have a decent Wi-Fi connection though the site won’t require an extreme amount as there will be little to no streaming. 

### 3.5.2 Distribution
The distribution will not be an issue for this particular project as the site will be hosted on servers.

### 3.5.3 Maintainability
The first maintenance requirement would be to ensure that code is organized with separation of backend and frontend. Some attributes that would be paramount in retaining high maintainability would be to ensure modularity, readability and standardization across the board. 

### 3.5.4 Reusability
One of the best advantages of using React will be the fact that components can be reused quite easily throughout the site. In addition, with web development, there are tons of online resources and examples that can be drawn on as a source of inspiration or as a base foundation for the project. 

### 3.5.5 - Portability
Portability will not be an issue in this case since the website will be hosted on a publicly accessible URL. 

### 3.5.6 Cost
The main cost would entail the price of hosting the site. This will be taken care of by the supervisor and excluding that, there will not be any additional costs.

### 3.5.7 Deadlines

| Tasks | Date | Components |
| ----- | ---- | ---------- |
| Requirements Doc | Oct-19 | Software Requirements Spec |
| Problem set Part 1 | Oct-24 | Create a database and add problems to it as well as their solutions |
| Prototype | Oct-28 | Develop basic working demo with a couple of problems and problem page |
| Concept Map Part 1 | Nov-8 | Define the concept map structure and add some basic concepts to it |
| Design | Nov-18 | Complete home page with links to get to problems page |
| Problem difficulty assessment Revision 1 | Nov-26 | Create an algorithm for assessing the difficulty of problem |
| Prototype 2.0 | TBA | Develop a home page with problems that have a difficulty level|
| Account login | Dec-30 | Backend and frontend complete to allow users to login |
| Dynamic difficulty adjustment | Jan-5 | Program a dynamic difficulty adjustment that analyzes users past results and chooses a problem based on their prior experiences |
| Problem set Part 2 | Jan-11 | Create questions for every concept as well as their solutions |
| Concept Map Part 2 | Jan-17 | Concepts map been fleshed out, added to include basic programming concepts |
| Concepts definition | Jan-30 | Create videos or pages describing programming concepts (loops, recursions, data structures, etc.)|
| Step by step walkthrough | Feb-8 | Show step by step walkthrough for problems by breaking down solutions for the problem |
| Code freeze | Mar-3 | All features and code to go in now |
| System Testing | Mar-8 | Test the whole system to find bugs |
| Bug Fix | Mar-27 | Fix bugs and issues with the product |
| Showcase Slides | Apr-3 | Complete slides and work distribution for showcase |
| Showcase | Apr-8 | Present at showcase |
_dates are an estimate and are expected to change throughout the course of the year_

# 4 Verification
The operational requirements of the system fall into one of two categories, they are either 1) internal or 2) external. That is to say, the results of the requirements are either largely viewable by the user or invisible to the user. Internal functional requirements can only be verified to have successfully met their “Fit Criterion” by mock testing, whereas external requirements will be largely tested the standard way using unit testing. Other variations of testing will focus less on functionality and more on quality, such as performance. More details on how the unit and mock testing, as well as other forms of testing, will be performed are listed below: 
- **Unit testing:** We will use Unit testing frameworks like JUnit to test portions of our code. Unit testing will also be used to assure that no new code breaks previous functionality
- **Mock testing:** Using libraries like Jest we can mock the behaviour of API’s to validate they return the data we expect when called
- **Event testing:** Use system logging to test that React component events and transitions are handled properly.
- **Performance testing:** Use in-app logging or performance metric library to realize non-functional requirements of speed and latency.
- Will ensure that product is developed in a test-driven approach ensuring that static verification is done from the beginning
  * Static verification is useful for proving the correctness of the program
  * Testing is done without testing on application-level but by an assessment of code and documentation
- As the deadline approaches will have code freeze for a couple of days to do dynamic testing
  * Dynamic testing is useful for finding faults and bugs
  * Checks functional behaviour of the system, also commonly referred to as validation testing

# 5 Risks
One major risk would be creating an inappropriate algorithm for dynamically suggesting problems to the user. The algorithm for dynamically suggesting problems will be a new concept for the team and will require us to look into new technology that we are unfamiliar with. In addition, the algorithm for ranking the difficulty of the problem is of utmost importance to be fairly accurate otherwise there is the risk of giving users’ problems that are significantly tougher than the level they are comfortable with.
