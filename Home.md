Welcome to the SE2-Project wiki!

# Group: APIcoltori

Participants:
* Simone Lever
* Giulia Peserico
* Giulia Carocari
* Michele Tessari
* Edoardo Zacchi

apiary: https://apicoltorise2project.docs.apiary.io/

heroku: https://apicoltori-se2-project.herokuapp.com/

### Beekeeper is an API for simple task and exam management.

## The idea
There are __users__, who are both students and teaching assistants depending on their role in an exam. Users can create __tasks__ and group them into __topics__; these tasks become available to everyone and can require either a short- or long-paragraph answer or multiple choice.

To submit tasks to other users, a teaching assistant creates an exam (either in _exam_ or in _crowdsourcing_ mode). He specifies deadlines and starting date, a set of compulsory tasks who are submitted to every student and a task pool (a collection of topics and quantities) from which tasks are drawn for every student depending on the type of the exam. Each exam is taken from a collection of users called a __class__. The main teaching assistant can define a set of __collaborators__ who will have the right to edit the exam.

An exam is divided in two phases: a delivery phase where students take the exam and a peer review phase where other students comment on their colleague's __submissions__.

In the first phase a student can retrieve the tasks he has to answer for an exam, submit his answers (__submissions__) to each task until the delivery deadline; from this point no more submissions will be accepted.
The time from the delivery deadline to the review deadline is dedicated to peer review. Each student will get another student's submissions to an exam and he can then comment on what has been answered.
After the end of the second phase teaching assistants can review the student's answers and reviews.