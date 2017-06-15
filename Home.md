# Introduction:

# Keywords:
  * **FCM CONNECTION SERVER**:
  * **GIMMM** - Session layer. One half of the FCM Application server. Handles all messages as defined in the FCM Appserver XMPP protocol. It however doesn't process the application messages. It simply forwards them to the **GIMMMCLIENT**.
  * **GIMMMCLIENT** - Business layer. This is where the application messages are handled. This is the second half of the FCM Application server.  

# Use case:

IOS/ANDROID APP <----> FCM CONNECTION SERVER <-----> GIMMM<-->GIMMMCLIENT                

GIMMM: Session layer. Responsible for handling all the nitty gritty details of connecting and maintaining a connection with the FCM connection server. It implements fully compliant with the XMPP protocol specified at . It receives **_upstream_** application messages from an IOS/Android device via the FCM servers and forwards them to the GIMMMCLIENT for business level procession. It also receives downstream messages originating from the GIMMMCLIENT and uploads them to the FCM Server who then forwards it to the IOS/ANDROID APP.

# Quick Start

Step 1: git clone 
The project has 2 git submodules inside it:
1. GIMMM
2. GIMMMLIB
GIMMM is the session layer implementation of the XMPP FCM App server. It's main job is to handle all non business specific messaging with the FCM connection server like heartbeat, control messages etc along with passing the application messages to the business layer. 


Step 2: Update the 'config.ini' in the GIMMM submodule.

