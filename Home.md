# Welcome to the SmartRetail wiki!

The shopper’s expectations are evolving faster today than the retailers are innovating. The shoppers are demanding the efficient, higher quality and less time consuming experiences. They demand for transparency in the price, retail operations, and items and how these products are sold. On the other side, the retailers are slowly innovating in the world and try to lure the customers using different discount techniques to make the profit and have better growth. With the introduction of Internet of Things (IoT), there has been a lot of anticipation by the people to introduce the IoT in shopping stores. Undoubtedly, there has been a new trend of E-shopping; however; still people today use to go to the store and get the physical experience in buying things which is even more reliable method. Billions of new sensors are manufactured today and deployed in various systems. IoT involves such sensors generating a meaningful data, which can be sent over the network and so things can talk to each other without human intervention. This project was developed to innovate some of the sectors in the retail store and customers shopping experience. We provided a simulation of the above mentioned scenarios keeping retailers and customer’s aspects in mind.

Purpose:
1. Smart Checkout
2. Inventory Management

OMA LWM2M IoT Protocols followed:
1. Bootstrapping
2. Registration
3. Device Management
4. Information Reporting

### Implementation:

The OMA lightweight Machine to Machine (LWM2M) is Open Mobile Alliance protocol for Machine to Machine (M2M) or IoT device management. Lightweight M2M enabler defines the application layer communication protocol between a LWM2M Server and a LWM2M Client, which is located in a LWM2M Device. The enabler of OMA Lightweight M2M involves device management and service enablement. It also defines communication protocol on application layer between LWM2M server and LWM2M client. This specification is used in implementing interfaces between server and client. As per LWM2M specification clients have different objects and resources. Resource communication is done by Representational State Transfer (REST) web service.
Our project “Smart Retail Management” concentrates on Client-Server architecture based on LWM2M protocol. The implementation includes central server and two different clients, one for inventory management and one for self checkout. Sensors are placed on rack for inventory management and on cart for self checkout purpose.

• * Central Server
A central server has information of all the clients which are in the retail store. Server manages the record of all the data and it is responsible for storing the data. Server processes the data according to the parameter passed by clients and generates the result. 
• * Rack Client
Barcode reader for price and Load cell for weight are placed on a rack client to measure the appropriate parameters. The rack client registers itself with central server. 
• 1. Cart Client
Barcode reader is placed on each rack client of the store and a screen which will display the items put inside the cart and then directly payment can be done from the cart. 

