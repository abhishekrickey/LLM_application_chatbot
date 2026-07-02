# LLM Chatbot Web Application

A simple ChatGPT-style web application built with **Flask**, **Transformers**, and **JavaScript**. The application hosts a Hugging Face language model on a Flask backend and provides a web-based chat interface.

## Features

* Flask backend server
* Interactive web-based chatbot interface
* Hugging Face Transformer model integration
* Conversation history support
* REST API communication between frontend and backend

## Project Structure

```text
LLM_application_chatbot/
│
├── app.py                  # Flask backend
├── static/
│   ├── css/
│   ├── script.js
│   ├── Bot_logo.png
│   └── user.jpeg
├── templates/
│   └── index.html
└── README.md
```

## Prerequisites

* Python 3.11
* pip
* IBM Skills Network Cloud IDE (or any Python environment)

## Installation

Install the required packages:

```bash
python3.11 -m pip install flask
python3.11 -m pip install flask_cors
python3.11 -m pip install transformers==4.38.2
python3.11 -m pip install torch==2.2.1
```

## Running the Application

Start the Flask server:

```bash
flask run
```

or

```bash
python3.11 app.py
```

After the server starts, you'll see a URL similar to:

```text
http://127.0.0.1:5000
```
 go to that url and copy the url which shows as this.
 ```text
 'https://sinanz-5000.theianext-0-labs-prod-misc-tools-us-east-0.proxy.cognitiveclass.ai/'
	
```
If you're using **IBM Skills Network Cloud IDE**, click the **App Launch** button to open the application give the port number it running . It will generate a public URL similar to:

```text
https://<your-workspace>-5000.theianext-<region>.proxy.cognitiveclass.ai/
```

> **Note:** This URL is unique for every Cloud IDE session.

## Configure the Frontend

Open `static/script.js`.

Locate the following line:

```javascript
const url = "YOUR_URL_HERE";
```

Replace it with your application URL followed by `/chatbot`.

Example:

```javascript

```

For example:

```javascript
const url = "https://u20641a05f0-5000.theianext-1-labs-prod-misc-tools-us-east-0.proxy.cognitiveclass.ai/chatbot";
```

> If you're running the application locally, you can simply use:

```javascript
const url = "/chatbot";
```

or

```javascript
const url = "http://127.0.0.1:5000/chatbot";
```

## Launch the Application

After updating `script.js`, restart the Flask server:

```bash
flask run
```
And now  navigate to your homepage at / and try out your chatbot!
the web should look like this.

<img width="1610" height="815" alt="lab2-11" src="https://github.com/user-attachments/assets/39eef8bb-f787-4bcd-ad89-e142c62ed486" />



Open the application in your browser and start chatting with the chatbot.

## output prompts u cane see in terminal as 
```code
 instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
{'prompt': "hello i'm bob, nice to meet  you. can i know your name ?"}
127.0.0.1 - - [02/Jul/2026 06:49:31] "POST /chatbot HTTP/1.1" 200 -
{'prompt': 'we do have same names, good to know you'}
127.0.0.1 - - [02/Jul/2026 06:50:15] "POST /chatbot HTTP/1.1" 200 -
127.0.0.1 - - [02/Jul/2026 06:50:26] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [02/Jul/2026 06:50:26] "GET /static/css/style.css HTTP/1.1" 304 -
127.0.0.1 - - [02/Jul/2026 06:50:26] "GET /static/script.js HTTP/1.1" 304 -
{'prompt': 'hello im john.'}
127.0.0.1 - - [02/Jul/2026 06:50:41] "GET /static/user.jpeg HTTP/1.1" 304 -
127.0.0.1 - - [02/Jul/2026 06:51:00] "POST /chatbot HTTP/1.1" 200 -
127.0.0.1 - - [02/Jul/2026 06:51:01] "GET /static/Bot_logo.png HTTP/1.1" 304 -
{'prompt': 'i like soft and pleasent musics'}
127.0.0.1 - - [02/Jul/2026 06:54:21] "POST /chatbot HTTP/1.1" 200 -
```

## Technologies Used

* Python
* Flask
* Flask-CORS
* Hugging Face Transformers
* PyTorch
* HTML
* CSS
* JavaScript

## Notes

* The public application URL changes whenever a new Cloud IDE workspace is launched. Always update the API endpoint in `static/script.js` before testing.
* The chatbot uses the Hugging Face `facebook/blenderbot-400M-distill` model.
* Conversation history is maintained during the current server session.
