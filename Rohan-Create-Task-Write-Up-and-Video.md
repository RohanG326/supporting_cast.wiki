[Video](https://www.loom.com/share/0fc21c7726b5472e9825737f7c61e5ec)  
https://apcentral.collegeboard.org/pdf/ap-csp-student-task-directions.pdf  
3a. The overall purpose of this program was to cycle a random question based on how many questions a user wants and then display them on screen with a text box to answer. If you get the questions correct, then it updates your score based on how many you get correct. In the video, I demonstrated the runtime of a user giving an input in the form of the number of questions they want, and then the prompt showed up, with a question and answer box. When I put in the correct answer, it kept iterating for how many questions the user wanted, and then stopped once the desired amount was finished. After, it gave a prompt saying "well done" if they scored any points, and nothing if they were wrong. Also updated with a score counter.  
3bi. 
"   let question1 = new Trivia('Chile?', 'Santiago', 1);
    let question2 = new Trivia('France?', 'Paris', 1);
    let question3 = new Trivia('Czech Republic?', 'Prague', 1);
    let question4 = new Trivia('Portugal?', 'Lisbon', 1);
    let question5 = new Trivia('Ethiopia?', 'Addis Ababa', 1);


    const qarray = [question1, question2, question3, question4, question5]"  
3bii.
"for (let i = 0; i < questions; i++) {
            const randomValue = qarray[Math.floor(Math.random() * qarray.length)];
            let guess = prompt("What is the capital of " + randomValue.question);"  
3b.The name of the array was qarray, and a specific value within the array was called using randomValue. The data contained in the list are questions in a random question bank. The selected list manages complexity because I defined different questions as objects using a class and constructor method. The array's elements 
