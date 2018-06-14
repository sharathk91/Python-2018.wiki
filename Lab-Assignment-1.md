**Team ID:** 18

**Name:** Sharath Koppu, **Class ID:** 16

**Name:** Madhukar Reddy, **Class ID:** 37

**Lab Assignment 1**

[Youtube Link](https://youtu.be/iM2bnzxybXU)

**Introduction**

The following report is about the Python basic programming that includes basic features and OOPS Concepts.

**Objective**

* The Main features in this assignment involves about Lists,tuples,Sets,Numpy,Random numbers,Arrays,Dictionary,Classes,Methods,String Manipulations and OOPS Concepts.
* First Program is about the Password Validation using loops and Regular Expressions
* Second Program is about Getting Middle word, Longest Word and Reversing words in the sentence
* Third Program is about finding the triplets whose sum is zero from the given list
* Fourth program is about finding the common elements and difference from two lists
* Fifth program is about the Classes and OOPS concepts
* Sixth program is about finding the most frequent item in the list 

**Question1**

1.**Password validation** 

**Approach:** Take the input string from the user and by using Regular Expressions find out each validation using loops and display the message appropriately.

![ValidatePassword](https://github.com/sharathk91/Python-2018/blob/master/LabAssignment1/Documentation/passwordvalidate.png)

2.**Show Middle word, Longest word and Reverse the sentence**

**Approach:** For finding the middle word, first find the length of the word.If the length of word is even then middle word is value of the middle index value and value of (middle index - 1) else it is the value of the middle index value.For finding the longest word, find the sorting order of the string using the length of word and the longest word is the value of last index value. For finding the reverse of the sentence, loop through each word of sentence and append the reverse of each word into the list which gives the reverse of the sentence.

![Sentence ](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment1/Documentation/sentence.png)

3.**Find the triplets whose sum is zero**

**Approach:**  Using combinations package, find the combinations for given list containing the three numbers. Loop each sequence and find whose sum is zero and print that sequence.

![Triplet](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment1/Documentation/triplets.png)

4.**Find the common and different elements from both the lists**

**Approach:** Take two lists, iterate the list for each word and check whether each of word in list1 is there in list2. If it is present, then append that word to a list which should be a list of common words else append that elements into the other which should be the elements which are not in common. Iterate second list, and find elements which are not in first element that should fetch uncommon elements.

![commonelements](https://github.com/sharathk91/Python-2018/blob/master/LabAssignment1/Documentation/commonelement.png)

5.**Library Management System**

**Approach** Define the class Person with constructor and assign values of name,phno using setter methods.Display the details using getter methods. Now define the class student that inherits all members and extends the person class and map the student id,library class too extends and inherits the person and maps and displays the employee id with setter and getter methods

![Lib system](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment1/Documentation/Librarysystem.png)

![Libsystem1](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment1/Documentation/librarysystem_1.png) 

6.**Most frequent item**

**Approach:**  Using numpy library,define the vector size of 15 with values ranges between 0 and 20.using the predefined method bincount with maximum repeated will be the most frequent item in that list.

![Frequentitem](https://raw.githubusercontent.com/sharathk91/Python-2018/master/LabAssignment1/Documentation/frequentvalue.png)

**Conclusion:** The above programs are the applications of whatever concepts we learned from beginning. This helps to think the logic and apply the features practically.

**References:**
* https://stackoverflow.com/
* https://www.geeksforgeeks.org/python-language-introduction/
* https://www.youtube.com/