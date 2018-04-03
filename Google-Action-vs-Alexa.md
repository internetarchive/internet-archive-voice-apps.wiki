# Compare implementation of features Google Action and Alexa
focus on  important for IA audio interface

## ✅ Config

### Alexa Skills


### Actions on Google (Dialog Flow)
- function.config()

## ✅ User's session state

### Alexa Skills
- `session.sessionId`
- `session.user.userId` [more](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html)
> The userId is automatically generated when a user enables the skill in the Alexa app.
> Disabling and re-enabling a skill generates a new identifier.
- `session.attributes[key]=value` - session storage
  - is it available on music playing?
  > The session is included for all standard requests, but it is not included for AudioPlayer, VideoApp, or PlaybackController requests. (https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#session-object)
  > Session attributes are ignored if included on a response to an AudioPlayer or PlaybackController request. [more](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#response-parameters)

### Actions on Google (Dialog Flow)

## ✅ Default DB (Persistant state)

### Alexa Skills

[AWS DynamoDB](https://aws.amazon.com/dynamodb/)
- [Alexa.CreateStateHandler](https://github.com/alexa/alexa-skills-kit-sdk-for-nodejs)

### Actions on Google (Dialog Flow)

## ✅ Deploy
### Alexa Skills
- [Lambda](https://aws.amazon.com/lambda/)
- [lambda console](https://console.aws.amazon.com/lambda/)
- [alexa console](https://developer.amazon.com/alexa/console/ask)
- automatic deployment?
### Actions on Google (Dialog Flow)
- actions of google
- dialog flow
- automatic deployment?

## ✅ Docs
### Alexa Skills
- [alexa](https://developer.amazon.com/docs/custom-skills/)
- [alexa on github](https://github.com/alexa/)
### Actions on Google (Dialog Flow)

## ✅ Enviropment
### Alexa Skills
- [Nodejs v8.10](https://docs.aws.amazon.com/lambda/latest/dg/programming-model.html) - so we could use `async/await` for alexa skills in lambda
- [node.js sdk](https://github.com/alexa/alexa-skills-kit-sdk-for-nodejs)
- extra: https://docs.aws.amazon.com/lambda/latest/dg/nodejs-prog-model-context.html
  - context.getRemainingTimeInMillis() - how many time left before timeout

## Error handling
### Alexa Skills
- Could handle [sessionendedrequest](https://developer.amazon.com/docs/custom-skills/request-types-reference.html#sessionendedrequest-parameters) and log in case of failure

### Actions on Google (Dialog Flow)
- Nodejs v6.11.5

## ✅ Play Audio. Start
### Alexa Skills
- [AudioPlayer](https://developer.amazon.com/docs/custom-skills/audioplayer-interface-reference.html)

### Actions on Google (Dialog Flow)
- reach response + media response [more](https://developers.google.com/actions/assistant/responses#media_responses)

## ✅ Play Audio. Handle Next song
### Alexa Skills
- [PlaybackNearlyFinished](https://developer.amazon.com/docs/custom-skills/audioplayer-interface-reference.html#playbacknearlyfinished)
### Actions on Google (Dialog Flow)
- app.StandardIntents.MEDIA_STATUS + app.getMediaStatus() == app.Media.Status.FINISHED [more]((https://developers.google.com/actions/assistant/responses#media_responses))

## ✅ Play Audio. Queue
### Alexa Skills
- queue [more](https://developer.amazon.com/docs/custom-skills/audioplayer-interface-reference.html#playbacknearlyfinished)
### Actions on Google (Dialog Flow)
- _none_

## ✅ Simple chatting with a user

## Default start of app session (without extra information)
### Alexa Skills
- [LaunchRequest](https://developer.amazon.com/docs/custom-skills/request-types-reference.html#launchrequest)
### Actions on Google (Dialog Flow)
- welcome intent

## ✅ Suggestings

## ✅ Support of SSML
### Alexa Skills

- `emphasis` tag words fine

### Actions on Google (Dialog Flow)
- [has problem with emphasis tag](https://stackoverflow.com/questions/49513100/actions-of-google-doesnt-play-correctly-ssml-emphasis-and-consider-it-as-a-para)

## ✅ Audio playing and its control
### Alexa Skills
- directives [more](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#response-object)

### Actions on Google (Dialog Flow)

## ✅ Endpoint

## ✅ Response
### Alexa Skills
- [progressive response](https://developer.amazon.com/docs/custom-skills/send-the-user-a-progressive-response.html) (response before final reponse)
  - maximum 5 progressive responses
- [limits](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html#response-format):
  - outputSpeech cannot exceed 8000 characters
  - All of the text included in a card cannot exceed 8000 characters. This includes the title, content, text, and image URLs.
  - The total size of your response cannot exceed 24 kilobytes.
### Actions on Google (Dialog Flow)
- doesn't support progressive reponse

## ✅ Slots and entities

## ✅ Sync dialog model with Git repository
### Alexa Skills
#### model
- intents (naming convention is `CamelStyle`)
  - [built-in intents](https://developer.amazon.com/docs/custom-skills/understanding-the-structure-of-the-built-in-intent-library.html)
  - ❓ could we use built-in intents (`AMAZON.SearchAction<object@type>`) with custom type?
- slots (Custom slot types) - is there any limits for possible values?
- Utterances (samples of user's speeches)
- dialog model
- ❓doesn't have structures (like follow-up and context in Dialog Flow - is it `Dialog model`?)

#### api
- ? could we use this one to sync intents, slots, and samples? https://developer.amazon.com/docs/smapi/interaction-model-operations.html

#### Limits
- [50,000 custom slot values](https://developer.amazon.com/docs/custom-skills/create-and-edit-custom-slot-types.html#custom-slot-type-values),  totaled across all custom slots used in the interaction model.

### Actions on Google (Dialog Flow)
#### model
- intents, utterances
- entities
- follow-ups and context

## Validation input
### Alexa
- [_Although input to a custom slot type is weighted towards the values in the list, it is not constrained to just the items on the list. Your code still needs to include validation and error checking when using slot values._](https://developer.amazon.com/docs/custom-skills/handle-requests-sent-by-alexa.html)

### Google


## ⬜️ Comparison Template
```
### Alexa

### Google

```

# Improvement (should convert to issues once finish comparison)
- Alexa intent name should be in camel style - so we should convert it on-fly to kebab style
- Alexa have native intents - `AMAZON.HelpIntent`, `AMAZON.Next` we should map them to original handlers (for example create folder `amazon` which would have `help-intent.js`, `next.js` and etc. and execute appropriate handlers.
- verify whether we need a progressive response and once we need to implement it:
  - implement [hack actions on google](https://plus.google.com/+EugeneKrevenets/posts/drd4Tj8AwXg)
  - and Alexa

# Questions to Alexa team
- we don't have session attributes for `AudioPlayer`, `PlaybackController` does it mean that we can't hold the index of current playing song in session attributes? And why so?
- we can [add a track to the queue](https://developer.amazon.com/docs/custom-skills/audioplayer-interface-reference.html#play). So what is the max length of the queue?

# Frameworks or App which have common business logic for both Amazon Alexa and Actions of Google
- https://github.com/tartanguru/alexa-assistant
- Jovo framework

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

