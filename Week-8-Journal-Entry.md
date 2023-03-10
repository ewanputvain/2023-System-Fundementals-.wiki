**I/O Lab**

Everything went pretty smoothly in this lab, we started off using device manager to play around with input and outputs. With this tool I learned input andoutput addresses are written in hexadecimal. We then used the performance monitor tool in this lab we learned about counters and how they track disk data and put it into a graph. There were no major issues that i had in this lab and it was pretty straightforward the only thing that came out a little funky looking was the graph that I created in the performance monitor.

Counter- Counters produce data for things like percentages of processor time, disk read and write and other system properties


**Network Reading**

How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer.

Champlain College most likely uses the MAN (metropolitan area network). THis type of network connects multiple Local area networks (LAN) that usually are networks within rooms and individual buildings and combines them into a bigger network scoping over a larger area. Most college campuses use MAN.

Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer.

The OSI Model is a little more complicated in understanding networking and has more layers involved, it is also more outdated and the TCP/IP is used more often. Because of this I think TCP/IP is more useful to understanding networks. This protocol is required when accessing the internet. TCP/IP only has 4 layers to it Application, transport, internet, and network access. OSI has seven layers that act as a sort of blueprint to how physical networking is done.

Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?

To start i would see if i could access the website with another device on the network to see if its the network having trouble or the computer One way to test if multiple devices are affected is to use the ping command. This will tell you what workstations are having problems and exactly where to look for the solution. If it's found to be a problem with only my colleague's computer i would check the port that connects it to the network and maybe try switching cables. Another command that can be used is Tracert, this will tell you whether the problem is coming form inside the company or outside the company like a problem with the website itself.


**I/O Lab 2**

In this lab we used our linux virtual machines to run administrative commands that tested inputs and outputs of different information

Iotop Command-  Quickly help with analyzing whether a system is struggling with disk throughput and is I/O bound

Iostat Command- This shows an output of the cpu utilization from certain vantage points. It also shows the drives and partition outputs on the device such as write and read time 

Ioping Command- This tests the hard drive I/O performance

Sysbench Command- This tests the I/O performance of the devices RAM
