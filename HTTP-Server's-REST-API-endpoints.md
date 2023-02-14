| **Method** | **Path**                                                        | **Description**                                                              |
|------------|-----------------------------------------------------------------|------------------------------------------------------------------------------|
| **GET**    | /tool                                                           | Gets all the available integrated tools.                                     |
| **GET**    | /tool/:name                                                     | Gets all the details about an integrated tool.                               |
| **DELETE** | /tool/:name                                                     | Deletes an integrated tool.                               |
| **PUT**    | /tool/:name                                                     | Updates an integrated tool.                               |
| **POST**   | /tool/                                                          | Integrates a new tool.                                                       |
| **GET**    | /workflow                                                       | Gets all workflows for a specific user.                                      |
| **GET**    | /workflow/:name                                                 | Gets all workflow's details.                                                 |
| **GET**    | /workflow/:name/:dagRunId                                       | Gets a DAG Run for a specific workflow.                                      |
| **GET**    | /workflow/:name/:dagRunId/tasks/:taskInstanceId                 | Gets details about an executed task inside a DAG Run.                        |
| **GET**    | /workflow/:name/:dagRunId/tasks/:taskInstanceId/logs/:logNumber | Gets a detailed log for a specific executed task inside a workflow's DAG Run |
| **POST**   | /workflow                                                       | Creates a workflow.                                                          |
| **GET**    | /profile                                                        | Gets user's profile information.                                             |
| **POST**   | /register                                                       | Creates a new user.                                                          |
| **POST**   | /login                                                          | Signs in an user.                                                            |
| **POST**   | /logout                                                         | Signs out an user.                                                           |