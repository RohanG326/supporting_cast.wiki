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

## Final Product

[Video](https://www.loom.com/share/39ac2521c2224812976c08c03384f3f2)

[Code](https://github.com/RohanG326/supporting_cast/blob/main/createtask/templates/brian_divya_create_task.html)

3a.

i. The purpose of this program is to act as a game where a user is meant to guess a random word. The user will guess one letter at a time until they either run out of guesses and lose the game or successfully complete the word and win the game.

ii. The video shows that there are three different difficulty levels for the user to choose from, with each difficulty level having words of varying lengths that correspond to the difficulty level. The video also shows the process of trying to guess a word along with what happens when you guess all the letters of the word successfully or when you run out of guesses.

iii. The input shown in the video are the letters that the user guesses in the game. The outputs shown in the video are the results of either guessing all the letters of a word successfully or running out of guesses.

3b.

i.

<img width="563" alt="Screen Shot 2022-02-27 at 11 48 07 PM" src="https://user-images.githubusercontent.com/89488588/155944409-13037825-0aa5-48eb-b7b6-995b72a62e1a.png">

ii.

<img width="861" alt="Screen Shot 2022-02-27 at 11 49 56 PM" src="https://user-images.githubusercontent.com/89488588/155944595-61d1ff93-3ce8-474f-98c2-5db7cd7159a1.png">

iii. The names of my lists are fiveLetter, sevenLetter, and nineLetter.

iv. The data contained in the lists represents words that the program can randomly choose to have the user guess in the hangman game. Each list stores a different set of words based on the length of the word. This allows the user to select three distinct difficulty levels to play on, each with their own unique word length.

v. The selected lists allow you to select a specific random piece of data out of a set of data. Without the use of lists, you could only select a nonrandom item, which defeats the purpose of the hangman game, which is to guess the letters in a random word. This allows us to manage complexity because it makes it easier to access one random piece of data. This way we do not have to hardcode all of the possible words into the program.

3c.

i. 

<img width="904" alt="Screen Shot 2022-02-27 at 11 51 42 PM" src="https://user-images.githubusercontent.com/89488588/155944849-c83d8182-6852-4b74-aa08-2bb6c3c4111c.png">

ii.

<img width="710" alt="Screen Shot 2022-02-27 at 11 52 28 PM" src="https://user-images.githubusercontent.com/89488588/155944940-4ab0b709-0b2c-4219-902d-b4f83c433fcc.png">

iii. The identified procedure, guess, checks whether or not the letter that the user guessed is a part of the word. If the letter is not a part of the word, the hangman has a limb added to it and the user is informed that the letter they guessed is not in the word. If the letter is a part of the word, all instances of that letter in the word are filled into the template for the word. This contributes to the overall functionality of the program because without this procedure, there would be no way to check whether or not a letter that the user has guessed appears in the word that they are meant to be guessing.

iv. The first step of the procedure is to make sure that the input is valid. Nonvalid inputs would be blank inputs, inputs that have already been guessed, and inputs consisting of multiple letters. Then we iterate over the word to mark all instances of the letter. If there are no instances of the letter, increase the wrong guess count. The procedure also adds the guessed letter to the checked letters. Then, the procedure executes the program's next steps of updating the game’s status and display.

3d.

i. The first call is when you click the guess button. This action inputs the user’s guess and allows for the guess to be checked.

The second call is when you start the game on the hard difficulty level. If the user starts the game on the hard difficulty level, the guess function is used to give the user one less life compared to other difficulty levels by automatically guessing something that can’t be a part of the word the user is meant to be guessing.

ii. The first call tests a user’s input and determines whether that input appears in the word that the user is meant to be guessing.

The second call tests an intentionally wrong guess to make sure that it is not in the word, thus artificially lowering the amount of lives the user has in the hard difficulty by one life.

iii. The result of the first call is whether or not the user’s guess appears in the word that they are meant to be guessing.

The result of the second call is artificially lowering the amount of lives the user has in the hard difficulty by one life by forcing an intentionally incorrect guess.

