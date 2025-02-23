# API Endpoints

[Return to Home](Home)

## Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/login` | Authenticate and receive a token |
| `POST` | `/auth/logout` | Logout a user |
| `POST` | `/auth/refresh` | Refresh authentication token |

## Appointments

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/appointments` | Get all appointments |
| `POST` | `/appointments` | Create a new appointment |
| `PUT` | `/appointments/:id` | Update an appointment |

## Users*

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/users` | Fetch all users |
| `GET` | `/users/{id}` | Fetch a specific user |
| `PUT` | `/users/{id}` | Update user details |
| `DELETE` | `/users/{id}` | Soft delete a user |
| `POST` | `/users/restore/{id}` | Restore a soft-deleted user |

## Doctors*

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/doctors` | List all doctors |
| `POST` | `/doctors` | Register a new doctor |
| `GET` | `/doctors/{id}` | Fetch a specific doctor |
| `PUT` | `/doctors/{id}` | Update doctor details |

## Patients*

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/patients` | List all patients |
| `POST` | `/patients` | Register a new patient |
| `GET` | `/patients/{id}` | Fetch a specific patient |
| `PUT` | `/patients/{id}` | Update patient details |

## Admins*

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/admins` | List all admins |
| `POST` | `/admins` | Register a new admin |
| `GET` | `/admins/{id}` | Fetch a specific admin |

## Medical History

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/medical-history/{patientId}` | Get medical history for a patient |
| `POST` | `/medical-history` | Add medical history entry |
| `PUT` | `/medical-history/{id}` | Update medical history |

## Doctor Notes

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/doctor-notes/{doctorId}` | Get doctor notes |
| `POST` | `/doctor-notes` | Add a note |
| `DELETE` | `/doctor-notes/{id}` | Delete a note |

## Patient-Doctor Assignments

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/assignments` | Assign a doctor to a patient |
| `GET` | `/assignments/{patientId}` | View a patient’s assigned doctor |

## Visit Logs

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/visit-logs` | View all visit logs |
| `POST` | `/visit-logs` | Create a new visit log |
| `GET` | `/visit-logs/{id}` | View a specific visit log |

## Actionable Steps

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/actionable-steps` | Get all actionable steps |
| `POST` | `/actionable-steps` | Create a new actionable step |
| `DELETE` | `/actionable-steps/{id}` | Delete an actionable step |



**NB** Endpoints with * wont be hit directly.For testing sub modules only