# Source

https://stackoverflow.com/questions/23353173/unfortunately-myapp-has-stopped-how-can-i-solve-this

# Question

*Unfortunately MyApp has stopped. How can I solve this?*

I am developing an application, and everytime I run it, I get the message:

Unfortunately, MyApp has stopped.
What can I do to solve this?

> About this question - obviously inspired by [What is a stack trace](http://stackoverflow.com/questions/3988788/what-is-a-stack-trace-and-how-can-i-use-it-to-debug-my-application-errors), and how can I use it to debug my application errors?, there are lots of questions stating that their application has crashed, without any further detail. This question aims to instruct novice Android programmers on how to try and fix their problems themselves, or ask the right questions.

# Answers

## 1. community wiki

The Problem
Your application quit because an uncaught RuntimeException was thrown.
The most common of these is the NullPointerException.

How to solve it?
Every time an Android application crashes (or any Java application for that matter), a Stack trace is written to the console (in this case, logcat). This stack trace contains vital information for solving your problem.

![Android Studio](https://github.com/vmlinz/stackoverflow-android-top100/raw/master/assets/002-a01-android-studio.png)
Finding the stack trace in Android Studio

In the bottom bar of the window, click on the Android button. Alternatively, you can press alt+6. Make sure your emulator or device is selected in the Devices panel. Next, try to find the stack trace, which is shown in red. There may be a lot of stuff logged into logcat, so you may need to scroll a bit. An easy way to find the stack trace is to clear the logcat (using the recycle bin on the right), and let the app crash again.

![Eclipse](https://github.com/vmlinz/stackoverflow-android-top100/raw/master/assets/002-a02-eclipse.png)
Finding the stack trace in Eclipse

In the top right corner, click the DDMS button. If it is not there, you might need to add it first using the Open Perspective button to the left of the Java button. You will find the logcat pane at the bottom. First, make sure your device is selected in the topleft devices panel. Next, try to find the stack trace, which is shown in red. Again, there may be a lot of stuff logged into logcat, so you may need to scroll a bit. An easy way to find the stack trace here is to clear the logcat (using the clear log button on the top right), and let the app crash again. You should also click on the package name of your app, if it is not already selected. This will filter out only the log message made by your app.

I have found the stack trace, now what?
Yay! You're halfway to solving your problem.
You only need to find out what exactly made your application crash, by analyzing the stack trace.

Read up on stack traces in "What is a stack trace, and how can I use it to debug my application errors?"

I still can't solve my problem!
If you've found your Exception and the line where it occurred, and still cannot figure out how to fix it, don't hesitate to ask a question on StackOverflow.

Try to be as concise as possible: post the stack trace, and the relevant code (e.g. a few lines up to the line which threw the Exception).

## 2. [Vlad Bezden](https://stackoverflow.com/users/30038/vlad-bezden)

You can use Google's adb tool to get logcat file to analyze the issue.

adb logcat > logcat.txt
open logcat.txt file and search for your application name. There should be information why it failed.
