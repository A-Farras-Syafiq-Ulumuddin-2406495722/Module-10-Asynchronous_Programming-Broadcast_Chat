# Experiment 2.1

![alt text](image/2-1.png)

### How to run
1. open terminal 4x
2. one of the terminal write `cargo run --bin server` the rest are `cargo run --bin client`
3. go ahead to type anything in any terminal that runs client

### What is this actually?

You can see from the image that the left most terminal is where the server are running and the first three line of the output is shown that there is 3 clients that are connected to the server. In `Client1` has typed 'hello from client1', then the server get the message and spread it to other clients and itself that is why you could see everyone got the same messages, which is also why you could see that is from server not from client when gaving the messages. This happend to other clients too.

# Experiment 2.2

I found that in `client.rs` and `server.rs` does use the same websocket protocol. In server (line 48), it use TcpListener which bind to that websocket protocol and for client (line 10), it use kind like ClientBuilder which gets URI that also use the same websocket protocol.

# Experiment 2.3
![alt text](image/2-3.png)

I modify the code by adding a mutable variable that adds the text with the address of the client, which you can see in line 30 in `server.rs` and it make sense because this part of code only send the text only so if we wants to add the client's port then it should put in the same place as the text.