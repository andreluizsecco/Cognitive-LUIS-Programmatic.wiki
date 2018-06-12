Below is the roadmap for Cognitive-LUIS-Programmatic. Please note that feature plans are all subject to change.

## Schedule
| Release | Time frame* |
| ------- | ----------- |
| 1.1     | Q1-Q2 2018     |
 
_* References to yearly quarters (Q1, Q2, Q3, Q4) are calendar-based_

## Next release (v1.1)
* Adds a batch of labeled examples to the app ([Issue #10](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/10))
* Delete example labels ([Issue #11](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/11))
* Review labeled examples ([Issue #12](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/12))
* Implement "skip" and "take" parameters for GetAll methods ([Issue #5](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/5))
* Resource to get final status of the training/publishing request sent ([Issue #7](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/7))
* Code Refactoring

## Backlog
* Create another types of entities

## Implemented Features (v1.0.4)
### Apps, Intents and Entities
* Get all
* Get by id
* Get by name
* Add
* Rename
* Delete

### Utterances (Examples)
* Add labeled example to the app

### Train
* Sends a training request
* Gets the training status of all models (intents and entities)

### Publish
* Publish app
