# PRISM Task
Goal is to identify and learn the basics about any one of the open source project. I have choosen to go with open-rmf/rmf_traffic

## 1.Project Overview

a. Before getting started with the task I would like to elaborate why I choose open-rmf and in that too why specifically rmf_traffic. The reason behind this is prerequisites, I am a part of a student project(SWARM ROBOTICS) and I have worked with ros2 there since i already knew it's fundamentals I decided to pick something that is related to open-rmf. Open-rmf is a middleware for ros2 and rmf_traffic is the repository built using cpp which allows movement and coordination of bunch of robots together basically interoperability which resonates with my future projects and my student projects future goals too.<br>
b. What does the software do: As mentioned earlier it allows movement of a swarm/a lot of robots in an environment through the means of algorithms designed in cpp.It checks continuosly if two robots are gonna collide or not,if all the robots are at the trajectory/position they should be at a given time,If two robots are gonna collide then rmf_traffic decides the best possible mathematical solution to resolve collision.<br>
c.What problem does it solve: It solved the problem of different robots not being able to work together. Say I buy two robots(A and B) then when these pass through the same lane or route their failsafe will be triggered by the sensors input that they are gonna collide and both will stop and hence both will fail to do their work. rmf_traffic solves this problem brilliantly just as I explained in point b.<br>
d.Who would typically use it: It can be used anywhere there can be a conflict of path/trajectory between multiple robots<br>
Note:open-rmf is built on top of ros2

## 2.Repository structure
![](structure.png)<br>
Here the main content is in rmf_traffic path:<br>
![](rmfTraffic.png)

## 3. Technologies Used
Programming language: rmf_traffic relies on cpp mainly but open-rmf also consists of repos that have used python and rust(unfortunately I don't have a lot of info about those repos)<br>
Frameworks or libraries:rmf_traffic is extremely lightweight and barely relies on any external libraries except it's own sister open-rmf code,FCL and Eigen<br>
Build tools: pure CMake , colcon and c++ compiler(specifically c++17)<br>
Databases: I dont think it has any databases(Since it usually deletes past data)<br>

## 4.Contribution workflow
a. Yes it has a contributing.md<br>
b.Issues are used to highlight any bug(they can be created by both contributers/maintainers or normal people), for beginners it is really useful to get started and make their first contribution to the project by solving a issue<br>
c.You have to test the issue locally then solve the issue and finally commit and submit a pr once you are done with the dco(developer certificate of origin)(this was a mistake i had made, i had forgot to sign the dco hence i had to close my first pr and submit a new one which then got approved recently and i am waiting for it to get merged)

## 5.Something interesting about it
One thing I find interesting about is it's complexity and how so many humans keep it working. The maths involved is pretty deep and let's just not talk about the kinematical vectors problem. There is a lot to learn about this project.