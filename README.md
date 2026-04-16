## How It Works

### Main Components

**API Configuration**
```python
URL = 'https://v2.jokeapi.dev/joke/Programming?blacklistFlags=nsfw,religious,political,racist,sexist,explicit'
```
Fetches programming jokes with content filters to exclude inappropriate material.

**Credential Management**
```python
with open('Python CS/creds_email.json', 'r') as f:
    creds = json.load(f)
```
Loads email credentials from external JSON file to keep sensitive data separate from source code.

**Logging Setup**
```python
logging.basicConfig(filemode='a', filename=LOGFILE, level=logging.INFO, 
                    format='%(levelname)s - %(asctime)s - %(message)s')
```
Configures append-mode logging with timestamps to track all operations and errors.

### Functions

#### `get_joke_content()`
Retrieves jokes from JokeAPI and handles two formats:
- **Single-part jokes**: Returns joke directly
- **Two-part jokes**: Returns setup and delivery (question/punchline format)
- Returns `None` if API encounters an error

#### `send_email(joke)`
Sends the joke via Gmail SMTP:
1. Connects to `smtp.gmail.com:587`
2. Establishes TLS encryption with `starttls()`
3. Authenticates using credentials from JSON file
4. Sends joke as email body
5. Handles specific exceptions:
   - `SMTPConnectError` - Cannot reach mail server
   - `SMTPAuthenticationError` - Invalid credentials
   - `SMTPException` - Email sending failure

### Execution Flow
### Exception Handling Strategy

Uses **specific exception types** instead of generic `except` blocks:
- Each SMTP error type is caught individually
- API errors are validated via JSON response
- All errors log descriptive messages before exiting
- Prevents silent failures and improves debugging
