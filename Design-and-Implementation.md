# Language design and implementation overview

## Language design
The user(most likely a student) will be using this program as a way of creating an academic calendar in a more "human" fashion. The user, instead of inputting complex code that requires a complicated syntax, is able to create a calendar with everyday language. For example, if the user wanted to say that there is an English class from 9:00 a.m. to 3:00 p.m. on 8/1/2018, the user will just have to input: "English class: Starts at 9:00 a.m. Ends at 3:00 Beginning 8/1/2018.
When the program receives an error in the syntax, it will try to find where the error is in order to allow the user to fix the error more easily. As the project is based around iCal, this is also built on upon the iCal4j. This project turns a text file into a calendar file. Compared to the messy iCal4J, this project is easier to use and more user-friendly. 

## Example computations

One important aspect of the program is being able to turn a piece of natural language into a machine language. When parsing the input, the program first separates the line into chunks based on the whitespace, then analyze each chunk to see if they are in the correct format, giving an error if the program reads otherwise. 

## Language implementation

At the beginning stages of my program, it seemed more like an internal DSL as the program is based on iCal4J and is just working on making it easier to use. Then, as the project progressed further, I made the program read a file and turn it to another format, and as the program progresses further, I am inching closer and closer to an external DSL, which is what I picture the project to be. For the host language, I chose java mainly because of my familiarity with it and also how the class-oriented language fits in very well with the idea of a calendar. In a nutshell, what this program is striving for is for students to be able to use this program with little knowledge of programming. Which is why I have set a lot of details on the calendar itself as made that if they wanted to change them, they will have to do some work to change it. 
