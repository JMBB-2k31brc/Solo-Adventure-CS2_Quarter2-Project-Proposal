\# 📌 Project Proposal (Draft)

\#\# 📝 Project Title  
Personal Assessment Deadline Tracker

\#\# 📄 Brief Description  
A Python command-line application that helps students organize, view, update, filter, and summarize academic assessments and due dates using persistent JSON storage (\`assessments.json\`)\[span\_3\](start\_span)\[span\_3\](end\_span)\[span\_4\](start\_span)\[span\_4\](end\_span)\[span\_5\](start\_span)\[span\_5\](end\_span).

\#\# 🔍 Problem Statement  
Students managing multiple subjects each term often deal with scattered deadlines across syllabi, class announcements, notebooks, and learning platforms. Without a single place to track upcoming assessments, it is easy to overlook due dates, underestimate workload, and end up cramming at the last minute.

This problem matters because missing or rushing assessments directly affects academic performance and day-to-day stress levels.

Relating this to a student assessment dataset (containing records such as assessment ID, subject, title, type, due date, and completion status), the program helps organize academic tasks into structured data that can be tracked, sorted, and summarized clearly.

\*\*Target Users / Beneficiaries:\*\* Students (and self-learners) who need a single, structured way to track upcoming, overdue, and completed tasks across multiple subjects\[span\_6\](start\_span)\[span\_6\](end\_span).

\#\# 🎯 Project Objectives  
\* Objective 1: To store, load, and manage student assessment records from a JSON dataset using Python\[span\_7\](start\_span)\[span\_7\](end\_span).  
\* Objective 2: To help students track upcoming, overdue, and completed assessments so they can prioritize their workload effectively.  
\* Objective 3: To apply core Python programming concepts—including JSON handling, dictionaries/lists, loops, conditionals, functions, and input validation\[span\_8\](start\_span)\[span\_8\](end\_span)\[span\_9\](start\_span)\[span\_9\](end\_span).

\#\# ⚙️ Planned Features & Persistent Data  
\* \*\*Feature 1 — View All Assessments:\*\* Display all recorded assessments along with their subject, type (\`quiz\`, \`exam\`, \`lab report\`, \`project\`, \`homework\`), due date, and status \*(uses all stored records from \`assessments.json\`)\*\[span\_10\](start\_span)\[span\_10\](end\_span).  
\* \*\*Feature 2 — Add Assessment:\*\* Add a new assessment record after input validation and automatically save the updated data to the JSON file \*(appends to and saves the persistent JSON list)\*\[span\_11\](start\_span)\[span\_11\](end\_span)\[span\_12\](start\_span)\[span\_12\](end\_span).  
\* \*\*Feature 3 — Urgent & Sorted View:\*\* Filter or view assessments by urgency (such as overdue, due soon, or pending) and sort them chronologically by due date \*(reads \`due\_date\` and \`status\` from stored records)\*\[span\_13\](start\_span)\[span\_13\](end\_span).  
\* \*\*Feature 4 — Update / Mark Completed / Delete:\*\* Mark an assessment as completed, edit an existing entry when schedules change, or delete an assessment \*(modifies or removes matching records in \`assessments.json\`)\*\[span\_14\](start\_span)\[span\_14\](end\_span)\[span\_15\](start\_span)\[span\_15\](end\_span).  
\* \*\*Feature 5 — Workload Summary:\*\* Display a quick workload summary showing total assessments, pending count, completed count, overdue count, completion rate, and upcoming deadlines \*(aggregates values across stored records)\*\[span\_16\](start\_span)\[span\_16\](end\_span)\[span\_17\](start\_span)\[span\_17\](end\_span).

\#\# 🗄️ Persistent Data to be Collected and Stored  
Assessment records are stored in \`assessments.json\` as a list of objects (exact fields may still be refined in later quarters)\[span\_18\](start\_span)\[span\_18\](end\_span)\[span\_19\](start\_span)\[span\_19\](end\_span):

\| Data Field \| Description \| Purpose/Use \|  
\| :--- \| :--- \| :--- \|  
\| \*\*ID\*\* \| Unique identifier for each assessment entry \| Uniquely identifies records when viewing, updating, or deleting \|  
\| \*\*Subject\*\* \| Name of the class or subject \| Organizes and filters assessments by subject \|  
\| \*\*Title\*\* \| Name or short description of the assessment \| Identifies the specific task to complete \|  
\| \*\*Type\*\* \| Category of assessment (quiz, exam, lab report, project, homework) \| Helps distinguish task types and workload \|  
\| \*\*Due Date\*\* \| Target deadline date (e.g., \`YYYY-MM-DD\`) \| Supports chronological sorting and overdue/upcoming checks \|  
\| \*\*Status\*\* \| Current completion state (e.g., \`Pending\` or \`Completed\`) \| Tracks progress and calculates completion counts/rates \|

\#\# ⌨️ Planned Inputs and Outputs

\#\#\# Inputs  
\* Menu choice (\`1–7\`)  
\* Assessment details when adding/editing: title, subject, assessment type, due date (e.g., \`YYYY-MM-DD\`), and status  
\* Filter or search criteria: subject name, urgency filter, or assessment ID/number for updating or deleting

\#\#\# Outputs  
\* Formatted list/table of assessments with due dates and status labels  
\* Filtered lists of urgent, upcoming, or completed tasks  
\* Summary statistics (total tasks, completed count, pending count, completion rate) and a simple visual breakdown sketch  
\* Confirmation or error messages for invalid inputs and file operations

\#\# 🧠 Logic Plan

\#\#\# Pseudocode  
\`\`\`text  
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

