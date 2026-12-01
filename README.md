# JavaFX socket chat

A JavaFX desktop client and a threaded TCP server for exchanging messages. Each client receives a number when it connects. Plain text goes to the other connected clients, and a number followed by `=>` directs a message to one recipient.

## Try it locally

1. Import [pom.xml](pom.xml) as a Maven project in a Java IDE with JDK 17. The project declares JavaFX 17.0.2.
2. Run the `main` method in [ServerChat.java](src/main/java/com/example/chatjavafx/Server/ServerChat.java). The server listens on port `1234`.
3. Launch two instances of [ClientChat.java](src/main/java/com/example/chatjavafx/ClientChat.java). In each window, leave the default host and port and choose **Connecter**. The welcome message shows the assigned client number.
4. In the first window, enter `Bonjour` and choose **Envoyer**. The second window displays the message. If the second client’s number is `2`, send `2=>Salut` to address that client directly.

The Maven plugin’s default launcher points to `HelloApplication`. Select `ClientChat` explicitly when creating the client run configuration.

## How delivery works

The server starts one conversation thread per connection. Each thread reads newline-delimited messages and forwards them to the intended recipients. The client reads replies on a background thread and calls `Platform.runLater` to append each message to the JavaFX list.
