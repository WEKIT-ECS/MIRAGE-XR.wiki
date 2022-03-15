## Example scene with Orkestra implementation inside MirageXR. 

Scenes 

/OrkestraLib/Example/OrkestraScene.unity 

Scripts  

/OrkestraLib/Example/ExampleOrkestra.cs 

Creates the connection with the Orkestra Server and manage the info input/output. 

The most important steps are the following: 

##### Connection with Orkestra 

    Subscribe to the user and application events channel. 

    Register the type of message that the app would manage. 

    Install the socket library 

    Create the connection with the server 

```csharp 

void Start() 

    { 

        UserEvents += UserEventSubscriber; 

        ApplicationEvents += AppEventSubscriber; 

  

        // Register custom events to be used in the app 

        RegisterEvents(new Type[]{ 

            typeof(ExampleOrkestraMessage), 

        });  

        OrkestraWithHSIO.Install(this, (graceful, message) => 

        {  

Events.Add(() => 

            { 

                if (!graceful) 

                { 

                    Debug.Log(graceful); 

                } 

                else 

                { 

                    Debug.LogError("Error: "+message); 

                } 

            }); 

        }); 

        try 

        { 

            // Start Orkestra 

            Connect(() => 

            { 

                Debug.Log("All stuff is ready"); 

            }); 

  

        } 

        catch (ServiceException e) 

        { 

            Debug.LogError(e.Message); 

        } 

    } 

``` 

##### Send information. 

    Channel.User  

    Send the information to a specific user. 

    In this specific example we send the info to all the user except the user who sends the message. 

    Channel.Application 

    Send the information to all the users in the same room. 

 

```csharp 

    public void SendUserMessage() 

    { 

        //Send to the user I want 

        //For the example we will send it to everyone except the actual user 

        foreach(string userid in Users.Keys) 

            if(userid!=agentId) 

                Dispatch(Channel.User, new ExampleOrkestraMessage(this.agentId, messageInput.text),userid); 

    } 

    public void SendAppMessage() 

    { 

        Dispatch(Channel.Application, new ExampleOrkestraMessage(this.agentId, messageInput.text)); 

    } 

``` 

 

##### Subscribe to the user and application channel so the app will receive the events sent by other users. 

 

```csharp 

void UserEventSubscriber(object orkestraLib, UserEvent evt) 

    { 

        if (evt.IsPresenceEvent()) 

        { 

            // Start session only when user is logged in 

            if (evt.IsUser(agentId) && evt.IsJoinEvent()) 

            { 

                Debug.Log("Logged as '" + evt.agentid + "' ");                

            } 

        } 

        else if (evt.IsEvent(typeof(ExampleOrkestraMessage))) 

        { 

            ExampleOrkestraMessage eom = new ExampleOrkestraMessage(evt.data.value);            

            Events.Add(() => { 

                userContext.text = eom.message; 

            });            

        } 

    }  

    void AppEventSubscriber(object sender, ApplicationEvent evt) 

    { 

        if (evt.IsEvent(typeof(ExampleOrkestraMessage))) 

        { 

            ExampleOrkestraMessage eom = new ExampleOrkestraMessage(evt.value); 

            if (eom.sender != agentId) 

            { 

                Events.Add(() => { 

                    appContext.text = eom.message; 

                }); 

            } 

        } 

    } 

``` 

/OrkestraLib/Example/Messages/ExampleOrkestraMessage.cs 

#### Create the message that the app will send through Orkestra 

```csharp 

namespace OrkestraLib 

{ 

    namespace Message 

    { 

        [Serializable] 

        public class ExampleOrkestraMessage : Message 

        { 

            public string message; 

            public ExampleOrkestraMessage(string json) : base(json) { } 

            public ExampleOrkestraMessage(string userId, string message) : 		base(typeof(ExampleOrkestraMessage).Name, userId) 

            { 

                this.message = message; 

            } 

            public override string FriendlyName() 

            { 

                return typeof(ExampleOrkestraMessage).Name; 

            } 

        } 

    } 

} 

``` 