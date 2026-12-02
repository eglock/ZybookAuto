# ZybookAuto
Automatically completes activities on Zybooks, with ability to vary time between answer submission.

*NOTE: This repository is no longer actively maintained. If you encounter any issues feel free to open a merge request and I will review it.*

Requires python to be installed on your computer. For Linux it shoudl be `python` or `python3` and for windows it will be `python` and make sure it is added to PATH.<br>
Also requires `pip` and `requests` library which can be installed using:
`pip install requests` 

---

## How to use
<ol>
<li>Clone the repository</li>
<li>Open cfg.py in a text editor and add your login for Zybooks (email and password)</li>
<li>Open the terminal in the ZybookAuto directory</li>
<li>Run ZybookAuto.py (e.g. python3 ZybookAuto.py)
</ol>

## Recent Updates
### Updated README
Added instructions for use and more detailed requirements.<p>
**Changes:**
* **README.md**: Added instructions and requirements to make it more user friendly for new users of github or python :)
### Fixed ZybookAuto Authentication
Fixed the "Ill-formatted request" error by updating how the script handles authentication. The Zybooks API no longer accepts the `auth_token` as a query parameter for GET requests. It now needs to be in the `Authorization` header.

**Changes:**
* **ZybookAuto.py**: Updated `signin` to pull `auth_token` and set a global `Authorization: Bearer <token>` header on the session.
* **GET Requests**: Updated `get_books`, `get_chapters`, and `get_problems` to remove deprecated query parameters.
* **Compatibility**: POST requests still include the token in the body for legacy support. Using the session header for authentication.