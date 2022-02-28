Runtime One Minute Video: 
[Video Link](https://www.loom.com/share/7084cd7f4d674e5db8a27630eab9b727)

***

Write Up: 
# 3
## 3a. Provide a written response that does all three of the following
### I. Describes the overall purpose of the program
The overall purpose of the program is to quiz users on trivia questions. There is a bank of questions(currently 15 questions but the way that the program is created makes it extremely easy to add questions). When the user inputs an answer the program tells them if they got the answer correct or not, and if they got it wrong, it tells them the correct answer. It also has a running tracker of the user's score to keep track of how many questions the user has answered correctly.
### II. Describes what functionality of the program is demonstrated in the video
In the video, I answer questions, and I get some right and get others wrong to demonstrate what happens when a user enters correct vs incorrect answers. 
### III. Describes the input and output of the program demonstrated in the video
When you enter a correct input to the prompt, it will display “correct” and increase your score by one, however, when you enter an incorrect input to the question, it will display an “incorrect”, and will tell you the correct answer

## 3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.
### I. The first program code segment must show how data has been stored in the list
question1 = Trivia("Who won the world series in 1988 ", "Dodgers")
question2 = Trivia("Who won superbowl 50 ", "Broncos")

questionList = [
    question1, question2, question3, question4, question5, question6, question7, question8, question9, question10,
    question11,question12, question13, question14, question15
]

### II. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose 
random_value1 = questionList[rand.randint(0, len(questionList) - 1)]

return render_template("createtask.html", randomvalue=random_value1, score1=score1, display=display)

(On Front End-question being displayed): `<h2 style="color:midnightblue">{{ randomvalue.question }}</h2>`

## THEN PROVIDE A WRITTEN RESPONSE THAT DOES ALL THREE OF THE FOLLOWING
### III, Identifies the name of the list being used in this response
The name of the list is called questionList, as it is a list of questions

### IV. Describes what the data contained in the list represent in your program
The data containted in the list represents the different questions that can be asked to the user, in question I, we see question1 and question 2 being created, which each question getting a question, and answer, and then we see the questionList adding all the different questions to itself

### V. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list
If I didn't use the list, the program would have been much more different because I would have had to manually display/hard code every question and there would have been much more code that I would have to make. By making a list, we can save a lot of time and code by just using the list and iterating through it. 

## 3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure

### I. The first program code segment must be a student-developed procedure that:
### Defines the procedure’s name and return type (if necessary)
### Contains and uses one or more parameters that have an effect on the functionality of the procedure
### Implements an algorithm that includes sequencing, selection, and iteration 
def createtask():
    global score1
    global display
    global state
    display = " "
    h = request.args.get('answer', '')
    userinput = request.form.get('userinput')

    if state:
        display = " "
    else:
        if userinput == h:
            score1 = score1 + 1
            print("it works")
            print(score1)
            display = "Correct!"
        else:
            # questionList.remove(random_value1)
            print("it doesnt work")
            display = "Incorrect, the correct answer was: " + h

    random_value1 = questionList[rand.randint(0, len(questionList) - 1)]
    state = False
    return render_template("createtask.html", randomvalue=random_value1, score1=score1, display=display)


### The second program code segment must show where yourstudent-developed procedure is being called in your program.

`<form action="/ct/createtask/?answer={{ randomvalue.answer }}" method="POST" class="form" style = "position: relative; text-align: center;">`
        `<h2 style="color:midnightblue">{{ randomvalue.question }}</h2>`
        `<input type="text" placeholder="Enter Your Answer" name='userinput'>`
        `<button type="submit">Submit</button>`
    `</form>`

##THEN PROVIDE A WRITTEN RESPONSE THAT DOES BOTH OF THE FOLLOWING:

### III.

### IV.

