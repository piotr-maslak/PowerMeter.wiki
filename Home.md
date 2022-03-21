Welcome to the PowerMeter wiki!

**Download from** [powermeter.maslak.waw.pl](http://powermeter.maslak.waw.pl)

**How to start Power Meter**  
java -jar PowerMeter-0.1.jar
-host _test.mosquitto.org_  
-topic_prefix _your_example_place/_  
-client_id _your_client_id_   
-username _your_username_  
-password _your_password_  
-interval _2_         // interval of messages to the mqtt server   
-timeout _600_        // timeout for mqtt autoreconnect  
-verbose            //  