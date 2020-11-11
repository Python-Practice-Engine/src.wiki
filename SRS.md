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
  * [1.3 Definitions, Acronyms and Abbreviations](#13-definitions--acronyms-and-abbreviations)
  * [1.4 References](#14-references)
- [2. Product Overview](#2-product-overview)
  * [2.1 Product Perspective](#21-product-perspective)
  * [2.2 Product Functions](#22-product-functions)
  * [2.3 Product Constraints](#23-product-constraints)
  * [2.4 User Characteristics](#24-user-characteristics)
  * [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
  * [2.6 Apportioning of Requirements](#26-apportioning-of-requirements)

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

