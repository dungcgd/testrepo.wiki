1. Under Build Settings, in Packaging, make sure the **Defines Module** setting for that framework target is set to “Yes".
2. Under Build Settings, in Packaging, make sure the **EMBEDDED_CONTENT_CONTAINS_SWIFT** is set to "Yes". 
3. In file .m you want use swift code , import module like : 
   **@import SocketIOClientSwift;**
4. If in project you want use Realm and socketio, you need **import Realm first** then you pod socketio into project. 
And Fun!

