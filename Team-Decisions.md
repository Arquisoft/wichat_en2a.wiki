# Base project decisions 🚀​
## Use template to start project
## Extend previous system ([KiwiQ](https://github.com/Arquisoft/wiq_en2b)).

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

## Use template but also part of Know and Win as reference. We have decided this because of the changes that must be made in the questions. Also it seems that Know and Win works a bit slow and it's too much informtion. But we can recycle thing like the user service and more stuff. ✅

# Virtual Machine Decisions ⌨️​
* Use a Virtual Machine in Azure. ​✅​

# LLM Decisions ​🤖​
## Selection of QWen as LLM for the system.

**Date**: 16/02/2025 ​📅

**Status**: Accepted ✅​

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

# Data Base Decisions 🔭​
* Use MongoDB as a database (deprecated). ❌​
* We will use PostgreSQL because the Know and Win team used it and we will extend the project. ​✅​