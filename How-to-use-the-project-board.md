# How to use the project board   
   
The project board is located at the "Project" tab in the repository ([https://github.com/orgs/PRIME-TU-Delft/projects](https://github.com/orgs/PRIME-TU-Delft/projects/7))   
## The Basics   
The project board is used to give a visual overview for the progress of the Open LA Book applets project. The project is fully dependend on the issues in the repositoy. Status, Labels, Milestones and Assignees  determine the position of each issue on the project board. All current open issues are added to the board. New issues are automatically added to the "Todo" column of this board.   
   
## Milestones   
![image](https://github.com/PRIME-TU-Delft/Open-LA-Applets/assets/25432790/a9093656-d3d7-4f32-9818-b4d6e3747344)
 
Milestones are an internal tool within GitHib to keep a highlevel overview of issue completion progress. They can be found by going to the repo > issues > Milestones (next to the New issue button).    
   
## Four views   
The project is split into four different views showing an overview in slightly different ways, each will be explained in the following sections   

### The Kanban board   
![image_3](https://github.com/PRIME-TU-Delft/Open-LA-Applets/assets/25432790/47920303-29ee-4002-b8c3-596a96112427)

This view shows the **current progress** of each of the issues. Issues are sorted by the progress achieved. All issues start as "Todo". When a developer picks up an issue, they can drag it to the "In Progress" column. Once a developer completes an issue, they can drag it to the "Needs Review" column. This allows the issue to be reviewed during the weekly meetings of the PGG. If the issue is deemed insufficient by the teachers, it can be moved back to the "In Progress" column. Otherwise, when an issue is determined completely by the PGG and teachers, developers will meet with a writer at least once every quarter to combine the applets into the book that are marked as "Done".    
During the cycle of development it can be clear that progress is stalled by the context in which the applet is used. Applets will be moved to the "Waiting for writers" column to show writers what issues need to be picked up by them.    
Issues can be grouped by Milestone on the right side of the board. Selecting a Milestone will highlight the applets that need to be completed at the end of each quarter.   

### The Table view   
![image_p](https://github.com/PRIME-TU-Delft/Open-LA-Applets/assets/25432790/a4a9ef97-83f5-4d5d-8b9d-f993e4a1857c)

The table view is most useful for seeing **who works on what** issues. You can filter on assignee and label for each of the issues. It can be a useful view to see who is working on too many or too few issues. Furthermore, it can also be used to add unassigned issues to each developer. 
  
### The Priority Board   
![image_r](https://github.com/PRIME-TU-Delft/Open-LA-Applets/assets/25432790/bb80fd20-16e3-42f1-955a-15766f774c99)

Ideally, each issue should be subdivided into milestones for better priority management for each quarter. Use the priority board for finer management within each quarter.   

### The roadmap board   
Finally, the roadmap view is mostly for the developers to keep track of deadlines for some applets.   
![image_8](https://github.com/PRIME-TU-Delft/Open-LA-Applets/assets/25432790/b1bf2739-cc70-4064-8517-12268ab5be46)

   
## Overview / Insights   

![image_n](https://github.com/PRIME-TU-Delft/Open-LA-Applets/assets/25432790/f4a1b345-a0aa-44c7-911c-9b4895cdddb8)


Going to the insights is useful for coordinators to see quickly who is assigned to how many issues. [https://github.com/orgs/PRIME-TU-Delft/projects/7/insights/2](https://github.com/orgs/PRIME-TU-Delft/projects/7/insights/2)    
   
## Automations   
Each newly added issue in the repository is automatically inserted into the project. There are a few more automation that run in different scenarios.   
> When an item is added to the project → Set status to "Todo"   
> When issue is reopend → Set status to "In Progress"   
> When the issue is closed → Set status to "Done"   
> When a PR is merged → Set status to "Done"   
