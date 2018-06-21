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


# Database
## ER Diagram
![Initial ER Diagram](/uploads/a1c7edd4835fd14af6a10db6c5dba5eb/Untitled.png)

# Modifications to ACs
Story 47: AC 3
Changed from hours/minutes to possibly use a larger unit.
This is due to certain organs expiring after 10 years, which is a large number in hours.
Instead we will use years if longer then one year, months if longer then 2 months, days if longer then 7 days, otherwise hours:minutes.

# Valid files to import

This section details what makes a file valid to import.

## Valid JSON

Must have a list of clients.

Each client must have: 

* a positive, non-zero integer UID
* a non-empty first name
* a non-empty last name
* a valid date of birth (ie not after today), including:
  * year
  * month
  * day

Each client can optionally also have:

* a middle name
* a preferred name
* an address
* a region, from those specified in `Region`
* a blood type, from those specified in `Blood Type`
* a gender, from those specified in `Gender`
* a gender identity, from those specified in `Gender`
* a height, which must be at least 0
* a weight, which must be at least 0
* a valid date of death (ie not after today), including:
  * year
  * month
  * day
* a valid creation timestamp (ie before now), including:
    * date, which is made up of:
      * year
      * month
      * day
    * time, which is made up of:
     * hour
      * minute
      * second
      * nano
* a valid last modified timestamp (ie before now but after the creation timestamp), including:
    * date, which is made up of:
      * year
      * month
      * day
    * time, which is made up of:
     * hour
      * minute
      * second
      * nano
* a list of organs donating
* a list of transplant requests
* a list of medication history
* a list of procedures
* a list of updates (update log)

E.g.:
```
[
  {
    "uid": 1,
    "firstName": "test",
    "lastName": "test",
    "dateOfBirth": {
      "year": 2018,
      "month": 5,
      "day": 1
    }
  }
]
```

```
[
  {
    "uid": 3590,
    "firstName": "test",
    "lastName": "test",
    "middleName": "",
    "preferredName": "",
    "currentAddress": "1 example st",
    "region": "MARLBOROUGH",
    "gender": "MALE",
    "bloodType": "A_NEG",
    "genderIdentity": "FEMALE",
    "height": 56.0,
    "weight": 56.0,
    "dateOfBirth": {
      "year": 2018,
      "month": 6,
      "day": 7
    },
    "dateOfDeath": {
      "year": 2018,
      "month": 6,
      "day": 13
    },
    "createdTimestamp": {
      "date": {
        "year": 2018,
        "month": 6,
        "day": 21
      },
      "time": {
        "hour": 16,
        "minute": 27,
        "second": 39,
        "nano": 683000000
      }
    },
    "modifiedTimestamp": {
      "date": {
        "year": 2018,
        "month": 6,
        "day": 21
      },
      "time": {
        "hour": 16,
        "minute": 28,
        "second": 4,
        "nano": 730000000
      }
    },
    "organsDonating": [],
    "transplantRequests": [],
    "medicationHistory": [],
    "illnessHistory": [],
    "procedures": [],
    "updateLog": []
  }
]
```