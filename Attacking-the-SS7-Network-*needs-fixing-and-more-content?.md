

In order to attack the SS7 Network's real life targets you first must have access. It is often provided by VoIP providers, SMS providers, HLR lookup web application providers etc. You just need to dig deeper to find a suitable provider or do your recon targeting misconfigured hardware.


Sigploit's SS7 Module provides to modes of attacks 1)Simulation Mode 2)Live mode.

Live Mode

In case you succeeded to get the access you can jump right into the Live mode and use the parameters that are provided by your provider. The providers will provide you with the following parameters

    The global title you will use
    The point code you will use (client PC)
    The peer point code of the provider (Peer PC)
    The IP address of the providers peer for SCTP associations and the used port (Peer IP, Peer Port)

All you need to do is to have a static public IP assigned to the server/machine running the code and the provider will allow you access from his side (Peer PC) and route it so you can reach all the other mobile network operators your provider is connected to

Simulation Mode

If you dont have access yet, and you want to gain a deeper understanding  of these attacks and critically of such a threat, you can try out the Simulation mode. The project provides the server side code for each and every attack that simulates the corresponding Nodes responsible for the requests. The server side jar files be found under "SigPloit/Testing/Server/Attacks/". 


Each server side code provides the hard coded values that you need to use on the client side to simulate the attacks