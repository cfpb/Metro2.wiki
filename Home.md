Welcome! This wiki contains information about how to operate the Metro2 Evaluator Tool.

Use the sidebar or the links below to navigate the pages of this wiki.

## Wiki contents:
- [[API]] - The API endpoints provided by the Metro2 back-end application, used by the front-end React application to generate the UI of the application.
- [[Managing users]] - Information about the authentication and authorization model of the application, including administrator privileges.
- [[Metro2 Evaluators]] - The logic checks that run on Metro2 data to find inconsistencies. Includes information on how to run evaluators and manage their metadata.
- [[Metro2 tool interface]] - A tour of the front end of the Metro2 tool
- [[Parsing Metro2 data]] - How the application ingests Metro2-formatted data files, extracts the relevant information, and saves it in a database.
- [[Sample data]] - Information about the randomly-generated sample data that is included in this repo.
- [[Potential future features]] - Details additional future enhancements that could be explored after this initial release.

## Diagrams

This data flow diagram describes the high-level process used to get Metro2 data into the tool and ready for analysis by users.
| Data process flow diagram |
| --- |
| <img width="641" height="626" alt="Screenshot 2026-10-23 at 5 07 59 PM" src="https://github.com/user-attachments/assets/6568c169-0c55-478e-9662-bfc165b76f30" /> |

The data model diagram below shows the structure of the database used in the Metro2 tool. Solid black arrows show foreign key relationships. Gray arrows show which tables are queried to create the evaluator result materialized view.

| Data model diagram |
| --- |
| <img width="658" height="650" alt="Screenshot 2026-10-23 at 5 12 00 PM" src="https://github.com/user-attachments/assets/e5cbafc2-b1dc-49f4-8f3c-a96d3fd4de02" /> |