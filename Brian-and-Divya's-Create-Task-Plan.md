Description: 

Hangman type game where a user has to guess a word or phrase. The length and difficulty of the word or phrase will depend on the user selecting an easy, medium, or hard difficulty setting. The easy difficulty could be a 5 letter word, the medium difficulty could be a 7 letter word, and the hard difficulty could be a two-word phrase. Regardless of difficulty level, the user guesses one letter at a time. For each letter the user guesses correctly, all occurrences of that letter in the word or phrase get filled in. For each letter the user guesses incorrectly, a limb is added to the "hangman" up until a specified total amount of limbs, at which point the user receives a message telling them what the correct word or phrase was along with telling them that they have lost that round.


Requirements:
- [x] Instructions for input

The user with have to input letters in order to attempt to guess a word or phrase

- [x] Use of at least 1 list

A list will be used to store possible words or phrases that could be chosen for a user to guess. Possibly include an API to generate random words or phrases to avoid a hard-coded list of words and phrases.

- [x] At least 1 procedure

A procedure will be needed to determine whether the user's guess is correct or incorrect. The procedure could be named checkGuess. The procedure would check if the user input matches any of the letters of the word or phrase that they are supposed to be guessing. If they guess a letter that does appear in the word or phrase, the procedure would return true and if the letter they guess does not appear in the word or phrase the procedure would return false.

- [x] An algorithm that includes sequencing, selection, and iteration that is in the body of the selected procedure

Sequencing and selection will be demonstrated through the user making a guess and based on whether or not that guess is correct, either their correct letter will be filled into the word template or the "hangman" will have a limb added to them. Iteration is the loop that allows the user to guess another letter after a previous guess.

- [x] Calls to your student-developed procedure

The procedure will be called when the user starts the game and can be called again if the user chooses to play again.

- [x] Instructions for output (tactile, audible, visual, or textual) based on input program functionality

Output is a combination of the hangman gaining additional limbs, combined with letters being filled into a word or phrase template when the user guesses correct letters.