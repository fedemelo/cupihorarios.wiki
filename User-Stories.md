# User Stories

The following is a comprehensive list of user stories that the application's minimum viable product must satisfy. This will guide the frontend design, detailed in [this page](https://github.com/fedemelo/cupi-horarios/wiki/Frontend-Design).

## User
| Title | User Story |
| --- | --- |
| Log in | As a user, I must be able to log in with my Uniandes account and be assigned the appropriate role. |

## Assistant
| Title | User Story |
| --- | --- |
| Select periods | As an assistant, I must be able to select the periods in which I'm available as a primary and secondary assistant, separately. |
| View hours | As an assistant, I must be able to see the number of hours any assistant, including myself, has selected as primary and secondary assistant, differentiated. |
| View periods | As an assistant, I must be able to see the periods selected as both primary and secondary by any other assistant. |
| Consult schedule | As an assistant, I must be able to consult the current official schedule once it's ready. |

## Admin
| Title | User Story |
| --- | --- |
| Generate schedule | As an admin, I must be able to generate the optimal schedule based on the availabilities from all the assistants, once they've been registered. |
| Select schedule | As an admin, I must be able to select one of the optimal schedules generated to be the official schedule. |
| Swap turns | As an admin, I must be able to swap two assistants' primary or secondary turns so that it is reflected in the selected optimal schedule. |
| Manage users | As an admin, I must be able to allow (or disallow) an additional Uniandes user to log in. |
| Print schedule | As an admin, I must be able to print the official schedule. |