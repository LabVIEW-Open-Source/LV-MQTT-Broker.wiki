Sorry for the French screenshots. I think it is self-explanatory.

1- Connect to your AWS account and select IoT Core.
![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/e57e42bb-6395-49dc-85ac-330c5c62437b)

2- You will need your IoT endpoint on AWS: The URI for connection of your IoT nodes. 

This looks something like this: `a1bc2w7fur3ca1-ats.iot.us-east-1.amazonaws.com`
This URI is linked to your AWS account. You should be able to ping it from the command line.
`ping a1bc2w7fur3ca1-ats.iot.us-east-1.amazonaws.com`
(I modified my address, so don't bother to try this one, it leads to nowhere!)

3- Next, you need to Amazon Root Certificate, to authenticate the server.
Download the PEM from this location: https://www.amazontrust.com/repository/

![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/ae05b43d-b53b-4a2c-b84d-635cf6b915bd)

4- You will need your X.509 certificate and a private key.
Follow the steps to create one automatically. Download the cert and private pem key.


5- Finally, you need to register a "Thing", get your Thing's ID (`arn:aws:iot:...`). Create a policy and attach it to your certificate.
![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/75d39074-9d6c-4103-bb8d-efb90b8fd24e)


![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/20639e1a-9ffd-4f70-8612-e64193fc22c1)

Download the key and cert:

![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/cc9ffbce-976d-4cc7-aab5-bbb033edf994)


![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/4eeb53a2-0075-433b-b660-ad37bfef6a7f)

You'll need a policy
![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/91baabc5-05a9-4db8-ae9a-b53ef5b52be2)


Now that you have all this information, you can connect easily with the MQTT Connection.


Wire everything like this snippet. You should use the TCP connection add-on and inject that connection into your MQTT Client code.
![image](https://github.com/LabVIEW-Open-Source/LV-MQTT-Broker/assets/11728548/888b308b-864c-4ed3-a5f6-5d9926e48bdb)
