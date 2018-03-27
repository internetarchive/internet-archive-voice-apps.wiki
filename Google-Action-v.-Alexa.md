# Compare implementation of features which are important for IA audio interface

## user's session state


## default db

### Alexa Skills

[AWS DynamoDB](https://aws.amazon.com/dynamodb/)

### Actions on Google (Dialog Flow)

## deploy
### Alexa Skills
[Lambda](https://aws.amazon.com/lambda/)
### Actions on Google (Dialog Flow)

## enviropment
### Alexa Skills
- [Nodejs v6.10](https://docs.aws.amazon.com/lambda/latest/dg/programming-model.html)
- extra: https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-context.html
  - context.getRemainingTimeInMillis() - how many time left before timeout
### Actions on Google (Dialog Flow)

## simple chatting with a user

## suggestings

## support of SSML
### Alexa Skills

- emphasis tag words fine

### Actions on Google (Dialog Flow)
- [has problem with emphasis tag](https://stackoverflow.com/questions/49513100/actions-of-google-doesnt-play-correctly-ssml-emphasis-and-consider-it-as-a-para)

## audio playing and its control

## endpoint

## slots and entities

## sync dialog model with Git repository
### Alexa Skills
#### model
- intents (naming convention is `CamelStyle`)
- slots
- ❓doesn't have structures (follow-up and context)
### Actions on Google (Dialog Flow)
#### model
- intents, utterances
- entities
- follow-ups and context

## Comparison Template
```
### Alexa

### Google

```

Business logic (Jovo framework covers these)
- associating state with an "ask" 
- storing input/other user data
- speech builder - for output
- analytics 

Alexa specific 
- alexa cards
- lists
- device addresses
- dialog interface 
- progressive response 

Google Action specific 
- permission 
- account linking 
- google action cards

