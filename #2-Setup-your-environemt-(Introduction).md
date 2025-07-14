>[!note]
> This is a part of the [Introduction](https://github.com/muchcauliflower/SQL-Journal/wiki/Introduction) segment. I separated it as I plan to make a detailed step-by-step process on what was shared/taught.

## Requirements:
### [SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
<img src="https://github.com/user-attachments/assets/acadd233-361b-4da1-ab61-5f91a3c3b4a8" width="250" />

### [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install?view=sql-server-ver16)
<img src="https://github.com/user-attachments/assets/95bd97b3-f8cf-4c2e-8782-b4ff34bc11da" width="600" />

### [Waterworks sample data (Optional)](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver16&tabs=ssms)
<img src="https://github.com/user-attachments/assets/d282ff0b-a3f1-4496-90fb-28599eeadce9" width="700" />

#### Download and install <b>SQL Express</b>, the <b>basic</b> installation is enough, followed by the SQL Server Management Studio.

UI of SSMS:

<img src="https://github.com/user-attachments/assets/de60d75e-ba8a-48eb-9e03-2eb5c855fe83" width="1000" />

## Restoring a database (For exercises purposes)
In the tutorial video, there are 2 ways that were shared, through <b>.sql</b> files that gave the whole script. or through a <b>.bak</b> files.
---
### .sql file method

you can simply just open the .sql file with a text editor and copy the text.

<img src="https://github.com/user-attachments/assets/ec7c11c0-5b73-4a15-8521-ad6c2dedf975" width="700" />

It can be pasted on by clicking on 'New Query' when you're logged in SSMS.

<img src="https://github.com/user-attachments/assets/0c1a8adc-9e44-45dd-a445-097c01eed954" widgth="600" />

A new window will pop up at the empty space called the SQL Editor window

<img src="https://github.com/user-attachments/assets/2ca2d852-be8c-4641-aef7-9b095b6bc275" width="1000" />

## IMPORTANT:

<img alt="image" src="https://github.com/user-attachments/assets/7b3b7ea7-82a5-44e6-82ad-6776de2a58f6" width="1000" />

## Object Explorer
- Used for finding your schemas, tables.

## SQL Editor
- The part to edit and execute commands to your SQL Databases

## Menu
- Provides a wide range of features. Most importantly to select which Database is selected and the 'Execute' Action.
---

## .bak file method

- In the Object Explorer. Right click on the databases, click on "Restore Database.."

<img src="https://github.com/user-attachments/assets/1de3600c-7c45-4c72-90f9-a0a4cd33e565" width="400"/>

### This will pop up

<img src="https://github.com/user-attachments/assets/f30193a3-f1f7-4c4f-862b-42cd5a32a560" width="500" />

- Click 'Device:', and the ' ... ' button

<img src="https://github.com/user-attachments/assets/4a1de24b-c93e-4245-8b30-276fc2e35992" width="544" />

### A window 'Select backup devices' will pop up

<img src="https://github.com/user-attachments/assets/10194da8-2535-420d-af21-c2439c128486" width="500"/>

- Click add. and select the .bak file you wish to restore

<img src="https://github.com/user-attachments/assets/1fbecf14-846b-41e6-9c9b-19884f475ca9" width="350" />

MAKE SURE TO SELECT THE MEDIA BEFORE PRESSING OK

<img src="https://github.com/user-attachments/assets/f987f10a-287f-40cc-8d43-8bfa7463cc10" width="500" />

MAKE SURE IT IS HIGHLIGHTED AS WELL BEFORE RESTORING

<img src="https://github.com/user-attachments/assets/2b05939c-b059-4967-bb11-f9541e43beef" width="400" />

## Now you can find the database in the database folder by the object explorer

<img alt="Database restored" src="https://github.com/user-attachments/assets/b1267912-c363-448a-8e18-82678d64fac0" width="250" />










