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
  * [3.5 Design and Implementation)(#35-design-and-implementation)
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

The major function would be to dynamically recommend a problem to the user based on their prior experience regarding the problems they solved. However, users should also be able to just choose a problem from the problem set as well. In addition, when users are solving a problem they have multiple options in addition to solving the problem which would be to get help in terms of a walkthrough of the solution, a summary of the concepts the problem covers and being able to change the difficulty of the problem to an easier or more difficult problem on the same set of topics.

## 2.3 Product Constraints

The product while it works with almost all web browsers is tailored to work with Chrome version 86, Safari version 13, Firefox version 81 and Edge version 86. Furthermore, it would be made to fit the criteria of having high usability by ensuring high availability as well as the ability to customize views at specific points. In addition, it would have to meet the standards of the FIPPA and AODA. Furthermore, some more constraints would be to ensure this product is an open-source product that can be used and added to by anyone in the future.

## 2.4 User Characteristics

The major user class that would use this product would-be students. Students would be the class for users whose purpose is to learn Python and its concepts through the solving of problems. Students can use this to identify their problem areas and can then focus on those specific areas to ensure they have a good understanding of the topic. Since this is an open-source project, there will be few other user classes whereas, with similar sites such as Hackerrank and Leetcode, companies such as Google, Microsoft, Amazon could be a user class that utilizes the product for the interviewing process. In this case, the only other major user class could be an administrator who is in charge of adding new problems and tutorials to the site. 

## 2.5 Assumptions and Dependencies

The project has numerous assumptions and dependencies. Some of the assumptions would be that the price of hosting the site can fit the budget and that the lack of containerization could result in operating system issues when sharing the code as the entire team isn’t on the same operating system. Some dependencies would be using a pre-built Python IDE such as Skulpt that Dr.Browne brought to our attention as building a Python IDE would be a project by itself and would then result in the features of the product being severely reduced. Another assumption that could come back to cost us is our lack of planning out the estimates for how long certain tasks take as well as how busy the team will be at certain points which can negatively impact the amount of work they are able to put into the project. Another assumption is that when we are able to implement some CI/CD tools to ensure that the changes we make will not break the website. Breaking of the master branch for the site can be rather costly and has to be something that is caught early on in our process. 

## 2.6 Apportioning of Requirements

This is not applicable to this project.

# 3. Requirements

## 3.1 External Interfaces

### 3.1.1 User interfaces

Introduction:

This section will cover all aspects of user interface design, technologies, requirements, and design decisions. The user interface will be divided up into the site’s different webpages, then those webpages will be broken down into reusable React.js (React) components. Since none of us are UI designers we will be using components from well-designed React libraries like ReactStrap (Bootstrap) and Material-UI. Using pre-made React libraries will allow for a professional-looking site without re-inventing the “design wheel”. While actual implementation and in-depth designs are not included in this document there are wireframe diagrams to provide a rough idea of what the site will look like.

Interface Between User and Product:

The Python Practice Engine will be an online platform. Since it is a web application users will interface with it through a browser. As a result, the site needs to be compatible with the following browsers: Google Chrome, Safari, Firefox, and Microsoft Edge. While Internet Explorer is not yet at end-of-life it will be in a few months and therefore it is not worth making the site compatible with it. Since the site will have an in-browser IDE users will predominantly be accessing the site through a Desktop computer rather than a mobile phone. It is not reasonable at this time to write code over a phone, so the IDE portion of the site does not need to be able to fit a phone screen, but the rest of the site should be responsive. A user should be able to read the content of the site through a smaller-screened mobile device and the IDE will just be hidden once the screen becomes smaller than a predetermined size. As well, this site is intended to be used by students who are learning Python for the first time, so users should be comfortable using web browsers and computers in general. While there is an assumed level of technical skills the site should still be easy and intuitive to use.

Usability requirements:

Outlined below are some usability requirements alongside their informal definition. Beneath each category of requirements are features that will be found in our capstone project.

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
  * Using pre-made React libraries will make the site look and feel professional. Material-UI and ReactStrap were made by professional designers and teams, so they meet modern web design standards. It will make the site feel legitimate and modern.
  * There will be fun and encouraging messages whenever a user moves on to the next question, so the site is fun to use and feels like a game.
* **Functionality**: What the application can do
  * Compile Python code and run test cases
  * Have a list of Python questions users can do
  * Have a concept graph to represent which questions need to be completed before the user can move onto the next concept

**Convenience requirements**: 

* User accounts
* Showing a user’s progress, (i.e. where they are in the concept graph)
* Having an admin view where Dr. Browne can upload new questions through a UI rather than having to manually add new questions to the database

**React**:

To build the front-end or the user interface we will be using React.JS. React has become the standard web framework for creating reusable web components. The amazing thing about React is that developers are able to create their own React libraries reuse components rather than copying and pasting HTML to recreate the same component. While we will be using external libraries there will be a lot of customization, so in the end, we will create our own library of React components that are a mix of external components and customized components. 

**React Libraries**:

We will be using a mix of two React libraries. We will be using Twitter’s React library, ReactStrap and Google’s React library Material-UI. Using a mix of these two libraries will allow us to customize the design while still keeping it consistent. Also using ReactStrap’s container and grid layout will assure that the design is responsive. 

_Software components_:

<ins>Web Pages</ins>:

Below we have outlined the different pages that our site will contain. Each page has a description, a diagram of what it might look like, and its purpose. 
 
<ins>Landing Page</ins>:

**Description**: 

The landing page will be the first page a user sees when they navigate to the site. It will have a simple welcome message, a description of the site, and a place where users can login or register. 
 
**Purpose**:

The landing page will be the very first page users see when they visit the site, so it’s important that it contains a blurb about what the site is and why users should sign up for it. It should also draw users to the signup button so that they start using the site.

**Diagram**:

<ins>Login Page</ins>:

**Description**: 
 
 
**Purpose**:

**Diagram**:

<ins>Registration Page</ins>:

**Description**: 

 
**Purpose**:

**Diagram**:

<ins>Account Landing Page</ins>:

**Description**: 

 
**Purpose**:

**Diagram**:

<ins>Questions homepage</ins>:

**Description**: 


**Purpose**:

**Diagram**:

<ins>In-Browser/IDE</ins>:

**Description**: 

**Purpose**:

**Diagram**:


**React Components**:

Outlined below are some of the React components that will be used across the site for different pages. It’s important to mention this because these React components will come together to create the React pages.

_Question_:

**Description**:
The question component will be used whenever a question is clicked, it still displayed the question title and description. 

**Image:

_Navbar_:

**Description**:
The navbar component will be used across the site. It makes sense to make it a component since it will make it more reusable. We will be using the pre-made navbar from React.JS. 

**Image:


Source: https://reactstrap.github.io/components/navbar/

_In-Browser IDE_:

**Description**:
We will be using Skulpt which is an in-browser Python interpreter. Creating a new Python interpreter for the browser from scratch is a project within itself, so it makes the most sense to utilize tools that have already been made. 

**Image:

Source: https://skulpt.org/

_Lists_:

**Description**:
There will be lots of list-like components throughout the site, so it is important to pick a list component to be used throughout. Using the same React components throughout is very important to maintaining a persistent design.

**Image:


### 3.1.2 - Hardware Interfaces
Since this is a web-based application it is portable and not hardware dependent. 

### 3.1.3 - Software Interfaces
**Databases:**

We will be using a relational database to store data about: user accounts (passwords, usernames, and emails), questions, tutorials, and any other writing on the site. The database we will be using in MySQL 8.0.21. MySQL is open-source and many members of the group have experience with it. As well, it is very popular, so there are lots of online resources and integrates well with Node.JS and Amazon Web Services. 

**Python:**
The in-browser IDE will only support Python since users will be students learning Python. Only versions of Python3 will be supported because Python2 has officially reached end-of-life. 
**API's:**
_In order to keep our application more organized, each API will do one thing and fetch one set of data. These four API’s are a preliminary outline of the potential API’s needed._
- User data API: An API that fetches data from the Users table, including verifying a user has an account and adding new users when they register. 
- Content API: An API that fetches all the content for the landing page and any other blurbs. 
- Tutorial API: An API that fetches all the data for the tutorials on the site. 
- Question API: An API that fetches all the data for the questions, including the question description, the question’s test cases, and any other information pertaining to the question. 

**Tools:**
Below are some of the tools that will be used throughout the project.
- React.JS
- Node.JS
- MySQL
- Skulpt
- Github

## 3.2 - Functional Requirements

| ID:FR-1 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-2 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-3 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-4 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-5 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-6 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-7 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-8 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-9 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-10 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-11 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-12 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-13 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-14 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-15 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-16 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-17 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-18 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-19 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-20 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-21 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-22 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-23 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

| ID:FR-24 | Type: |
| -----------| --------- |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | **Supporting Material:** N/A|

## 3.3 - Quality of Service
### 3.3.1 - Performance Requirements

**Speed and Latency**
| ID:PR-1 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-2 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-3 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-4 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-5 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Precision or Accuracy**
| ID:PR-6 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-7 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-8 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Robustness or Fault Tolerance**
| ID:PR-9 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-10 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-11 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Capacity:**
| ID:PR-12| Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-13 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Scalability and Extensibility:**
| ID:PR-14 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:PR-15 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Longevity:**
| ID:PR-16 | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

### 3.3.2 - Security Requirements
| ID:SR- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:SR- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:SR- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

### 3.3.3 - Reliability and Availability Requirements
| ID:RAR- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:RAR- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

### 3.3.4 - Operational and Environmental Requirements

**Release Requirements**
| ID:OER- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Expected Physical Environment**
_There is no expected physical environment for this project._

**Adaptability Requirements**
| ID:OER- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Connor Hewick |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

**Cultural Requirements:**
| ID:CR- | Type: |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

## 3.4 - Compliance

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

| ID:CO- | Type: Non-functional Requirements (Compliance) |
| -----------| --------- |
| **Related PUC: N/A** | Originator: Afzal Chishti |
| **Description:** | konnichiwa |
| **Rationale:** | juuban |
| **Fit Criterion:** | hinataShoyou |
| **Priority:** | |

## 3.5 - Design and Implementation
### 3.5.1 - Installation
No installation in particular is required for using the application since the end goal would be to have a publicly accessible website. The website will be best supported on certain browsers and such as Chrome, Safari, Firefox and Edge. In addition, the site will be best supported on particular versions of the browser. Some particular constraints would be to ensure that users have a decent Wi-Fi connection though the site won’t require an extreme amount as there will be little to no streaming. 

### 3.5.2 - Distribution
The distribution will not be an issue for this particular project as the site will be hosted on servers.

### 3.5.3 - Maintainability
The first maintenance requirements would be to ensure that code is organized with separation of backend and frontend. Some attributes that would be paramount in retaining high maintainability would be to ensure modularity, readability and standardization across the board. 

### 3.5.4 - Reusability
One of the best advantages of using React will be the fact that components can be reused quite easily throughout the site. In addition, with web development, there are tons of online resources and examples that can be drawn on as a source of inspiration or as a base foundation for the project. 

### 3.5.5 - Portability
Portability will not be an issue in this case since the website will be hosted on a publicly accessible URL. 

### 3.5.6 - Cost
The main cost would entail the price of hosting the site. This will be taken care of by the supervisor and excluding that, there will not be any additional costs.

### 3.5.7 - Deadlines

| Tasks | Date | Components |
| ----- | ---- | ---------- |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
_dates are an estimate and are expected to change throughout the course of the year_

# 4 - Verification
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

# 5 - Risks
One major risk would be creating an inappropriate algorithm for dynamically suggesting problems to the user. The algorithm for dynamically suggesting problems will be a new concept for the team and will require us to look into new technology that we are unfamiliar with. In addition, the algorithm for ranking the difficulty of the problem is of utmost importance to be fairly accurate otherwise there is the risk of giving users’ problems that are significantly tougher than the level they are comfortable with.
