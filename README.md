# Student-portfolio
from flask import Flask, request, jsonify
from flask_cors import CORS
import datetime

app = Flask(__name__)
# CORS allows your Acode live preview to talk to the Python server
CORS(app)

@app.route('/')
def home():
    return "Akash's Portfolio Backend is Running!"

@app.route('/contact', methods=['POST'])
def handle_contact():
    data = request.json
    name = data.get('name')
    email = data.get('email')
    message = data.get('message')

    if not name or not email or not message:
        return jsonify({"status": "error", "message": "All fields are required."}), 400

    # Save the message to a text file in your folder
    timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open("messages.txt", "a") as file:
        file.write(f"[{timestamp}] Name: {AKASH S} | Email: {akashsuresh112007@gmail.com}\nMessage: {message}\n{'-'*40}\n")

    return jsonify({"status": "success", "message": f"Thanks {name}, your message was received!"})

if __name__ == '__main__':
    app.run(host='127.0.0.1', port=5000, debug=True)
