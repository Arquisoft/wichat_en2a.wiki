# Base project decisions 🚀​

## Extend previous system ([KiwiQ](https://github.com/Arquisoft/wiq_en2b))

**Date**: 16/02/2025 📅

**Status**: Deprecated ❌​

**Context**: The system that we will develop is quite similar to those developed in last year’s course. In the requirements of the project we were informed that we may extend an existing system or create a new one from scratch ℹ️

**Decision**: We will extend KiwiQ ❗ 

**Consequences**: This decision was hard to take because there may be as many possible pitfalls as beneficts. But as it was encouraged during the classes we have decided that we will give this approach a try. Moreover, the potential beneficts of this decision can be:
* We won’t need to start from scratch, so we will lose less time developing features that are already present in the previous system.
* We will focus on the new features that are required in the requirements and will have more time to polish them.
* We will practice on a more realistic scenario, providing us a better learning experience.

However, we may encounter some problems:
* The previous system may have some code that is hard to understand or that is hard to adapt to the new requirements.
* The documentation could not be as complete as it seems, leading to problems to understand the system.
* The communication with the team that developed the original system will be limited or may not be possible at all.

**Deprecation**: Due to not being able to launch the system, this decision has been deprecated 🚫

## Extend previous system ([Know and Win](https://github.com/Arquisoft/wiq_en3b))

**Date**: 18/02/2025 📅 

**Status**: Deprecated ❌​

**Context**: As we could not start KiwiQ, we decided to use another project that we had taken a look at as a starting point ℹ️ 

**Decision**: We will extend Know and Win ❗ 

**Consequences**: The consequences are the same as those at the prevoius [decision](https://github.com/Arquisoft/wichat_en2a/wiki/Team-Decisions#extend-previous-system-kiwiq).

**Deprecation**: Due to the difficulty to understand certain parts of the project and the possible side effects that modifications could provoke, this decision was deprecated 🚫

## Create system from scratch, but taking as reference [Know and Win](https://github.com/Arquisoft/wiq_en3b)

**Date**: 25/02/2025 📅 

**Status**: Accepted ✅

**Context**: Due to the complexity of extending existing projects, that major changes must be made in several places and that we would need to process too much information to understand some parts, we do not see much benefits on extending an existing project. However, we will take the Know and Win system as a reference as we think that it has been done nicely ℹ️ 

**Decision**: We will start from scratch, but using as a reference the Know and Win system ❗

**Consequences**: The consequences of taking this approach are, as always, a trade-off. We could obtain the following benefits:
* We will be able to fully understand the system as we develop it.
* We won't need to focus that much on reading documentation from a previous project, leaving more time to work on our own project.
* The flow of work may be better as we won't get stuck on some piece of code we do not understand.
* If we do not know how to do some particular functionality that was implemented in the Know and Win application, we can take a look at how they did it.

However, this decision can also provoke some issues:
* We will need to code more than if we were extending another system.
* We will need to add more details to our documentation as we need to show the whole image of the system and not just documenting the extensions/changes made while just mentioning the non-changed part of the system.

# Virtual Machine Decisions ⌨️​
## Use a Virtual Machine in Azure to deploy the system ​

**Date**: 04/02/2025 📅 

**Status**: Deprecated ❌​

**Context**: To deploy our application we need a machine that will host it. We think that using a cloud provider is better than having a local machine. Also, we have access to $100 for cloud resources as students in Azure ℹ️ 

**Decision**: We will deploy our system in Azure ❗ 

**Consequences**: This decision, according to our context, may have the following benefits:
* We had a class dedicated to this, so it will be easier to do than preparing the deployment in another way.
* We can use the free credit provided for students, so it will be "free" (up to $100 in cloud resources).
* Setting up a virtual machine in the cloud may be easier than setting up a local host machine.
* The GitHub actions provided already are prepared for working with an Azure's VM.
* We won't need to worry as much for security issues as some of them are already provided by Azure.

However, we may encounter some cons:
* We need to use GitHub secrets to pass some sensible information, which can be a bit difficult as we cannot know if they are set up correctly until we start the deployment.
* If we run out of credit, we will need to pay the extra usage.
* Some students need to use Azure's cloud resources for other subjects, so we might need to switch the target VM in the middle of the project if they are running out of credit (although the team has members who won't have this problem, so it may happen only once).

## Use a Virtual Machine in Oracle to deploy the system ​

**Date**: 11/03/2025 📅 

**Status**: Accepted✅​​

**Context**: Azure consumed too quickly the available budget ℹ️ 

**Decision**: We will deploy our system in Oracle❗ 

**Consequences**: This decision, according to our context, may have the following benefits:
* We will have a virtual machine available at all times as it is free to use.
* The setup procedure as well as the deployment should be quite similar to the procedure in Azure.

However, we may encounter some cons:
* The VM is quite worse than the ones we could setup in Azure with the education license.
* It is not so easy to access them as they are highly available due to high demand.


# LLM Decisions ​🤖​
## Selection of QWen as LLM for the system.

**Date**: 16/02/2025 ​📅

**Status**: Deprecated ❌ ​

**Context**: One of the new requiremnts is to implement some mechanism that uses an LLM to provide clues to the user ℹ️

**Decision**: We have decided to use QWen2.5 model❗

**Consequences**: This decision was quite easy to take as the main reason to use this model is to be able to enroll the project in the Empathy contest. In some more detail, the beneficts of this decision are:
* This model is powerful enough to provide good results in the required functionality.
* We have been provided with an API key to use this model, so we won’t have to pay for it.
* We have an example on how to use the model, so we won’t have to spend much time learning how to use it. We will only have to adapt it to our needs.
* We will be able to enroll the project in the contest if we decided to do so.

However, we some cons of this decision are:
* We could have used other models like Gemini or DeepSeek that may provide better results as they are more powerful.
* We may need to pass images to the model and although we have seen that it is possible, we may encounter some problems when implementing it.

## Selection of several models as LLMs for the system.

**Date**: 01/04/2025 ​📅

**Status**: Accepted ✅​

**Context**: We have had several issues with the LLM ℹ️

**Decision**: We have decided to not only use QWen, but also Mistral and Gemini❗

**Consequences**: This decision was driven by some issues arisen on the weekend before a delivery and the need for a more performant model.
In some more detail, the benefits of this decision are:
* The use of QWen and Mistral (interchangeables in case of failure) will provide a more robust system when loading the incorrect answers.
* The use of Gemini in the conversational chat will provide better results as it is clearly more performant than the others.

However, we some cons of this decision are:
* We may not be eligible for the Empathy contest. But as we are struggling with some parts this has become a less important issue.
* We need to handle several models within the same system, which requires a bit more knowledge about different ways to communicate with them.

>[!NOTE]
> The decision to use Gemini was taken a few days before, but we have decided to provide the description as a package as it makes more sense for us.

# Data Base Decisions 🔭​
## Use PostgreSQL because KiwiQ uses it (side effect of [this](https://github.com/Arquisoft/wichat_en2a/wiki/Team-Decisions#extend-previous-system-kiwiq))

**Date**: 16/02/2025 📅 

**Status**: Deprecated ❌​

**Context**: As we will extend the KiwiQ project, we will adapt our project to work with PostgreSQL ℹ️

**Decision**: We will use PostgreSQL as DBMS ❗

**Consequences**: Due to the nature of PostgreSQL we have some benefits:
* Using a relational database usually provides better performance than using a NoSQL database.
* We will have a clear model of how to store the information avoiding non-formatted data to be introduced.
* The team has experience working with SQL, which will make using this type of database not so difficult.

However, we may need to face the following problems:
* If some changes are needed in the structure of the database, it will be hard to introduce them while also keeping the data as relational databases are quite rigid.

**Deprecation**: As we will no longer use KiwiQ as a starting point and we will base our project a system that uses another approach, we have deprecated this decision 🚫

## Use MongoDB as a database

**Date**: <del>18/02/2025</del> 25/02/2025 📅 

**Status**: Accepted (Updated) ✅♻️

**Context**: As we will <del>extend</del> use as reference the Know and Win project, we will adapt our project to work with MongoDB ℹ️

**Decision**: We will use MongoDB for the system ❗ 

**Consequences**: This decision is quite a change in our approach, and with it, we may find the following benefits:
* As our initial intention is to use mainly NodeJS, it makes sense to use a NoSQL database (concretely MongoDB) as it is the most common approach.
* This approach provides greater flexibility for the structure of the database and it also provides benefits in the scope of scalability.
* We won't need as much technical knowledge as if we were to use an relational database.

However, we should take into account the following possible problems:
* The team has not worked as much with NoSQL databases as it has with relational ones, so we might need to learn as we do.
* As NoSQL are quite flexible we will need to carefully treat the data that we want to introduce.
* NoSQL databases can provide less performance than relational databases.


# Question decisions ❓​
## Use other questions' correct answers as incorrect for others

**Date**: 25/02/2025 📅 

**Status**: Deprecated ❌​

**Context**: We want to take the correct answers from other questions and mark them as incorrect for others.

**Decision**: We will use the LLM service instead of other questions. ❗ 

**Advantages**: We may find different benefits:
* We only have to fill the data base once and the access it. we don't have to generate them.

**Disadvantages**: We have some risks when taking this decision:
* We might avoid problems in the future if two questions have the same correct answer.
* This might affect the performance of our project with the different accesses in the database.

## Use the LLM Service for the incorrect questions

**Date**: 04/03/2025 📅

**Status**: Accepted ✅

**Context**: We give the LLM Service another promt with the question and the correct answer to give us some incorrect answers.

**Decision**: We will use the LLM service instead of other questions. ❗ 

**Advantages**: We may find different benefits:
* This is a more innovative aproach to our project.
* We ensure that we will have related and **incorrect** answers, avoiding conflicts.

**Disadvantages**: We have some risks when taking this decision:
* This may be a harder approach to implement.
* Difficulty when creating an appropiate and exact promt.

## When do we load the questions?

**Date:** 11/03/2025 📅

**Status**: Deprecated ❌​

**Decision**:When deploying the application, we upload a certain number of questions.

**Advantages**: We may find different benefits:
* Improved Performance: Fetching a limited number of questions reduces server load and speeds up response times.
* Reduced Bandwidth Usage: Less data transfer means faster loading times and reduced costs.
* Better User Experience: Loading smaller data sets improves responsiveness and enhances gameplay fluidity.

**Disadvantages**: We have some risks when taking this decision:
* Incomplete Data Availability: Users may need additional requests if they need more questions, causing interruptions.
* Old data: if the app remains deployed for example for a year, the user will only be able to play with old questions.

## Loading out of usage hours

**Date:** 22/04/2025 📅

**Status**: Accepted ✅

**Context**: The generation of questions was been performed on the home page, then right before the game started. This was acting as a bottleneck​ ℹ️ 

**Decision**: We generate 100 questions per category right when the app is started. Then, each time a user gets a question, we launch a request that is not awaited to add more questions to the collection of that category until 200 questions of that category are available. Finally we remove all questions an load 100 more per category at 1 AM ❗ 

**Advantages**: We may find different benefits:
* Improved Performance and UX: The users won't be affected by question fetching unless they are playing at 1AM and the game won't need much time to load.
* Responsibility separated: An independent service is now in charge of this part. This aligns a bit more our project with SOLID principles.

**Disadvantages**: We have some risks when taking this decision:
* Errors when fetching: If the questions are not loaded for some reason, they will need to be loaded when playing the game, which is not optimal. However we will still be slowly filling the bank of questions as stated in the **Decision** part.

## How should we use the Gateway 🌉
**Date:** 04/03/2025 📅

**Status**: Accepted ✅

**Decision**: We will use the endpoints of the Gateway to bridge the frontend (Webapp) with the backend and to handle the communication between services.

**Advantages**: This will provide some importante benefits, for example:
* Centralized Routing: Manages and directs traffic to microservices, improving scalability (see the quality requirements part).
* Enhanced Security: Acts as a security layer for authentication and logging.
* Simplified Client Access Experience: Provides a unified API endpoint, making client-side development easier.

**Disadvantages**:
The biggest downside could be that if the gateway service fails, our whole app fails. And this will also make the app harder to mantain.