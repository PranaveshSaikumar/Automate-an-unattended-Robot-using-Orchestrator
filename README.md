# Exercise 12: Automate an unattended Robot using Orchestrator

### Name: Pranavesh Saikumar
### Regno: 212223040149
### Date: 10-11-2025

## Aim:
To automate and execute an unattended robot process using UiPath Orchestrator.

## Procedure:
Step 1: Create and publish a process:

Open UiPath Studio and create a simple automation (e.g., display a message).

Click Publish to send the package to Orchestrator.

Open UiPath Orchestrator:

Go to https://cloud.uipath.com
 and sign in to your account.

Step 2: Create a machine and robot:

Navigate to Tenant → Machines → create a new Unattended Machine.

Note the Machine Key generated.

Connect UiPath Assistant:

Open UiPath Assistant on your PC.

Enter the Orchestrator URL and Machine Key to connect.

Step 3: Create an environment and add the robot:

Go to Environments in Orchestrator and add your robot to it.

Step 4: Create and assign a process:

Under Processes, link your published package to the environment.

Step 5: Create a job to run the process:

Navigate to Jobs, select the process, and click Start to execute it unattended.

## Workflow:

<img width="775" height="402" alt="image" src="https://github.com/user-attachments/assets/896b99f6-450f-4d0e-9c20-1ab8e52f2038" />

## Output:

<img width="972" height="1078" alt="image" src="https://github.com/user-attachments/assets/b4ecc097-ea6b-4c3f-b2af-68c36568db39" />

<img width="1912" height="988" alt="image" src="https://github.com/user-attachments/assets/e45f5e99-22d2-44d3-b508-1a960af91e2e" />

<img width="1911" height="988" alt="image" src="https://github.com/user-attachments/assets/f250e927-e447-463d-9491-cba70c8ee6e1" />

<img width="1913" height="982" alt="image" src="https://github.com/user-attachments/assets/bdedb264-ac09-4b11-ba74-a29b0354e714" />

<img width="1916" height="983" alt="image" src="https://github.com/user-attachments/assets/08d16690-c60c-4be6-842d-757b1b34a587" />

## Result:
The unattended robot runs the process automatically from Orchestrator without any manual intervention.
