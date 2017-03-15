**<h1 align="center"> Development Strategies </h1>**

### <u>Alternate Strategies:</u>

A major design decision the Hackstreet Boys made in regards to the TapX system involves the storage of customer order data and their running total. They made the decision to store customer orders in cookie variables instead of session variables or a entries in a database table. This decision was made for several reasons. First, the Hackstreet Boys felt that storing order data in cookies, rather than session variables was better due to the possibility of losing a customer’s tab data if the server goes down or if they simply lose their connection to the internet. Furthermore, the team decided that storing the data in cookies rather than in a database was preferred due to it being more lightweight by eliminating the storage overhead of saving all of that data as well as not having to direct a significant amount of traffic to the server in order to complete every order.

Another major design feature surrounds the structure of the Item_List table in the database. Primarily, the structure of the table allows for the storage of item prices at each individual establishment. Moreover, the ability to have the value remain null rather than a specific price also allows the table to double its functionality by revealing whether a business offers a certain item or not. Furthermore, the decision was made to have items as columns and businesses be rows for scalability purposes. Specifically, the Hackstreet Boys reasoned that after initially constructing the database and adding all of the primary items that would be offered at the majority of establishments that only a handful of items would need to be added from that point, and very infrequently after the initial startup period. Businesses, on the other hand, would be added regularly (assuming a steady increase in popularity and geographic expansion). Due to this idea, the team determined that it would be more efficient to construct the database with columns representing items and rows representing businesses rather than the reverse.

---

### <u>Development Timeline</u>
<img alt="Development Timeline" src="https://docs.google.com/uc?id=0B0Esb0H9ooziVUN5enEtTXc1alk">

---

### <u>Work Delegation</u>
Each member of the Hackstreet Boys’ title and duties on the TapX project are listed below. Each member will focus primarily on these pieces of the software; however, they will each work on all aspects of development. Furthermore, they will all work on the different projects of TapX listed during the development timeline.

**Daniel Dunn:** Software Architect & System Administrator <br>
Daniel will ensure a smooth and successful implementation of the TapX system by ensuring that all pieces of the software will communicate and function together properly, while also performing system administrator duties and working on other members’ development projects when required.

**Luke Hassler:** Business-Controller Specialist <br>
Luke will serve as the primary focal for the business controller of the Model-View-Controller portion of the TapX system architecture. His role will include, but not be limited to, querying the database for the business, formatting and outputting data from the database and customer controller to the business UI. 

**Justin Nunn:** Customer-Controller Specialist <br>
Justin will be the foremost designer and developer of the customer controller of the MVC portion of the system architecture. This role will include such tasks as querying the database for the customer, outputting data from the database to the customer UI, and sending formatted data from the customer to the database and business controller.

**Matt Regan:** Front-End Developer <br>
Matt will be the primary front-end developer of the Hackstreet Boys. His main focus will be on creating a clean, efficient, intuitive User Interface for both the customer and the business side of the software in order to enhance the user experience.

**Michael Sobelman:** Database Administrator <br>
Michael is responsible for building and managing the database schema that will be used by TapX. He will also shift as necessary to help other members whenever he has the capacity to do so.

---

### <u>Testing Plan</u>
<img alt="Testing Plan" src="https://docs.google.com/uc?id=0B0Esb0H9ooziR2dOV3BDNUVwWW8">