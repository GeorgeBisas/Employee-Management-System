# Employee-Management-System

The application starts with a login screen, offering two options: "Employees" and "Company Departments". After successful login with JWT authentication token, the user's details are displayed along with the contents of the two options chosen by the user, depending on what they are looking for.

In the "Employees" section, the user can search for an employee based on their Tax Identification Number (TIN), name, or surname. They can search using various combinations of TIN, name, and surname as search criteria. Results are returned based on the provided criteria. If no criteria are provided, all employees are displayed. The user can also view employee details and modify, create, or delete employees. If no employee is found or the searched employee does not exist, the user has the option to create employees.

Regarding the "Company Departments" part, the user can view all departments. In each department, they can view/modify/create/delete employees of the respective department. They can also modify, add, or delete departments. Updates are made each time with the changes. An employee can belong to multiple departments. Material UI and React Router are used.

Finally, appropriate additions and changes were made so that when creating or modifying, checks are made if there are departments with the same name or employees with the same TIN or combination of names.

Screenshots from the application (To capture the last 6 screenshots, I had to remove the functionality of the user being logged in to display the corresponding pages. Then I restored my code properly. This was done because my computer does not have the resources to load the application in the backend): 

![login](https://github.com/GeorgeBisas/react_frontend/assets/90085045/c7e887fd-0c58-402f-bbfb-09aa74e88eee)

![employees5](https://github.com/GeorgeBisas/react_frontend/assets/90085045/8b8e9b98-b27a-404a-a27e-498a8c7fa970)
![employees6](https://github.com/GeorgeBisas/react_frontend/assets/90085045/ec4a59cd-bdd5-48a7-ae4d-005c77a17768)
![employees7](https://github.com/GeorgeBisas/react_frontend/assets/90085045/dd0458e1-a798-4ba8-82df-c84ac579b50f)

![departments1](https://github.com/GeorgeBisas/react_frontend/assets/90085045/def322ac-8d75-4fcc-b1c2-1ca1377fcd13)
![departments2](https://github.com/GeorgeBisas/react_frontend/assets/90085045/30e50d56-c7c8-45bf-9165-eec32fcc242e)
![departments3](https://github.com/GeorgeBisas/react_frontend/assets/90085045/5750d1cb-ef7a-4586-b9c9-7de6f9349b9e)



