# Database schema
### questions table
* question
* correct_answer_id

### answers table
* question_id
* answer

### tags table
* name

### question_taggings table
* question_id
* tag_id

### answer_taggings table
* answer_id
* tag_id

# MVPs
1. Users can invoke and stop the app using custom hotword (“Okay Google, let me talk to CodeUp”, “stop”)
2. Users can choose a category and a desired number of questions.
3. Basic trivia logic (looping through questions, and responding to correct answers)
4. Full functionality (keeping track of scores, multiple play-through, error-handling)
5. Demo site

## BONUS
* Alexa Skill
* Live demo on demo site
* Live stats on coding subjects

## Backup Ideas
MessengerGo - users send messages to each other but can only view the message at a predetermined location (message would display based on GPS location)

## Weekend Work
* Understand MERN stack - everyone
* Learn Actions on Google, DialogFlow - everyone
* Wireframes - Ken
* MVPs and state - Shasha
* Schema - Farah
* Summary and description - Jacob
