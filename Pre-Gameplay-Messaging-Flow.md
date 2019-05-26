# Menu Flow
### Network Messaging Diagram
```mermaid
sequenceDiagram
Client ->> Game Server: Connection Request
Game Server -->> Game Engine: Add New Player
Game Engine -->> Game Server: Basic Game Objects
Game Server ->> Client: Basic Game Objects
Game Engine -->> Game Server: Menu Options
Game Server ->> Client: Menu Options
Client ->> Game Server: Menu Input
Game Server -->> Game Engine: Menu Input
Game Engine -->> Game Server: Menu Options
Game Server ->> Client: Menu Options (Reject)
Game Engine -->> Game Server: Menu Confirmed
Game Server ->> Client: (Id, Menu Confirmed)
Client -->> Client: Remove Menu
Client ->> Game Server: Ready Start 
```
> **Note:** The server is assumed to be running before the client makes a connection request.
## Three Phase Network Messaging
- **Connection Request:** When the client program is started, the user will input the ip address to connect to the server. The connection request will be sent to the server and the server will respond with three messages: 
   1.  Client Id: used to identify the client uniquely
   2.  Game Objects: the basic objects it should have for viewing the game as a spectator
   3.  Menu Options: the current menu options the player can select. This includes team selection and later on player loadout. 
 - **Menu Input**: Once the player has made their selections, the client program will send them over to the server for verification. This will ensure there are no conflicts between the different clients connected (two clients will not be able to select the same position for example). The server will respond in two ways:
   1. If the selection causes a conflict among the other selections the server has allowed, the server will respond with the updated Menu Options that the player can select from.
   2. If the selection can be accepted, the server will respond with a Menu Confirmed message. The server will also broadcast this Menu Confirmed message to all the other connected clients so they can record this update as well. 
- **Menu Confirmed**: If the player's Menu Input was accepted by the server, then all connected clients will receive this update. It will be accompanied by the *Client ID* to identify which of the connected clients is being confirmed. The client program will remove the menu from the screen to reveal the game waiting underneath to be started. 
- **Ready Start**: the client program will send this message when the player has indicated they are ready to begin the game. 