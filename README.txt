GatePlugin build instructions

Requirements: JDK 21 and Apache Maven 3.9+

1. Open a terminal in this folder.
2. Run: mvn clean package
3. The plugin jar will be created at: target/GatePlugin-1.0.0.jar
4. Put that jar in your Paper server's plugins folder and restart the server.

The Paper API is declared as provided and is not bundled into the plugin jar.
