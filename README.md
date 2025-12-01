# QueueMaster

QueueMaster is a lightweight Flask-based web application for simulating queueing systems (e.g., G/G/C, M/G/C) and performing analytical queueing-model calculations. It supports multiple servers, optional priority levels, and generates visual outputs such as Gantt charts and summary graphs.

## 🚀 Key Features
- Interactive web interface for configuring and running simulations  
- Multiple arrival/service distributions (Poisson, Exponential, Normal, Uniform, etc.)  
- Multi-server and priority-based simulation options  
- Visual output using matplotlib (Gantt charts, bar charts, etc.)  
- Analytical queueing-model calculations  

## 📦 Requirements
- Python 3.8 or newer (3.9/3.10 recommended)  
- Packages listed in `requirements.txt`:
  - Flask   
  - matplotlib  

## 🖥️ Setup (Windows)
- Create and activate a Python virtual environment  
- Upgrade pip  
- Install dependencies from `requirements.txt`  

## ▶️ Running the Application (Windows)
Run the Flask application, then open in your browser at:  
**http://127.0.0.1:5000/**

## 📂 Project Structure
README.md
app.py # Flask application
queueing_code.py # Analytical model calculations
simulator.py # Simulation engine + matplotlib figures
requirements.txt # Project dependencies
Procfile # For deployments
templates/ # HTML templates (Jinja2)
static/ # CSS, JS, images

## 📈 Future Improvements
- Add unit tests for simulation and analytical models  
- Add result comparisons between simulation and analytical outputs  
- Improve UI/UX and add dark mode  
- Add support for additional distributions  
- Add downloadable simulation reports  

## ⭐ Support
If you find this project helpful, please **🌟 star the repo on GitHub!**
