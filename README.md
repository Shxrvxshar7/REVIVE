# 🌐 Revive – Intelligent Disaster Response & Communication Platform  
*A project by Team Matrix Infinity*  

---

## 🚨 The Challenge  
India faces recurring challenges in disaster management due to:  
- Lack of **real-time, reliable situational awareness**  
- **Communication breakdowns** during network outages  
- **Inefficient coordination** between agencies and civilians  

These gaps result in **delayed rescue operations**, **avoidable fatalities**, and **unmanaged relief efforts**.  

---

## 💡 Our Vision – Revive  
**Revive** is an **AI-driven, IoT-enabled disaster management ecosystem** that ensures **uninterrupted communication, intelligent data analysis, and coordinated relief efforts** before, during, and after disasters.  

**Key Capabilities**:  
- 🌍 **Multi-Source Live Data Aggregation**: Scrapes and processes information from **social media, news portals, and civilian reports** in real-time.  
- 🤖 **AI-Powered Intelligence**: Uses **NLP & Computer Vision** to analyze text, images, and videos, classify disaster types, detect affected regions, and prioritize urgent cases.  
- 📡 **IoT-Based Communication Backbone**: Deployable **LoRa mesh network nodes** ensure data and SOS requests are transmitted even when internet and cellular services are unavailable.  
- 🗺️ **Rescue Command Dashboard**: Real-time visualization of affected areas, rescue team locations, supply chain updates, and civilian distress signals.  
- 💰 **Relief & Logistics Management**: Tracks donations, resources, and supply distribution for transparent recovery operations.  

---

## 🔁 Three-Phase Operational Model  

### 🟩 **Pre-Disaster Preparedness**  
- **Predictive Data Analysis** from historical disaster datasets  
- **Automated Web Scraping** of news and social feeds for early warnings  
- **AI-Driven Disaster Classification** by type, scale, and probable impact  
- Instant **alerts to rescue agencies** with location-based insights  

### 🟧 **Mid-Disaster Response**  
- **Deployment of Revive IoT Communication Units** to restore field connectivity  
- Civilians send **SOS alerts, supply requests, and geotagged images** via mobile/web interface  
- **LoRa Mesh Networking** relays critical data to command centers  
- **AI Prioritization Engine** ranks requests based on urgency, location, and severity  

### 🟥 **Post-Disaster Recovery**  
- **Crowdsourced Damage Mapping** with AI-enhanced geospatial analysis  
- **Ongoing Situation Monitoring** through web scraping and IoT sensor updates  
- **Donation & Resource Tracking** for transparent relief distribution  
- **Performance Analytics** to evaluate disaster response efficiency  

---

## 🧠 Technical Intelligence & Architecture  

### **AI & Machine Learning**  
- **Natural Language Processing (NLP)** to extract location and event details from text-based sources  
- **Computer Vision Models** to analyze images and videos from social media and civilian uploads  
- **Reinforcement Learning for Resource Allocation** to optimize supply delivery routes  
- **Disaster Category Classifier** trained on historical datasets for accurate event tagging  

### **Data Aggregation & Web Scraping**  
- **Multi-Platform Scraping Pipelines** for Twitter, Instagram, news portals  
- **Automated Content Filtering** to remove noise and irrelevant data  
- **Real-Time Data Stream Processing** for instant dashboard updates  

### **IoT Communication Network**  
- **LoRa Mesh Nodes** for decentralized disaster-time communication   
- **Field-Deployable Revive Nodes** to connect remote nodes via mesh network 

---

## ⚙️ Technology Stack  

| Category | Technologies |
|----------|--------------|
| **Frontend** | ⚛️ React.js, Tailwind CSS |
| **Backend** | 🌐 Express.js, Node.js |
| **Database** | 🍃 MongoDB |
| **Mapping** | 🗺️ Google Maps API |
| **AI/ML** | 🤖 Gemini AI, TensorFlow, OpenCV, NLP pipelines |
| **Web Scraping** | 🕸️ Selenium, Instaloader, BeautifulSoup |
| **IoT & Communication** | 📡 LoRa Mesh Network, ESP32-based Communication Units |

---

## 📂 Repository Structure  

| Directory | Description |
| --------- | ----------- |
| `/api`    | Backend code with Express.js and MongoDB integration |
| `/client` | Frontend code built using React.js |

---


## 📸 Screenshots
![model](model.png)
![screenshots1](revive-screenshot-1.png)
![screenshots2](revive-screenshot-2.png)
![screenshots3](mobile-webserver.png)

---

**Repository Structure:**
| Directory   | Description              |
| ------------- | ------------------------------------- |
| /api   | Houses the backend codebase developed with MongoDB and the server side code with express.js. |
| /client   | Contains the frontend codebase built with React.js. |


---

## Getting Started


1. **Clone the repository:**
   ```bash
   git clone https://github.com/Vishaal19fl/revive-matrix-infinity
   ```

2. **Install dependencies:**
   ```bash
   cd revive-matrix-infinity
   npm install
   ```

3. **Set up environment variables:**
   Create a `.env` file in the root directory and add the following:
   ```
   PORT=3000
   MONGO=your-mongodb-uri
   CLOUDINARY_API_KEY=your-cloudinary-api-key
   CLOUDINARY_API_SECRET=your-cloudinary-api-secret
   ```

4. **Start the backend server:**
   ```bash
   cd api
   yarn start
   ```
   
5. **Start the frontend server:**
   ```bash
   cd client
   yarn dev --host
   ```   

6. **Open your browser:**
   Navigate to http://localhost:3000 to view the application.

Make sure to replace `your-mongodb-uri`, `your-cloudinary-api-key`, and `your-cloudinary-api-secret` with your actual MongoDB URI and Cloudinary API credentials. This will ensure proper functioning of the application.

---

**Team:**
| Name      | GitHub Username |
| -------------- | --------------- |
| Vishaal Krishna    | @Vishaal19fl    |
| Sharvesh A R     | @Shxrvxshar7    |
| Surya Prakash G  | @surya-prakash047 |
| Vishaal S    | @Vishaal-Sathya    |
| Mentor     | Rakesh Kumar (@RakeshMahi)  |  

---





