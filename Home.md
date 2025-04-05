
## **Welcome to the CS690-HobbyOrganizer-Final Project wiki!**   


# Scenario

_***_A Day in the Life of Sophia_***_

Morning
* Sophia sips her morning coffee and opens her sketchbook to start a new drawing. Halfway through, she flips back to an older page and notices an unfinished sketch. “I forgot about this one,” she thinks. “I should track what I’ve started and what’s still pending.” 

Late Morning 
* During a brainstorming session at work, Sophia jots down a few new ideas for her personal blog. By the end of the meeting, the ideas are scattered across sticky notes and a random notebook page. “I’ll lose track of these if I don’t organize them soon,” she mutters. 

Lunch 
* At lunch, Sophia talks to her friend, who’s also a writer. “I use a system to organize my projects,” her friend says. “It helps me prioritize which ones to work on.” Sophia likes the idea but isn’t sure how to apply it to her mix of creative hobbies. 

Afternoon 
* Sophia spends the afternoon working on a short story draft. As she saves the document, she notices several unfinished drafts in her folder. “Which one was I planning to edit next?” she wonders, realizing she doesn’t have a clear way to manage her creative projects. 

Evening
* As she winds down for the day, Sophia reflects on her creative goals: finish her drawings, complete her short story, and plan her next blog post. “If I had a way to track my projects and progress, I could focus better and actually finish them,” she thinks. 

# Business Requirement 

To create a software that organizes Sophia's projects. 

## Use Cases 

### UC1: Collect project information 

 * fr1: Sophia shall log in using her name. 
 * fr2: Sophia shall add a project's details.
 * fr3: The system shall store the project data in a persistent way. 
 * fr4: Project details will consist of title, description, and project category.
 * fr5: The projects categories will consist of drawing, short story, or blog plans. 
 * fr6: Sophia can delete a project.
 * fr7: Sophia can edit a project.
 *  nf1: The UI will be user-friendly.
 *  nf2: Sophia can archive a project.

  
### UC2: Track project status 

 * fr1: Sophia shall select update project status. 
 * fr2: Sophia shall choose a project to track. 
 * fr3: Sophia can set project progress status. 
 * fr4: Sophia can set project priority status. 
 * fr5: The system will store project statuses in a persistent way.  
 * fr6: Progress status will consist of not started, started, in progress, and finished.  
 * fr7: Priority status will consist of high, medium, low. 
 * nf1: The UI will be user-friendly.
 * nf2: system will have a 'target completion date' field. 

  
### UC3: Generate filtered lists based on a user-selected variable 

 * fr1: Sophia will input her desired view of the projects.
 * fr2: System can filter projects based on a variable. 
 * fr3: The views will include all projects, projects by progress, priority, category, or name. 
 * nf1: The UI will be user-friendly.
 * nf2: The system can display archived projects. 
