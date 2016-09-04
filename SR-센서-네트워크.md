### SR 센서 네트워크

* 센서 네트워크 구조도


* End Device - Gateway : LoRaWAN(IoT 플랫폼에 최적화 된 LPWAN 중 하나)
 * Waspmote의 SX1272 LoRa module를 활용하여 SendAckWRetry 방식으로 센서값을 Gateway로 전송한다.
 * [Waspmote Code](https://github.com/AndersonChoi/SmartRiderWithLora/blob/master/LoRaWorkspace/TX_LoRa_Test.pde)

* Gateway - Server&DB : MQTT
 * Meshlium에서 제공하는 Bluemix MQTT API를 사용하여 IBM의 IoTF로 전송한다.
 * [Configuration Guide](https://developer.ibm.com/recipes/tutorials/bluemix-configuration-guide-for-meshlium/)