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


## Unlikely Changes

While in the prior section, there were numerous changes that are likely to occur, there are also some changes that are rather unlikely to occur due to numerous reasons from the financial costs, development cost, and more. 
| Number | Name | Rationale &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; | SRS Link |
| --- | ---- | --------- | -------- | 
| 1 | Changing database | Would result in countless hours where the code would need to be adapted to new syntax prior to even talking about how this would result in terms of the loss of the features. In addition, MySQL is known to be one of the fastest DBMS and is known to be faster with read-only commands which will be what the majority of users do throughout their interactions | [Performance Requirement 4](https://github.com/Python-Practice-Engine/src/wiki/SRS#33-quality-of-service)
| 2 | Changing codebase | Performance of React is fantastic due to its virtual DOM which Vue and Angular both don't have. In addition, Dr.Browne explicitly stated he doesn't want the application to be coded in Angular and with the much larger support for React, it is an easy choice | [Performance Requirement 1](https://github.com/Python-Practice-Engine/src/wiki/SRS#33-quality-of-service)
| 3 | Changing hosting service | Amazon is the clear market leader in cloud with its enormous list of services and resources making it easy to work with and find resources or support for our every problem | N/A
| 4 | Changing underlying structure | Docker has changed how industries create applications and deploy them, it is a very recent shift in the market over the past 5 years. It is well supported by countless services and has numerous benefits, the most important to us would be the ease of scaling particular services which would be useful to us for scaling our database service. Docker also makes microservice architecture much easier and microservice architecture is the general manner that applications should be developed nowadays | N/A |


## Concepts
### Design-Time

| Concept |Explanation| SRS Section|
|:-----:|:----------------|:------:|
|Database Schema| We will be using a relational database to store data about: user accounts (passwords, usernames, and emails), questions, tutorials, and any other writing on the site. This concept is design-time since the database schemas will be designed and ready for use prior to actually running the application. | [3.1.3](https://github.com/Python-Practice-Engine/src/wiki/SRS#313---software-interfaces)
|Walkthrough| Walkthroughs will be a key design part of our problem-solving interface which will walk users through how to solve particular problems if they are stuck. This is a design-time concept since the walkthroughs for each kind of problem will be manually planned out beforehand and stored in the database.| [2.2](https://github.com/Python-Practice-Engine/src/wiki/SRS#22-product-functions)
|Problem Difficulty| The application will serve problems of different difficulty based on the user's skill level. It is a design-time concept since problems of varying difficulties will be chosen manually and entered into the database. | [2.2](https://github.com/Python-Practice-Engine/src/wiki/SRS#22-product-functions), [3.2 FR-5](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)
|Browser Compatibilty| The application will work with most web browsers. This is a design-time concept since it is something which React will handle for us and not something which will explicitly be coded| [2.3](https://github.com/Python-Practice-Engine/src/wiki/SRS#23-product-constraints), [3.1.1](https://github.com/Python-Practice-Engine/src/wiki/SRS#311-user-interfaces)
|React Based| Our user interface will be built using React, a front-end JavaScript library that will make our application declarative, and component-based, two important design-time concepts. These are design-time concepts because they are qualities of the application itself and not something determined at run-time. |[3.1.1](https://github.com/Python-Practice-Engine/src/wiki/SRS#311-user-interfaces)
|Learnability, Accessibility, Subjective Satisfaction, Functionality| Learnability: The application will be built with intuitive, minimal features, a familiar-looking IDE, and easy to follow the workflow for improved learnability. <br /> Accessibility: Things like alternate text, a responsive UI, high-contrast colours, and easy to follow messages will be used to improve accessibility <br /> Subjective Satisfaction: Using React and other react frameworks like ReactStrap and Material-UI will give the application a polished and professional look <br /> Functionality: The application will be built to primarily compile python code, run it against test cases, present questions of appropriate difficulty to users, and keep track of a user's learning using a concept graph. <br /> These 4 usability concepts are design-time concepts as they are informal requirements which we will aim to achieve in the application. They aren't something which can be tested at runtime, they will be built in|[3.1.1](https://github.com/Python-Practice-Engine/src/wiki/SRS#311-user-interfaces)
|API| The primary APIs we'll be using are a User data API, Content API, Tutorial API and Question API. These APIs are design-time concepts as they will be designed prior to the application being run.|[3.1.3](https://github.com/Python-Practice-Engine/src/wiki/SRS#313---software-interfaces)

### Run-Time

| Concept |Explanation| SRS Section|
|:-----:|:----------------|:------:|
|Problem Recommendation| The problem recommendation part of our problem recommendation algorithm is a run-time concept as it will be run every time a user completes a question. It will take in information about how the problem was solved (test cases passed, attempts taken, etc,) as well as past information from the user and suggest an appropriate next problem.| N/A
|User Skill Grading| Similar to problem recommendation, this is also something that will be determined once the user starts using the application and progresses through various questions. After every question, this will adjust based off of how the user answers the given question. It cannot be determined prior to that and hence is a run-time concept and not a design-time concept|[FR 5-8](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)
|IDE|The python IDE is also a run-time concept as it will take in the user's input information as they time it which can only happen once the user is using the application| [3.1.1 In-Browser/IDE Diagram](https://github.com/Python-Practice-Engine/src/wiki/SRS#311-user-interfaces), [3.2 FR-2, 9-11](https://github.com/Python-Practice-Engine/src/wiki/SRS#32-functional-requirements)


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
- out := boolean to check if the user has an account 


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
- out := Checks if a user with this username and password already exists in the user's database table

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

MyCodeMirror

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

componentWillUnmount():
 - transition: document := Unloads third-party plugin *Skulpt*, used for cleanup of the method.

render():
 - output: out := Front-end html constituting the code editor protion of the IDE Interface Module.

MyCodeMirror():
 - transitions: document := Appends convenient and user friendly UI elements to the code editor component of the IDE page.

execute():
 - transition: codeOutput := Compiles Python code into Javascript which is then executed using the internal run-time environment provided by the third-party plugin.

submit():
 - transition: codeOutput := Compiles Python code appended with the given questions test cases into Javascript which is then executed using the internal run-time environment provided by the third-party plugin, while also verifying the passed test cases.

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
 - transitions: document := Replaces the a predesignated *HTMLElement* with a code editor instance of CodeMirror. 

componentDidMount():
 - transition: document := Inserts third-party plugin *CodeMirror* for the creation of a Python interpreter.

componentWillUnmount():
 - transition: document := Unloads third-party plugin *CodeMirror*, used for cleanup of the method.

getElementById(*string*: id):
 - output: out := First *Object* with the specified ID.

codemirror(*HTMLElement*: textArea, *optional config:* configObj):
 - output: out := CodeMirror code editor instance.

render():
 - output: out := Front-end html constituting an overlay of code editor UI elements of the IDE Interface Module.

onEdit():
 - transition: document := Updates the state of the code editor and updates the overlay for the UI elements.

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
| getQuestions | *string*,*string* | *[int]* | |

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
 - transitions: document := Comparison between expected answer and written solution.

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
- Changes to the SRS document can be seen below
- No design changes were necessary as the design was approved by the supervisor prior to SRS submission and the supervisor was impressed with the design in the prototype
- Functional requirements did not need any editing since they had also been approved by the supervisor before

https://github.com/Python-Practice-Engine/src/wiki/SRS/_compare/35f504d7d96cf90c4a3f16e474f959cf27529a05

## Dependencies 
![DepenencyDiagram](https://user-images.githubusercontent.com/37413894/99602926-57542200-29d0-11eb-8e3b-b3847b8559d1.png)

## Significant Design 

**User Skill Evaluation Algorithm** would be evaluated on the below criteria
- Speed 
- Memory
- Number of attempts
- Time taken
- Hints used
- Manner of solution (ask for switch case and solution is given in if-else conditional instead)

**Concept Map: Directed Acyclic Graph**
[Toplogical sorting](#https://en.wikipedia.org/wiki/Topological_sorting) would be used to identify the next concepts that the users should learn
