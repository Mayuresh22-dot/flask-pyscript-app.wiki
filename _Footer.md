from flask import Flask, request, jsonify, send_from_directory
import sqlite3
import pandas as pd
import os

app = Flask(__name__)
DATABASE = 'hospital.db'
TEMPLATES_FOLDER = 'templates'
EXCEL_FILE = 'patients_data.xlsx'

def init_db():
    with sqlite3.connect(DATABASE) as conn:
        cur = conn.cursor()
        cur.execute('''
            CREATE TABLE IF NOT EXISTS patients (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                paperDate TEXT NOT NULL,
                dob TEXT NOT NULL,
                gender TEXT NOT NULL,
                bloodGroup TEXT NOT NULL,
                age INTEGER NOT NULL,
                mobile TEXT NOT NULL,
                address TEXT NOT NULL,
                message TEXT NOT NULL
            )
        ''')
        conn.commit()

@app.route('/')
def index():
    return send_from_directory(TEMPLATES_FOLDER, 'index.html')

@app.route('/add_patient', methods=['POST'])
def add_patient():
    data = request.get_json()
    try:
        # Save to SQLite database
        with sqlite3.connect(DATABASE) as conn:
            cur = conn.cursor()
            cur.execute('''
                INSERT INTO patients (name, paperDate, dob, gender, bloodGroup, age, mobile, address, message)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            ''', (
                data['name'], data['paperDate'], data['dob'], data['gender'], data['bloodGroup'],
                data['age'], data['mobile'], data['address'], data['message']
            ))
            conn.commit()
        
        # Save to Excel file
        save_to_excel(data)
        
        return jsonify({'success': True})
    except Exception as e:
        print(f"Error: {e}")
        return jsonify({'success': False}), 500

def save_to_excel(data):
    # Load existing data if the file exists
    if os.path.exists(EXCEL_FILE):
        df = pd.read_excel(EXCEL_FILE)
    else:
        df = pd.DataFrame(columns=['name', 'paperDate', 'dob', 'gender', 'bloodGroup', 'age', 'mobile', 'address', 'message'])
    
    # Append new data
    new_data = pd.DataFrame([data])
    df = pd.concat([df, new_data], ignore_index=True)
    
    # Save to Excel
    df.to_excel(EXCEL_FILE, index=False)

if __name__ == '__main__':
    init_db()
    app.run(debug=True)
