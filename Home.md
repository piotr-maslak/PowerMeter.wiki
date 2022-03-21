Welcome to the PowerMeter wiki!

**Download from** [powermeter.maslak.waw.pl](http://powermeter.maslak.waw.pl)

**How to start Power Meter**  
java -jar PowerMeter-0.1.jar
-host test.mosquitto.org  
-topic_prefix your_example_place/   
-client_id your_client_id   
-username your_username  
-password your_password  
-interval 2         // interval of messages to the mqtt server   
-timeout 600        // timeout for mqtt autoreconnect  
-verbose            //  