from flask import Flask, render_template, request, redirect
from datetime import datetime

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

@app.route('/submit', methods=['POST'])
def submit():
    title = request.form.get('title')
    requester = request.form.get('requester')
    notes = request.form.get('notes')

    with open('requests.txt', 'a') as f:
        f.write(f"[{datetime.now()}] {requester or 'Anonymous'}: {title}\nNotes: {notes or 'None'}\n\n")

    return redirect('/thanks')

@app.route('/thanks')
def thanks():
    return render_template('thanks.html')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
