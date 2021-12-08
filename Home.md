This bot has been created by Kade Sherry, Yue Yang, and Adam Reimer for the CNIT 381 Final Project. When starting the bot for the first time, one will need to run the command 'ngrok http 5000' in order to get the bots URL that can be pasted into the 381bot.py file. afterwords, the bot can be started by using the command 'python3 381bot.py, from there, the user just needs to enter a chatroom with the bot and begin issuing commands.

[[https://github.com/KadeSherry/381finalproject/blob/main/images/botrun.png|alt=botrunimg]]

The bot has several skills, including those written in Paramiko, Restconf, Ansible, and Genie that allow the user to run different show commands. The commands that are known by the bot are listed below, and can also be viewed by messaging the bot with /help.


* (Paramiko)
For the Paramiko skill, I added two commands, each for running the "show ip interfaces brief" command on each router and output the results to the Webex bot chat:

[[https://github.com/KadeSherry/381finalproject/blob/main/images/Screencap1.png|alt=screencap1img]]

This skill uses the paramiko_kade file's send_command to run the command on either router:

[[https://github.com/KadeSherry/381finalproject/blob/main/images/Paramiko2.png|alt=Paramiko2img]]

And finally, the code in the 381bot.py file displays the commands in the Webex bot chat, allowing the user to view the results of the command for either router:

[[https://github.com/KadeSherry/381finalproject/blob/main/images/Paramiko3.png|alt=Paramiko3img]]

[[https://github.com/KadeSherry/381finalproject/blob/main/images/Paramiko4.png|alt=Paramiko4img]]

[[https://github.com/KadeSherry/381finalproject/blob/main/images/Paramiko5.png|alt=Paramiko5img]]


* (Restconf)
For the restconf skill, I added a skill into the robot that allows it to look at CSR1's routing protocols. By typing in "get routing protocols", the robot uses restconf to access CSR1's routing protocol through the url "https://192.168.56.105/restconf/data/ietf-routing:routing-state". It then fetches the routing protocols for CSR1 and prints it out to the user.

* (Ansible) save run: Save run is an ansible skill that will run a show run command, and from save the output of the command to a file named 'Show_Run_[device name].txt', as shown below:

[[https://github.com/KadeSherry/381finalproject/blob/main/images/ansible1.PNG|alt=ansibleimg1]]

[[https://github.com/KadeSherry/381finalproject/blob/main/images/ansible2.PNG|alt=ansibleimg2]]


  After the output is saved to the text file, the bot will send a message to the user to let them know that the output of the show run command has been saved.

[[https://github.com/KadeSherry/381finalproject/blob/main/images/ansible3.PNG|alt=ansibleimg3]]


* (Genie)

* (Disaster Skill)
For the Genie disaster monitoring skill, I created a skill that utilizes Genie to monitor CSR2's IP address for the GigabitEthernet2 port by typing in "monitor vpn status". This port is used as the VPN peer and VPN destination, so whenever the IP address is changed, Genie will detect the change and automatically reconfigure CSR2's VPN settings for the new IP address. This skill will keep running until explicitly told to stop monitoring.
