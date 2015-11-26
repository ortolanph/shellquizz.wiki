shellquizz - How to
===================

Quizz Model
-----------

The quizzes on this game are consisted in three files:

1. a quizz file, where there are some configurations and pointers to about file and questions files
2. an about file, that is a html file that will be displayed before the questions
3. a questions file, where there are the questions

Creating the `.quizz` file
--------------------------

The quizz file is just a <code>key-value</code> file. The layout should be:

  <table>
   <tr><td><strong>Key</strong></td><td><strong>Meaning</strong></td></tr>
   <tr><td><code>quizz.title</code></td><td>The title of the quizz</td></tr>
   <tr><td><code>quizz.author.name</code></td><td>The name of the author of the quizz</td></tr>
   <tr><td><code>quizz.author.email</code></td><td>The author's email</td></tr>
   <tr><td><code>quizz.questions</code></td><td>The question file</td></tr>
   <tr><td><code>quizz.about</code></td><td>The about file</td></tr>
  </table>

Creating the `.about` file
--------------------------

Just create a simple html file and tell everybody why they should play your quizz!

Creating the `.questions` file
------------------------------

The `.questions` file represents a list of the questions that the program will read and show to the player.

It contains the questions, a list of five choices and the correct answer, that is one of the choices listed before, like the layout below:

`QUESTION;CHOICE_1;CHOICE_2;CHOICE_3;CHOICE_4;>CHOICE_5;ANSWER`
  
**WARNING:**

   Due to a known bug, if the choices or answer contains blank spaces. Replace by underscore. E.g.:

`To be or not to be?;That's the question;What is nobler to the soul;True;False;Maybe;That's the question`

   should be

`To be or not to be?;That's_the_question;What_is_nobler_to_the_soul;True;False;Maybe;That's_the_question`

We're making our efforts to accept spaces or to confirm that it's not possible anyway. There's an issue on (Github) to try to solve this problem. [[Issue 1|https://github.com/ortolanph/shellquizz/issues/1]]

Installing
----------

Just place the three files into the `/usr/share/shellquizz/quizzes` folder to start all the fun!

**IMPORTANT:** You must have admin rights to install a new quizz. I'm researching a way to make it easier to users install new quizzes. Someday I will put this on home folder, just to you create your own quizz. [[Issue 2|https://github.com/ortolanph/shellquizz/issues/2]]

Thanks for using shellquiz! Have fun!