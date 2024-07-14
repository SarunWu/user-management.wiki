# User Management Service
## Introduction
User management service is a python-based backend application that allows clients to manipulate using **CRUD** operation upon users' information such as basic information, accessibility, and also data migration. 
This application provides 4 services as follows:
1. Migration service for data preparation and restoration to facilitate development and testing stages. Clients can prepare data from pre-defined CSV files, inquiry current stats of database, and restore data(truncation). 
2. User group service, a user group is a group that identifies users' accessibility (e.g., see_menus, search_items, edit_item, and ect).
3. User service, this service provides users' basic information such as first name, last name, telephone number, and the likes.
4. Feature service, imagine in a front-end application with several functionalities. However, the application allows only some functions for specific user groups with certain level scores. 
### Example: Given features and their corresponding level
* **feature** - **level**
* see_menu - 1
* see_discount - 2
* edit_data - 3

Given Admin group having level as 3 so they can see all feature. Given Common group with level as 1, they can see only **see_menu**.

Finally, to containerize the application, **Docker** is used as an orchestrator that installs packages, builds images, and deploys the application. For database management, **Alembic** is used to prepare database connection and resources incorporating with **SQLAlchemy** as a SQL executor.

## Overall architecture
![image](https://github.com/user-attachments/assets/430a79b0-ea91-44a4-9bd7-f0f6d9e4bed4)


## Database design
![user-management-database](https://github.com/user-attachments/assets/c0150a2d-fd45-4595-8727-54068891e814)


## API Overview
<img width="960" alt="image" src="https://github.com/user-attachments/assets/57f7e429-e415-4d5d-9caf-f1e8a8e41e9b">
<img width="960" alt="image" src="https://github.com/user-attachments/assets/b1e5e0b4-df7b-452b-aa7b-80ca52a54fba">
<img width="960" alt="image" src="https://github.com/user-attachments/assets/9edda9d9-22bc-40d4-830f-1fae51269935">

