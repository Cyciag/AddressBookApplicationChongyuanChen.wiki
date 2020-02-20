CS 401 Project 1 Wiki:
### Section A : Description
A1) Currently the program works without any major bugs/errors that I can find. However, the test file that I used contained all the information required for all address entries meaning that it contained all 8 fields of information(first name, last name...). The program will get confused when the file contains missing information on an entry. Every user input should be ok since we take all inputs as strings with the exception of the zip code which will be handled by a try catch statement when prompting for the zip.
A2) The addressBookApplication class is the main class of the program that prompts the user for a menu choice. The Menu class contains the bulk of the code with methods to read and add entries from input, read from file, delete entries, listing, and terminate. When reading in inputs from a file or a user, I created an extra array as a temporary variable to keep track of the "current" entry. Once an entry has finished reading I would create an object of addressBookEntry using information in the array and put it into the AddressBook. Most of these methods takes in an addressBook object as a parameter and performs operations on it. The addressBook object contains an arrayList of addressEntry objects which is a single entry in our list. In terms of O(n) I think that the program in its current state is not very time efficient as it contains many unnecessary loops. The loops were created for clarity on my side. My guess would be that O(n) would be larger than 3x 4x or maybe 5x. Bubble sort was used to sort the strings in alphabetical order.

### Section B: Javadoc
There are javadoc comments included in the code.I couldn't figure out how to get the Javadoc URLs so I included them in the zip folder together with the code. The javadoc URLs for the menu class was also not being properly generated but I don't know why.

### Section C: UML
Screenshot(13) under code section(couldnt figure out how to put screens in wiki)

### Section D: Screenshots
Screenshots(17-21) under code section, test files also included
17 = D1, 18 = D2, 19 = D3, 20 = D4 

### Section E: Commits
commit.png under code section

### Section F: Youtube Demonstration
The demonstration only DEMONSTRATES the code, for better explanation look for comments in the code.
http://youtu.be/PjbX4UpNSxg?hd=1