## 18/02/2025
Written by: Manuel

## Participants 
Ana, Laura, Paula, Manuel, Pablo and Samuel

## Agreements
* Pablo will make the Architectural Decisions part of the documentation. -> [Issue #32](https://github.com/Arquisoft/wichat_en3a/issues/32)
* Manuel will make the Glossary part of the documentation -> [Issue #22](https://github.com/Arquisoft/wichat_en3a/issues/22)
* Samuel will make the Risks and technical debt part of the documentation. -> [Issue #27](https://github.com/Arquisoft/wichat_en3a/issues/27)

## Review state of tasks from past meetings 
* Reviewed of Ana and Samuel's part from last week since we didn't have enough time to properly look at it last meeting.
* Points of the documentation where still missing as decisions hadn't been made yet.
* Initial diagrams for how the page will look where shown. 

## Decisions
* Will use Spring for developing the application
* We will divide the application into different Spring projects. Each one handling a different part of the application (LLM, Users, WikiData)
* The views of the project will be handled by a main project that will interact with the other ones to get information
