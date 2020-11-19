# Design Specification Document
## Likely Changes
There are a ton of changes that could occur in the future for the product. This would range from some rather minor changes to the behaviour and user experience to large changes to target a much wider audience as users. 

| Number | Name | Rationale | SRS Link |
| ------ | ---- | --------- | -------- |  
| 1 | Login System | Make it easier for user data to be stored and for implementing API's in future for scenarios where instructors can get an understanding of the level of a student | [functional requirements 19 to 24    ](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| 2 | Concept Map/graph | Addition of concepts or break down of topics/concepts into more manageable chunks | [functional requirement 15](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| 3 | Problem difficulty grading | Creation of algorithm to assess the difficulty of a problem instead of manually doing so which has its faults | [functional requirement 5](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)
| 4 | Problem Recommendation | Changing to a topological sort algorithm for our concept map which the recommendation algorithm would call to appropriately select a new question or topic for the user to attempt after seeing which topics and problems they have already viewed | [functional requirement 8](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)
| 5 | User skill level grading | Changing the criteria of assessing skill level or proficiency of user to also take into account the time spent to solve a problem | [functional requirement 7](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)|
| 6 | Database Schema | New columns/values may want to be added to the problem schema such as likes, dislikes, comments on the difficulty of the problem, etc | N/A
| 7 | Database Version Updates | Updating to new versions of MySQL which is released every 3 months to ensure have access to the latest features | N/A

The most likely change in the future would be to implement a user login and registration system which would be useful for storing user data. It is however a feature that Dr.Browne explicitly stated as being a low priority for the product in the timeline of the year. This requirement correlates to [Functional Requirement 19 to 24    ](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) in the SRS document. A rather important feature of the application is the concept map which will constantly have minor changes to address the topic progression and comments and feedback. These changes would include the addition of concepts or the separation of concepts such as separating the topic of loops into for and while loops. This change correlates to the [functional requirement 15](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) in the SRS document. In addition, a likely change would be to alter the database schema to add new columns to each database over time such as one for the number of likes or dislikes for a problem. On the topic of databases, another anticipated change would be to update to the newest version of the database as the current version of MySQL is supported until 2026 yet there are constant releases that are released every 3 months.  

### Algorithms
A very common change would be the change of any and all algorithms that are in the application to improve the efficiency, correctness, etc while also adding a few algorithms in the future.
One such case would be how our grading of the difficulty of a question occurs as our plan for the moment is to manually set the difficulty of the problem when initially creating and adding the problem. Moving forward a likely change would be to implement an algorithm that would review a problem and its solution and from those two discern what the difficulty of the problem is and set it. Additionally, over time the algorithm would update problems according to the success rate and the time taken for a problem to re-adjust the difficulty of a problem. These changes are all related to [functional requirement 5](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) in the SRS document. So some of the other algorithms that are likely to change would be the sorting algorithm which would sort our problems in terms of the general concepts it covers. Another one would be our topological sort algorithm for our concept maps which the recommendation algorithm would call to appropriately select a new question or topic for the user to attempt. This particular change is encapsulated as part of our recommendation algorithm which is represented in [functional requirement 8](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements). Another algorithm that the recommendation algorithm would call is the user skill level algorithm which using the data of user's past history in terms of topics they have reviewed and the problems they have solved is able to discern whether the recommendation algorithm should give them a problem of concept they have already reviewed or if they should begin to move on to a newer topic. This particular change relates to [functional requirement 7](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) in the SRS document.


## Unlikely Changes
| Number | Name | Rationale &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | SRS Link |
| --- | ---- | --------- | -------- | 
| 1 | Changing database | Would result in countless hours where the code would need to be adapted to new syntax prior to even talking about how this would result in terms of the loss of the features. In addition, MySQL is known to be one of the fastest DBMS and is known to be faster with read-only commands which will be what the majority of users do throughout their interactions | [Performance Requirement 4](https://github.com/Python-Practice-Engine/src/wiki/SRS#33-quality-of-service)
| 2 | Changing codebase | Performance of React is fantastic due to its virtual DOM which Vue and Angular both don't have. In addition, Dr.Browne explicitly stated he doesn't want the application to be coded in Angular and with the much larger support for React, it is an easy choice | [Performance Requirement 1](https://github.com/Python-Practice-Engine/src/wiki/SRS#33-quality-of-service)
| 3 | Changing hosting service | Amazon is the clear market leader in cloud with its enormous list of services and resources making it easy to work with and find resources or support for our every problem | N/A
| 4 | Changing underlying structure | Docker has changed how industries create applications and deploy them, it is a very recent shift in the market over the past 5 years. It is well supported by countless services and has numerous benefits, the most important to us would be the ease of scaling particular services which would be useful to us for scaling our database service. Docker also makes microservice architecture much easier and microservice architecture is the general manner that applications should be developed nowadays | N/A |

While in the prior section, there were numerous changes that are likely to occur, there are also some changes that are rather unlikely to occur due to numerous reasons from the financial costs, development cost, and more. Some of these changes include items such as changing the database technology from MySQL to any other type. Changing the database type would result in countless occasions where the code would need to be adapted for the new syntax of the new technology. Another change that would be infeasible would be to change the code base of React, NodeJS, Express to any other form such as using Angular or Vue. Doing such a thing would be a massive undertaking and would be extremely time-consuming as it would result in redoing a large share of the total code. Another unlikely change would be to move away from hosting on AWS as the application uses a ton of Amazon services and deploying on another service such as Azure, Cloud would result in tons of services needing to also be altered to work with new hosting service. Furthermore, changing the underlying structure of using docker containers is unlikely to change, as it is a relatively new way to develop applications that are only now being incorporated into enterprises globally. Docker containers provide an easy manner to test, ship, and then deploy code on production. Furthermore with Docker and the fact that the application is being developed in a microservice architecture instead of a monolithic as it allows the scaling of microservices individually. 
## Concepts

## Modules
### Module Secrets
| Modules     |    Secrets    |  Traceability |
|-------------|:-------------:|------:|
| [Header](#header-module) | Provides an interface to user information including an interface to signout of the site. | [functional requirement 24](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| [GNavbar](#gnavbar-module) | Provides an interface to navigate the project site. | [useability requirements: learnability & accessability](https://github.com/Python-Practice-Engine/src/wiki/SRS#31-external-interfaces) | 
| [Sign in](#sign-in-module)| Provides users an interface to log into the site | [functional requirement 20](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)| 
| [Sign up](#sign-up-module)| Provides users an interface to sign up for an account to the site| [functional requirement 19](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)| 
| [Question](#question-module) | Retrieves question's date to populate question page. Uses question's id to get question's text and question's test cases| N/A| 
| [GList](#glist-module) | A React component that lists any item that has many instances, for example questions. | N/A| 
| [TestCases](#testcases-module) | A React component that contains a question's corresponding test cases| N/A|
| [IDE](#ide-module)       | Provides a bridge connection between the Python code relevant modules and the front-end/UI modules.  | [In-Browser IDE](https://github.com/Python-Practice-Engine/src/wiki/SRS#31-external-interfaces) & [functional requirement 9](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| [Skulpt](#skulpt-module)      | Compiles Python code into Javascript while also providing a suitable runtime environment for the code execution. | [Dependency](https://github.com/Python-Practice-Engine/src/wiki/SRS#25-assumptions-and-dependencies) & [functional requirements 10 & 15](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| [MyCodeMirror](#mycodemirror-module) | Provides UI standard elements for the code editor portion of the IDE, elements such as a number line, Python syntax highlighting, etc. |    [Interface](https://github.com/Python-Practice-Engine/src/wiki/SRS#31-external-interfaces) |
| [Question Orchestrator](#question-orchestrator-module) | Provides an interface to get information from the question database. | [functional requirement 17](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| [TestingSubmit](#testingsubmit-module) | Provides a method by which the user can compare their solution to an expected answer for the question by submitting their code. |    [functional requirements 11 & 12](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| [User State](#user-state-module) | Tracks the state of the user between services. Contains current question data, understood concepts, and completed questions. | N/A |
| [Problem Recommendation](#problem-recommendation-module) | Provides a method by which the system will recommend an appropriate problem for the user | [functional requirements 8](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |
| [User Skill Evaluation](#user-skill-evaluation-module) | Evaluates the user skill level based on their past work | [functional requirements 7](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements) |


### Modules Interface Specification (MIS)

### Header Module
#### Template Module 
Header
#### Uses
React

ReactStrap

#### Syntax
#### Exported Constants
None

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| Header |  | Header |  |
#### Semantics
#### State Variables
document: *DOM Object*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new Header():
 - output: out := self.
 - transitions: document := Composes the header of the IDE page.

render():
 - output: out := Front-end HTML constituting the header of the IDE page.

### GNavbar Module
#### Template Module 
GNavbar
#### Uses
React

ReactStrap

#### Syntax
#### Exported Constants
GNavbar

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| GNavbar |  | GNavbar |  |
#### Semantics
#### State Variables
useState from React.JS

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
GNavbar():
 - output: out := navbar React code.

### Sign in Module
#### Template Module 
GSignIn
#### Uses
React

ReactStrap

#### Syntax
#### Exported Constants
GSignIn

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| GSignIn |  | GSignIn |  |
| isUser | username, password | boolean|  |
#### Semantics
#### State Variables
useState from React.JS

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
GSignIn():
- out := navbar sign in box code.

isUser(username, password)
- out := boolean to check if user has an account 


### Sign up Module
#### Template Module 
GSignUp
#### Uses
React

ReactStrap

#### Syntax
#### Exported Constants
GSignIn

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| GSignUp |  | GSignIn |  |
| checkIfUser | username, password | boolean|  |
| addNewUser | username, password | newUser |  |
#### Semantics
#### State Variables
useState from React.JS

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
GSignUp():
- out := navbar sign in box code.
  
checkIfUser(username, password)
- out := Checks if a user with this username and password already exists in the users database table

addNewUser(username, password)
- out := Sends data to the server to add a new user with the following username and password

### Question Module
#### Template Module 
Question
#### Uses
React

ReactStrap


#### Syntax
#### Exported Constants
Question

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| Question |  | Question |  |
| getQuestion | questionID | question.Text |  |
| getQuestionTestCases | questionID | question.testCases |  |
#### Semantics
#### State Variables
questionID: *int*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
Question():
 - output: out := question React code.

getQuestion(questionID)
    - Out := question.text

getQuestionTestCases(questionID)
    - Out := question.testCases

### GList Module
#### Template Module 
GList
#### Uses
React

ReactStrap


#### Syntax
#### Exported Constants
GList

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| GList | Titles | GList|  |
| populateList | Titles | GList|  |
#### Semantics
#### State Variables
None

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
GList():
 - output: out := list React code.

populateList(titles): 
- Out := A list the titles populated 

### TestCases Module
#### Template Module 
TestCases
#### Uses
React

ReactStrap


#### Syntax
#### Exported Constants
TestCases

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| TestCases |  | TestCases|  |
| getTestCases | questionID  | question.testCases|  |
#### Semantics
#### State Variables
questionID: *int*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
TestCases():
- Out := test case React code.

getTestCases(id)
- Out := Test cases for the question.

### Skulpt Module

#### Template Module 
Skulpt

#### Uses
React

ReactStrap

#### Syntax
#### Exported Constants
None

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| Skulpt |  | Skulpt |  |
#### Semantics
#### State Variables
document: *DOM Object*

codeInput: *string*

codeOutput: *string*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new Skulpt():
 - output: out := self
 - transitions: codeInput, codeOutput, document

componentDidMount():
 - transition: document := Inserts third-party plugin *Skulpt* for the creation of a Python interpreter.

componentDidMount():
 - transition: document := Unloads third-party plugin *Skulpt*, used for cleanup of the method.

render():
 - output: out := Front-end html constituting the code editor protion of the IDE Interface Module.

interpreter():
 - transition: codeOutput := Compiles Python code into Javascript which is then executed using the internal run-time environment provided by the third-party plugin.

getElementById(*string*: id):
 - output: out := First *Object* with the specified ID.

outf(*string*: text):
 - transition: codeOutput := Appends *text* to the pre element constituting the *output* of the Python code execution.
 
builtinRead(x):
 - output: out := Configuration of code editor input for Python.

### MyCodeMirror Module
#### Template Module 
MyCodeMirror

#### Uses
None

#### Syntax
#### Exported Constants
None

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| MyCodeMirror |  | MyCodeMirror |  |
#### Semantics
#### State Variables
document: *DOM Object*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new MyCodeMirror():
 - output: out := self
 - transitions: document := Replaces the a predesigniated *HTMLElement* with a code editor instance of CodeMirror. 

componentDidMount():
 - tranisition: document := Inserts third-party plugin *CodeMirror* for the creation of a Python interpreter.

componentDidMount():
 - transition: document := Unloads third-party plugin *CodeMirror*, used for cleanup of the method.

getElementById(*string*: id):
 - output: out := First *Object* with the specified ID.

CodeMirror(*HTMLElement*: textArea, *optional config:* configObj):
 - output: out := CodeMirror code editior instance.

### Question Orchestrator Module

#### Template Module 
Question Orchestrator

#### Uses
None

#### Syntax
#### Exported Constants
None

#### Exported Types
*Question* = {
			id: *int*,
			desc: *string*,
			concept: *string*,
			difficulty: *string*
			}
			

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| getQuestion | *int* | *Question* |  |
| getHelp | *int* | *string* |  |
| getAnswer | *int* | *string* |  |
| getEasierQuestion | *int*, *string*, *Userstate* | *Question* |  |
| getHarderQuestion | *int*, *string*, *Userstate* | *Question* |  |
| getQuestions | *string* | *[int]* |  |

#### Semantics
#### State Variables
db: *string*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics

connect(db):
 - transition: db := connects to Questions DB.

getQuestion(id):
 - output: out := Question object with specific ID.

getHelp(id):
 - output: out := Help relating to question with ID.

getAnswer(id):
 - output: out := Stored output answer to question with ID.

getEasierQuestion(id, concept, UserState):
 - output: out := Easier question in concept that the user has not already completed.

getHarderQuestion(id, concept, UserState):
 - output: out := Harder question in concept that the user has not already completed.

getQuestions(concept):
 - output: out := List of question IDs that pertain to a specific concept.

getQuestions(concept, difficulty):
 - output question := Retrieve a question that pertains to both the concept and difficulty level.

### TestingSubmit Module
#### Template Module inherits Question Orchestrator Module
TestingSubmit

#### Uses
Question Orchestrator Module

React

ReactStrap

#### Syntax
#### Exported Constants
None

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| TestingSubmit|  | TestingSubmit|  |
#### Semantics
#### State Variables
document: *DOM Object*

codeOutput: *string*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new TestingSubmit():
 - output: out := self
 - transitions: document := Comparison between expected answer and witten solution.

render():
 - output: out := Front-end HTML constituting the passing or failing of a solution based upon the comparison to an expected answer.

getElementById(*string*: id):
 - output: out := First *Object* with the specified ID.

### IDE Module
#### Template Module inherits Question Orchastrator, Skulpt, MyCodeMirror, Header, GNavbar, and TestingSubmit Modules
IDE
#### Uses
React

ReactStrap 

Question Orchestrator Module

Header Module

GNavbar Module

Skulpt Module

MyCodeMirror Module

TestingSubmit Module

UserState Module

#### Syntax
#### Exported Constants
None

#### Exported Types
None

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| IDE |  | IDE |  |
#### Semantics
#### State Variables
document: *DOM Object*

codeInput: *string*

codeOutput: *string*

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new IDE():
 - output: out := self
 - transitions: document := The User Interface portion of the project.

Header():
 - transitions: document := Composes the header of the IDE page.

GNavbar():
 - transitions:  document := Composes the navigation bar of the IDE page.

Skulpt():
 - transitions: document := Displays output of written Python when prompted to. 

MyCodeMirror():
 - transitions: document := Appends convenient and user friendly UI elements to the code editor component of the IDE page.

TestingSubmit():
 - transition: document := Displays a comparison between the written solution and the question's expected answer.

### User State Module

#### Template Module 
User State

#### Uses
ProficiencyMap

#### Syntax
#### Exported Constants
None

#### Exported Types
UserState

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| UserState |  | UserState |  |
| setQuestionsState | *Question* | void |  |
| learned | *string* | void |  |
| completedQuestion | *int* | void |  |
| setAnswer | *string* | void |  |

#### Semantics
#### State Variables
questionID: *int*

questionDesc: *string*

questionConcept: *string*

questionDiff: *string*

answer: *string*

learningGraph: * ProficiencyMap*

completedQuestions: *[int]*


#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
new UserState():
 - output: out := self
 - transitions: questionID, questionConcept, questionDiff, answer, learningGraph, completedQuestions

setQuestionsState(question):
 - transitions: questionID = question.id; questionDesc = question.desc; questionConcept = question.concept; questionDiff = question.difficulty;

learned(concept):
 - transition: learningGraph := learningGraph.add(concept)

completedQuestion(id):
 - transition: completedQuestions := completedQuestions.append(id)

setAnswer(ans):
 - transition: answer := ans

### Problem Recommendation Module

#### Template Module 
Problem Recommendation Algorithm

#### Uses
UserState, ProficiencyMap, QuestionOrchestrator

#### Syntax
#### Exported Constants
None

#### Exported Types
*Question* = {
			id: *int*,
			desc: *string*,
			concept: *string*,
			difficulty: *string*
			}

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| ProblemRecommendation |  | Problem |  |
#### Semantics
#### State Variables
None

#### State Invariant
None

#### Assumptions
The user has done at least one problem on the site so the algorithm has some data to be based on

#### Access Routine Semantics

recommend(UserState):
 - transition: concept, difficulty := retrieves a concept and difficulty level after evaluating using UserState and proficiencyMap

### User Skill Evaluation Module

#### Template Module 
User Skill Evaluation Algorithm

#### Uses
UserState

#### Syntax
#### Exported Constants
None

#### Exported Types
ProficiencyMap = {key: _string_, value: _int_}

#### Exported Access Programs
| Routine name | In |  Out |  Exceptions |
|:--|:--:|:--:|:--|
| EvaluateSkillLevel | UserState | ProficiencyMap |  |
#### Semantics
#### State Variables
ProficiencyMap: {key: _string_, value: _int_}

#### State Invariant
None

#### Assumptions
None

#### Access Routine Semantics
evaluateProficiency():
 - output: ProficiencyMap := updates the proficiency map to show user's updated skill level


## SRS Changes

- Introduction of UserState to track the progress of the user between stateless services.

## Dependencies 
![DepenencyDiagram](https://user-images.githubusercontent.com/37413894/99602926-57542200-29d0-11eb-8e3b-b3847b8559d1.png)
## Significant Design 