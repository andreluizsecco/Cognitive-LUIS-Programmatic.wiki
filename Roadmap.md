Below is the roadmap for Cognitive-LUIS-Programmatic. Please note that feature plans are all subject to change.

## Schedule
| Release | Time frame* |
| ------- | ----------- |
| [1.2](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/milestone/3)     | Q2 2019 (Released)     |
| [1.1](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/milestone/1)     | Q1-Q2 2018 (Released)     |
 
_* References to yearly quarters (Q1, Q2, Q3, Q4) are calendar-based_

## Release 1.2
* Bug fixes
* Create another types of entities
* Support versions endpoint
* Rename namespaces (for better organization)

<br/>

## New Features and changes in v1.1.0 (latest released version)
### Apps, Intents and Entities
* "skip" and "take" optional parameters for GetAll methods ([Issue #5](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/5))
* Optional parameter to remove all utterances when deleting intents
### Utterances (Examples)
* Adds a batch of labeled examples to the app ([Issue #10](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/10))
* Review labeled examples ([Issue #12](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/12))
* Delete example labels ([Issue #11](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/11))
### Train
* Sends a training request and get final status ([Issue #7](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/7))
### Others
* Changed "Location" enum name to "Regions" [**Breaking Change**] ([Issue #13](https://github.com/andreluizsecco/Cognitive-LUIS-Programmatic/issues/13))

<br/>

## Features in v1.0.4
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
