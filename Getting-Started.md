# Introduction
The quick start assumes that you already have an IOS/Android app ready. It also assumes that you already have a Firebase project setup and have tested the app using the 'notification' feature from the firebase console.

## Parameters you need from the Firebase project settings. 
Consult firebase documentation on how to create a project. Once created, you will need the following parameters from under the `Cloud Messaging` tab under `Project settings`.

* Server Key.
* Sender ID.

## Cloning the projects:

Step 1: `cd [some directory]`

Step 2: `mkdir GIMMMCLIENT`

Step 3: `cd GIMMMCLIENT`

Step 4: `git clone --recursive git@github.com:rajeshkhumanthem/GIMMMCLIENT.git`
        GIMMMCLIENT contains 2 git submodules GIMMM & GIMMMLIB. The recursive option will fetch both the submodules. 

## Building the GIMMM daemon.

Step 1: `Open GIMMM/GIMMM.pro in your QT Creator IDE.`
 
Step 2: `Go to project settings`. By default QT Creator tries to do a shadow build. We want to build the daemon in the source directory for convenience. 

Step 3: `Select 'Build' under Build & Run and uncheck 'Shadow build'.`

Step 4: `Build the project. ` Upon successful build you should see the `gimmm` executable inside the source directory.

## Running the GIMMM daemon.
By default QT Creator will run the daemon in a terminal. We will update the run setting so that it is run inside the IDE instead for convenience. 

Step 1: `Go to project settings.`

Step 2: `Select 'Run' from the left pane under 'Build & Run'.`

Step 3: `Unselect 'Run in terminal'.`

Step 4: `Update the 'config.ini' file with relevant settings.` Under the FCM_SERVER section add the `Server Key `and `Sender ID` from above. The host and portno defaults the the FCM beta server. This is the environment you will build and test against. Leave the default until you are ready to promote to production.

Step 5: `Click the run icon.`

At this point the daemon should successfully establish a connection with the FCM server and print the following heartbeat message under the 'Application Output' tab:

`RX[1]:Recieved keepalive from FCM `

## Receiving an UPSTREAM message.
At this point any upstream message send to the sender id above should arrive here. The message will be printed in the 'Application Output' tab. If there is a BAL connected, the message will also get forwarded to it.


