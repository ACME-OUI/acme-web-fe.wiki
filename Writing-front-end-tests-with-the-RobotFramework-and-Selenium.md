The RobotFramework is a generalized testing framework that can work with many languages, and by using the Selenium Library, allows us to exercise the front end as though a user were sitting there clicking their way through it. The setup is fairly easy, simply pip install robotframework, then go [here](https://code.google.com/p/robotframework-seleniumlibrary/downloads/list) and download the selenium library. Once you have downloaded and unzipped the library, cd to it and run python setup.py install.

A test file takes the following form:

    *** Settings ***
    List Of Settings

    *** Test Cases ***
    Text to print when test starts
      Setup Keywords
      Keyword1 Keyword2  argument
      Keyword3
      Teardown Keywords


Each file can contain as many test cases as you would like. An important thing to note is that words separated by one space are considered part of the same keyword, so for example Keyword1 Keyword2 is actually just one keyword, with two words in it, and then the argument after it must have two spaces to differentiate it.

The following are a couple simple tests for the acme-web-fe running locally. the '<- words' are added by me as comments, if you want to test the following out, remove them and then run it. A robot test is run by running the pybot testfile.txt command, where testfile.txt is the file with your test cases.



    *** Settings ***
    Library       Selenium Library  <- Importing the selenium library

    *** Server is up Test ***
    Testing if the server is up and running  <- a comment that is printed to the terminal before the test starts
      Start Selenium Server   <- starts the selenium server
      Open Browser  http://localhost:8000/acme/   <- opens your default browser and points it at localhost
      Maximize Browser Window
      Page Should Contain  The company name in the Road Runner cartoons is ironic   <- this asserts that somewhere on the page is the text "The company name in the Road Runner cartoons is ironic" if this is true, the test passes
      Close Browser  <- teardown 
      Stop Selenium Server  <- more teardown


    *** Login Test ***
    Tests user login, not working yet
      Start Selenium Server
      Open Browser  http://localhost:8000/acme/login?next=/acme/
      Maximize Browser Window
      Input Username  testuser  <- inputs the text "testuser" into the Username field
      Input Password  testuser  <- inputs the text "testuser" into the Password field
      Click Button  sign-in  <- sends the click event to a button with the id="sign-in"
      Page Should Contain  successfully loged in  <- checks that the page now has the login success text
      Close Browser
      Stop Selenium Server
