# Menu bar

Key: 
* **A**: Administrator
* **C**: Clinician
* **V**: Client view (as a staff member)

### File 
* Save **A**
* Load **A**
* Log out **AC**

### Edit
* Undo **ACV**
* Redo **ACV**

### Clients
* Search clients **AC**
* Client profile **V**

### Organs
* Donate organs **V**
* Request organs **V**

### Medical details
* Medications **V**
* Medical history **V**
* Procedures **V**

### Staff
* Staff list **A**
* Create clinician **A**
* Create administrator **A**

### Transplants
* Transplants **AC**

### Administration
* History **A**
* Command line **A**
* Refresh medications cache **A**

# Sidebar

## Client

| |
-------------
| Undo/Redo |
| {+ Client details +} |
| {+ Donate organs +} |
| {+ Request organs +} |
| {+ Medications +} |
| {+ Medical history +} |
| {+ Action history +} |
| Save to file |
| Load from file |
| Logout |

`Logout` is only visible when logged in as a client.
`Request organs` is only visible when logged in as staff, or as the client and there is at least one organ requested.

## Clinician

|  |
-------------
| Undo/Redo |
| {+Clinician details +} |
| {+Clients +} |
| {+Transplant requests +} |
| {+Action history +} |
| Save to file |
| Load from file |
| Logout|

## Administrator

|  |
-------------
| Undo/Redo |
| {+Clinician details +} |
| {+Clients +} |
| {+Transplant requests +} |
| {+ Create administrator +} |
| {+ Create clincian +} |
| {+Action history +} |
| Save to file |
| Load from file |
| Logout|


#Database
## ER Diagram
![Initial ER Diagram](/uploads/a1c7edd4835fd14af6a10db6c5dba5eb/Untitled.png)
