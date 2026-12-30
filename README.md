# Team Availability Tracker

Team Availability Tracker is a web application that helps users view and manage team members' availability. Users can update availability using toggles, and the changes are saved in an SQLite database.

## Screenshots

### Desktop View
![Desktop View](desktop.png)

### Mobile View
![Mobile View](mobile.png)

## Built With

- Python
- Flask
- SQLite
- HTML
- CSS
- JavaScript (Fetch API)

## Features

- Displays 8 team members with their names and roles.
- Shows available and unavailable members using different card colours.
- Allows users to update availability using toggle switches.
- Saves availability changes in an SQLite database.
- Displays the total available member count.
- Reverts the toggle when a save request fails.
- Responsive design for desktop and mobile devices.

## Run It on Your Computer

**Requirements:** Python 3.10 or newer.

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
.\.venv\Scripts\python app.py
```

### macOS / Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open the application in your browser:

`http://127.0.0.1:5000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/members` | Retrieves all team members |
| PATCH | `/members/<id>` | Updates a member's availability |

Example PATCH request:

```json
{
  "available": true
}
```

## Testing

Tested using the provided `check_members.py` script.

**Test Results: 13 passed, 0 failed**

Tests covered:
- GET members endpoint
- PATCH availability endpoint
- Database persistence
- Boolean validation
- Invalid request handling
- Non-existent member handling

Additional manual tests:
- Availability remains saved after refreshing.
- Failed save requests revert the toggle.
- Available member count remains correct.
- Mobile responsive layout checked.

## Project Structure

```text
VirtualWorks_Team_Availability_Tracker/
│
├── app.py
├── members.json
├── requirements.txt
├── check_members.py
├── README.md
├── .gitignore
│
└── static/
    ├── index.html
    ├── app.js
    └── style.css
```

## What I Learned

- Building REST API endpoints using Flask.
- Working with SQLite databases.
- Using JavaScript Fetch API to communicate with the backend.
- Handling API errors and failed requests.
- Updating UI based on saved database values.
- Testing API endpoints and responsive web layouts.

## Credits

Created as part of the VirtualWorks Full Stack Development Internship Task 5.