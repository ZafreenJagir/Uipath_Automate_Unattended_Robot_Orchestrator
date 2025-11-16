# Automate-an-unattended-Robot-using-Orchestrator
###### NAME: ZAFREEN J
###### Register number: 212223040252
## AIM:
To automate and execute an unattended Robot in UiPath Orchestrator by publishing a project from UiPath Studio, creating necessary assets and triggers, and running the process remotely.

## ALGORITHM:
Step 1:
Create and Publish a Project Open UiPath Studio and create a sample project (e.g., a Message Box or any automation). Save the project and click "Publish" to upload it to Orchestrator (Tenant Processes Feed).

Step 2:
Log in to UiPath Orchestrator Go to https://cloud.uipath.com and log in. Choose your Orchestrator tenant.

Step 3:
Provision Robot and Machine Go to Tenant > Machines: Add a Standard Machine with the same name as your device (check in Studio via Help > License Details). Under Tenant > Folders > Manage Access, ensure your user is assigned with proper roles (e.g., Robot role). Go to Tenant > Robots and create a Unattended Robot: Link it to the correct machine and user. Assign it to your folder.

Step 4:
Create Process in Orchestrator In Automation > Processes, click Add Process. Select the published package from the dropdown. Choose version, folder, and display name. Click Create.

Step 5:
Create Trigger to Schedule the Robot Go to Automation > Triggers. Click Add Trigger: Select your process. Set Trigger Type to Time. Choose the time, frequency (Once, Daily, etc.). Click Create.

Step 6:
Monitor Execution In Jobs, you can monitor the status (Pending, Running, Success, Faulted). View logs, time stamps, and robot execution details.




## DESIGN WORKFLOW:

<img width="1915" height="1013" alt="image" src="https://github.com/user-attachments/assets/e805e1b3-1d66-479c-a0a2-e113a1b92fb6" />


<img width="976" height="712" alt="image" src="https://github.com/user-attachments/assets/9aa4b3af-4171-464c-9c8c-800fc8c2bd9e" />

<img width="1910" height="909" alt="image" src="https://github.com/user-attachments/assets/a716ef12-c284-4ddc-abdc-b0fa7eb1bdc4" />

<img width="1919" height="910" alt="image" src="https://github.com/user-attachments/assets/9a845918-51b0-45ea-95ce-d7160e9b2a3a" />

<img width="1916" height="916" alt="image" src="https://github.com/user-attachments/assets/9ffebb36-1265-43eb-a56b-bce30b77d376" />


<img width="1918" height="917" alt="Screenshot 2025-11-16 134933" src="https://github.com/user-attachments/assets/96f587b0-f6c2-4641-872b-a5ca42586eb8" />


<img width="1918" height="907" alt="image" src="https://github.com/user-attachments/assets/f81fa53b-230d-4dad-b6c7-b50bb352d5c5" />

<img width="1903" height="911" alt="image" src="https://github.com/user-attachments/assets/6803fce5-9c7d-4226-9836-054349255e14" />

<img width="754" height="608" alt="image" src="https://github.com/user-attachments/assets/4752dedc-5ef8-4936-b508-bc9c0638c599" />


## OUTPUT:

<img width="754" height="608" alt="Screenshot 2025-11-16 135554" src="https://github.com/user-attachments/assets/d3333c46-43a9-4c2d-a2a3-5591e52dd8bf" />



## RESULT:
The automation process was successfully published, triggered, and executed as an unattended job using UiPath Orchestrator. This setup ensures automation can run without human presence at scheduled times.
