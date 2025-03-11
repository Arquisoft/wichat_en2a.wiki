# Meeting 8 (**Second deliverable**)
* 📅 11/03/2025
* 🕒 Start time: 11:00
* 🕒 End time: 12:55
# Participants 🙋
* Omar Aguirre Rodríguez
* Sergio Mulet Alonso
* Raquel Suárez Sánchez
* Ana Pérez Bango
* Pablo Roces Pérez
* Carlos Lavilla Fernández
* Carlos Sampedro Menéndez

# Decisions 👀
* We had some problems deploying our web application for the first deliverable. We decided to have an extra meeting to fix this and come with a correct deployment on remote before the next deliverable. See this in issue: [#76 Deployment](https://github.com/Arquisoft/wichat_en2a/issues/76).

* Our teacher suggested that maybe the idea to upload all questions when deploying the application isn't the best. The pros and cons of this will be discussed in our [decisions page](https://github.com/Arquisoft/wichat_en2a/wiki/Team-Decisions).
It can also be seen in the following issues: [#72 Fetch data from wikidata](https://github.com/Arquisoft/wichat_en2a/issues/72) and [#73 Improving time fetch data](https://github.com/Arquisoft/wichat_en2a/issues/73).

* We also noticed that when giving the questions the array of possible options, the correct one was always the first one. We shuffle this array before giving it to the Question object. This can be seen in the Pull Request: [#74 Shuffeling options for questions](https://github.com/Arquisoft/wichat_en2a/pull/74).

* Lastly, we noticed that when starting the question-service individually, the incorrect answers are loaded correctly, but when deploying the whole app, only the correct answer appears. We need to investigate this further, see issue: [#71 Question service incorrect generation of questions](https://github.com/Arquisoft/wichat_en2a/issues/71).
