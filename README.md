# DataSphere 🌐📊

DataSphere is an interactive data visualization dashboard that transforms raw data into actionable insights.  
Built with **Flask (Python)**, **React (JavaScript)**, and **MongoDB**, it offers dynamic charts and intuitive analytics using **D3.js** and **Chart.js**.

🔗 **Live Application:** [DataSphere Dashboard](https://poetic-mooncake-a5c15f.netlify.app/)

---

## 🚀 Features

- 📊 **Advanced Visualizations** – Interactive graphs for intensity, likelihood, relevance, topics, and regions
- 🔍 **Dynamic Filtering** – Filter by year, country, city, sector, PEST & SWOT factors
- ⚡ **Fast & Scalable** – Built with Flask API + MongoDB for seamless data handling
- 🎨 **Modern UI** – Developed using React & Bootstrap for a smooth user experience
- 🔗 **RESTful API** – Provides structured data access for custom analytics

---

## 📁 Project Structure

```plaintext
DataSphere/
│── backend/               # Flask Backend
│   ├── app.py             # Main Flask app
│   ├── config.py          # Configuration file
│   ├── database.py        # MongoDB connection
│   ├── routes.py          # API routes
│   ├── requirements.txt   # Dependencies
│   ├── data/
│   │   └── jsondata.json  # Provided dataset
│
│── frontend/              # React Frontend
│   ├── src/
│   │   ├── components/    # UI Components
│   │   │   ├── Dashboard.js
│   │   │   ├── Charts.js
│   │   │   └── Filters.js
│   │   ├── services/      # API requests
│   │   ├── App.js
│   │   └── index.js
│   ├── package.json       # React dependencies
│   └── .env               # Environment variables
│
│── README.md              # Project Documentation

🛠️ Installation & Setup
1. Clone the Repository
git clone https://github.com/BadakalaYashwanth/DataSphere-.git
cd DataSphere

2. Backend Setup (Flask + MongoDB)
cd backend
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py


Ensure MongoDB is running and the dataset (jsondata.json) is loaded.

3. Frontend Setup (React + Chart.js)
cd frontend
npm install
npm start

🔗 API Endpoints
Endpoint	Method	Description
/data	GET	Fetch all data
/countries	GET	Get unique countries
📊 Technologies Used

Backend: Flask, MongoDB

Frontend: React, Bootstrap

Visualization: D3.js, Chart.js, Plotly

API: RESTful Flask API

📌 Contributing

Contributions are welcome!
Feel free to submit issues, fork the repository, and create pull requests.

📜 License

This project is licensed under the MIT License.

🔍 DataSphere – Transforming data into actionable insights! 🚀


---

Would you like me to also add:

- ✅ **Badges** (e.g., build, license, tech stack)
- 🖼️ **Preview screenshots** section
- 🐳 **Docker instructions**

to make it even more professional on GitHub?
│── .gitignore             # Ignore unnecessary files
│── docker-compose.yml     # Docker setup (if needed)
