# 📌 Project Proposal (Draft)

## 📝 Project Title

Personal Assessment Deadline Tracker

## 🔍 Problem Statement

Students managing multiple subjects each term often deal with scattered deadlines across syllabi, class announcements, notebooks, and learning platforms. Without a single place to track upcoming assessments, it is easy to overlook due dates, underestimate workload, and end up cramming at the last minute.

This problem matters because missing or rushing assessments directly affects academic performance and day-to-day stress levels.

Relating this to a student assessment dataset (containing records such as assessment ID, subject, title, type, due date, and completion status), the program helps organize academic tasks into structured data that can be tracked, sorted, and summarized clearly.

## 🎯 Project Objectives

\* Objective 1: To store, load, and manage student assessment records from a JSON dataset using Python.  
\* Objective 2: To help students track upcoming, overdue, and completed assessments so they can prioritize their workload effectively.  
\* Objective 3: To apply core Python programming concepts—including JSON handling, dictionaries/lists, loops, conditionals, functions, and input validation.

## ⚙️ Planned Features

\* Feature 1: View all recorded assessments along with their subject, type (quiz, exam, lab report, project, homework), due date, and status.  
\* Feature 2: Add a new assessment record and automatically save the updated data to the JSON file.  
\* Feature 3: Filter or view assessments by urgency (such as overdue, due soon, or pending) and sort them chronologically by due date.  
\* Feature 4: Mark an assessment as completed or delete/edit an existing entry when schedules change.  
\* Feature 5: Display a quick workload summary showing total assessments, pending count, completed count, and upcoming deadlines.

## ⌨️ Planned Inputs and Outputs

Inputs

\* Menu choice (1–6)  
\* Assessment details when adding/editing: title, subject, assessment type, due date (e.g., YYYY-MM-DD), and status  
\* Filter or search criteria: subject name, urgency filter, or assessment ID/number for updating or deleting

Outputs

\* Formatted list of assessments with due dates and status labels  
\* Filtered lists of urgent, upcoming, or completed tasks  
\* Summary statistics (total tasks, completed count, pending count, completion rate)  
\* Confirmation or error messages for invalid inputs and file operations

## 🧠 Logic Plan

Pseudocode

START  
  Load existing assessment records from JSON file (or initialize an empty list if none exist)  
  REPEAT  
    Display main menu (View All, Add Assessment, View Urgent/Sorted, Update/Mark Done, Delete, Summary, Exit)  
    Prompt user for menu choice  
    IF choice is "1" THEN  
      Display all assessments from the dataset  
    ELSE IF choice is "2" THEN  
      Prompt for subject, title, type, and due date  
      Validate inputs  
      Append new assessment record to list and save to JSON file  
    ELSE IF choice is "3" THEN  
      Sort assessments by due date and display pending/upcoming/overdue items  
    ELSE IF choice is "4" THEN  
      Select assessment, update status or details, and save to JSON file  
    ELSE IF choice is "5" THEN  
      Select assessment, remove from list, and save to JSON file  
    ELSE IF choice is "6" THEN  
      Calculate and display total, pending, and completed assessment counts  
    ELSE IF choice is "7" THEN  
      Display exit message  
    ELSE  
      Display invalid choice message  
    END IF  
  UNTIL choice is "7"  
END

Flowchart



## 📅 Team Members & Task Schedule

* **Team Setup:** Solo Project
* **Member:** Jeff Mikhaeil B. Belante

| Milestone / Phase | Task Description | Target Date | Status |
| :--- | :--- | :--- | :--- |
| **Milestone 1** | Set up GitHub repository, `members.txt`, and `Docs/` folder | Dec 9, 2026 | Completed |
| **Milestone 1** | Complete Project Proposal (Objectives, Logic Plan, Wireframe, Schedule) | Dec 10, 2026 | In Progress |
| **Milestone 1** | Message teacher to confirm solo setup & submit repo link on Classroom | Dec 11, 2026 | Pending |
| **Milestone 2** | Build core JSON load/save functions and menu navigation loop | Dec 12–13, 2026 | Planned |
| **Milestone 2** | Implement Add, View, Update, Delete (CRUD) & `datetime` sorting | Dec 14–16, 2026 | Planned |
| **Milestone 3** | Add input validation, summary statistics, edge-case testing & final cleanup | Dec 17–18, 2026 | Planned |


## 📂 GitHub Repository Link  
Paste your GitHub repository link here:  
https://github.com/JMBB-2k31brc/Solo-Adventure-CS2_Quarter2-Project-Proposal
---
