

# 1. Find Current Age 
**# Description**
This Java program calculates the user's age based on their birth year. It prompts the user to enter their birth year, then calculates their age based on the current year (2022). The result is printed to the console.

***

**# Import statements**
java.lang.*: This package provides classes that are fundamental to the design of the Java programming language. It includes the Object class, which is the root of the Java class hierarchy.

java.util.Scanner: This class is used to read input from the console. It allows the program to get input from the user and store it in a variable.

***

**# Code breakdown**
int cuyear=2022,bbyear,cuage;: This declares three integer variables: cuyear, bbyear, and cuage. cuyear is initialized with the value 2022, which represents the current year. bbyear and cuage are not initialized and will be given values later in the program.

Scanner in = new Scanner(System.in);: This creates a new Scanner object called in that reads input from the console.

System.out.println("Enter Your Brith year");: This prints the string "Enter Your Birth year" to the console, followed by a newline.

bbyear=in.nextInt();: This reads an integer value from the console and stores it in the bbyear variable.

cuage=cuyear-bbyear;: This calculates the user's age by subtracting their birth year from the current year. The result is stored in the cuage variable.

System.out.println("Your Current Age is "+cuage);: This prints the string "Your Current Age is" followed by the value of the cuage variable to the console