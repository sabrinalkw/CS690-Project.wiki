# Domain model
<img width="850" height="553" alt="image" src="https://github.com/user-attachments/assets/acbfb592-d6e3-4437-822a-5cc0bdf1761f" />

# Activity Diagrams
<img width="592" height="644" alt="image" src="https://github.com/user-attachments/assets/688038b2-f088-4e1e-912a-f6753ad4ad59" /> 
<img width="631" height="649" alt="image" src="https://github.com/user-attachments/assets/62a5c0f8-49bd-4f4c-96dc-09df070b6bea" />
<img width="679" height="469" alt="image" src="https://github.com/user-attachments/assets/f21d558a-ba8f-49a3-a995-a6efc6c020ed" />
<img width="525" height="489" alt="image" src="https://github.com/user-attachments/assets/aa7c8997-4813-4f77-b4b7-6dad74e66481" />
<img width="723" height="715" alt="image" src="https://github.com/user-attachments/assets/1f92e0ed-ba78-4e5a-86e0-1fe6a83774a8" />


# UI Design
**UC1: Record Upcoming Care Tasks**
* Choose: 
    * a) NEW USER
    * b) EXISTING USER
* Existing User: 
    * Enter User name from list
* Choose: 
    * UPCOMING TASK 
    * COMPLETED TASK
* Choose: 
    * VIEW TASKS 
    * EDIT TASKS
* Choose: 
    * ADD NEW TASK CATEGORY 
    * CHOOSE TASK CATEGORY
* Choose task category from list
* Enter date & time
* Press submit 

**UC2: Record Completed Care Tasks**
* Choose: 
    * ADD NEW USER
    * EXISTING USER 
* Existing User: 
    * Choose User name from list
* Choose:
    * UPCOMING TASK
    * COMPLETED TASK
* Choose: 
    * VIEW TASKS 
    * EDIT TASKS
* Choose: 
    * (a)ADD TASK THAT IS NOT SCHEDULED 
    * (b)CHOOSE TASK TO MARK AS COMPLETED 
* (a)ADD TASK THAT IS NOT SCHEDULED:
    * Choose task category from list:
    * Enter date & time
    * Press submit 
* (b)CHOOSE TASK TO MARK AS COMPLETED 

**UC3: View Upcoming Care Tasks**
* Choose: 
    * ADD NEW USER 
    * EXISTING USER 
* Existing User: 
    * Enter User name from list
* Choose: 
    * UPCOMING TASK 
    * COMPLETED TASK
* Choose: 
    * VIEW TASKS 
    * EDIT TASKS
* Choose: 
    * (a)DISPLAY ALL TASKS 
    * (b)FILTER TASKS BY USER
* (a)DISPLAY ALL TASKS 
    * quit
* (b)FILTER TASKS BY USER
    * Choose User from list 
    * quit

**UC4: View History of Completed Care Tasks**
* Choose:
    * ADD NEW USER
    * EXISTING USER 
* Existing User: 
    * Choose User name from list
* Choose: 
    * UPCOMING TASK
    * COMPLETED TASK
* Choose: 
    * VIEW TASKS 
    * EDIT TASKS
* Choose: 
    * (a)DISPLAY ALL TASKS 
    * (b)FILTER TASKS BY CATEGORY
* (a)DISPLAY ALL TASKS 
    * quit
* (b)FILTER TASKS BY CATEOGRY
    * Choose category from list 
    * quit

**UC5: Record user who is responsible for upcoming care task or who completed care task.**
* Choose: 
    * ADD NEW USER
    * EXISTING USER 
* Existing User: 
    * Choose User name from list
* Choose: 
    * (i) UPCOMING TASK 
    * (ii) COMPLETED TASK
* (i) UPCOMING TASK:
    * Choose: 
         * VIEW TASKS 
         * EDIT TASKS
    * Choose: 
         * ADD NEW TASK CATEGORY 
         * CHOOSE TASK CATEGORY
    * Choose task category
    * Enter date & time
    * Press submit 
* (ii) COMPLETED TASK:
    * Choose: 
         * VIEW TASKS 
         * EDIT TASKS
    * Choose: 
         * (a)ADD TASK THAT IS NOT SCHEDULED 
         * (b)CHOOSE TASK TO MARK AS COMPLETED 
    * (a)ADD TASK THAT IS NOT SCHEDULED:
        * Choose task category:
        * Enter date & time
        * Press submit 
    * (b)CHOOSE TASK TO MARK AS COMPLETED 

# Architecture
<img width="1265" height="382" alt="image" src="https://github.com/user-attachments/assets/40428537-eac3-4d11-8fc8-3980c0bd13c3" />
