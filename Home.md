# Welcome to the poker wiki!

## To Build

Change to a suitable base directory.

    > git clone https://github.com/ajsparle/poker
    > mkdir bin
    > cd bin
    > javac -d . ../src/poker/*.java
    > jar -cfe poker.jar poker.Counter poker

## To Run using standard input

    > cat poker-hands.txt | java -jar poker.jar

## To Run as a file parameter

    > java -jar poker.jar poker-hands.txt