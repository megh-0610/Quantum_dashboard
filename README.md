### Quantum Dashboard

-----

### **Overview**

Quantum Dashboard is a web-based application developed to simplify and visualize quantum computing operations using Qiskit and FastAPI. The dashboard provides an interactive interface where users can experiment with quantum circuits, monitor qubit states, and explore basic quantum computing concepts in a user-friendly way.

The project combines frontend visualization with backend quantum processing to create a simple and educational quantum computing platform.

-----

### **Features**

* **Quantum Circuit Simulation**: Simulate and execute quantum circuits using Qiskit.
* **Interactive Dashboard**: Clean and responsive interface for managing quantum operations.
* **Qubit Visualization**: View and understand qubit states and circuit behavior.
* **FastAPI Backend**: High-performance backend API for handling quantum operations.
* **Real-time Processing**: Execute quantum functions dynamically from the dashboard.
* **Educational Purpose**: Helps beginners understand fundamental quantum computing concepts.

-----

### **Project Structure**

The project structure is organized into frontend and backend sections for better maintainability and development.

```bash
quantum-dashboard/
├── .venv/
├── frontend/
│   └── index.html
├── backend/
│   ├── __pycache__/
│   ├── main.py
│   ├── requirements.txt
├── README.md
```

* **`frontend/`**: Contains the frontend files built using HTML and CSS for the dashboard interface.
* **`backend/`**: Contains the FastAPI server and quantum processing logic implemented using Python and Qiskit.
* **`.venv/`**: Stores the Python virtual environment and installed dependencies required for the project.
* **`__pycache__/`**: Automatically generated Python cache files created during execution.
* **`README.md`**: Documentation file for the project.

-----

### **Getting Started**

Follow these steps to run the project locally.

#### **Prerequisites**

* Python 3.8+
* Qiskit
* FastAPI
* Git

-----

### **Backend Setup**

1. Navigate to backend folder

```bash
cd backend
```

2. Create virtual environment

```bash
python -m venv .venv
```

3. Activate virtual environment

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux/Mac

```bash
source .venv/bin/activate
```

4. Install dependencies

```bash
pip install -r requirements.txt
```

5. Run FastAPI server

```bash
uvicorn main:app --reload
```

The backend server starts at:

```bash
http://localhost:8000
```

-----

### **Frontend Setup**

1. Navigate to frontend folder.
2. Open `index.html` in your browser.
3. The frontend connects with the FastAPI backend.

-----

### **Usage**

* Open the dashboard in browser.
* Create or simulate quantum circuits.
* Explore qubit states and operations.
* Interact with backend quantum processing features.

-----

### **Technologies Used**

* Python
* FastAPI
* Qiskit
* HTML
* CSS
* Git & GitHub

-----

### **Acknowledgments**

* Qiskit — For providing quantum computing tools and simulators.
* FastAPI — For backend API development.
* IBM Quantum — Inspiration and quantum ecosystem support.

------
