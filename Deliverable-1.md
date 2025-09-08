# Product Definition
### 1. Project Overview
> ### 1.1 Description of the Problem and Its Software Solution
> > In Colombia, and particularly in Antioquia, cacao diseases (in this case, Moniliasis) severely affect fruit productivity and quality. Currently, detection methods are slow, inaccurate, and rely on farmers' visual judgment, which can cause significant losses.

> > The proposed solution is an intelligent system composed of capacitive sensors (developed at EAFIT's SISE) connected to a mobile app that determines the fruit's condition (unripe, ripe, diseased). Additionally, the app will feature geolocation to map growing areas with disease presence, creating community alerts and allowing farmers to make informed decisions.

> > This app will function as a kind of agricultural SIATA, identifying and visualizing disease outbreaks in real time on a map, with alerts and historical analysis.

> ### 1.2 Project People and Roles
> > The project is composed of:

> > <img width="453" height="328" alt="image" src="https://github.com/user-attachments/assets/ca200912-c0bd-43ca-b36b-1fa32106c8e1" />

> ### 1.3 Target Audience and Context
> > The system is aimed at:
> > - Small and medium-sized cocoa farmers located in rural regions of Antioquia.
> > - Agricultural associations interested in pest and disease monitoring.
> > - Agroindustrial researchers for behavior pattern analysis.

> > Technical Context:
> > - Capacitive sensor device connected to an ESP32 microcontroller.
> > - Data transmission to a mobile app via Bluetooth and WiFi.
> > - Signal processing and interpretation.
> > - Real-time display of fruit status + GPS location.
> > - Heat map to observe affected areas.
> > - Possible connection to a cloud database (Firebase or Supabase).
> > <img width="941" height="523" alt="image" src="https://github.com/user-attachments/assets/b214b3d0-aa86-42a5-99c0-9fa79f3d1789" />

> > Context diagram:

> > <img width="623" height="622" alt="drawio context (1) drawio" src="https://github.com/user-attachments/assets/dabf2074-3f3f-43cd-8b61-606a3be53538"/>

> ### 1.4 Description of the interaction process

> > User: Farmer
> > Below is a brief description of the program flow.
> > User: Farm Administrator/Farmer
> > Flowchart:

> > <img width="849" height="819" alt="CocoApp_Flujo drawio (3)" src="https://github.com/user-attachments/assets/25c0eb9a-ce4e-4d19-9946-d31e509618e8"/>

> ### 1.5 Glossary of Terms
> > - Capacitance: Electrical magnitude related to the internal state of the fruit.
> > - ESP32: Microcontroller used to process sensor signals.
> > - SIATA: Early Warning System for the Aburrá Valley; conceptual reference for this project.
> > - Geolocation: Recording of coordinates of the location where the analysis is performed.
> > - Heat map: Color visualization based on intensity or frequency of events.
> > - Firebase: Platform used for real-time data storage and analysis.
> > - Moniliasis: Fungal disease that primarily affects cacao crops, affecting their development and quality.
> > - SISE: Embedded Systems Seedbed at EAFIT University.

### 2. Needs Determination
> ### 2.1 Functional Requirements
> > Techniques used: Brainstorming + user stories
> > Participants: Full team
> > Evidence: Photos of the session and work on the wiki
> > <img width="1094" height="549" alt="image" src="https://github.com/user-attachments/assets/64290601-c793-49cd-9c0c-f9cfb7e8e0e0"/>

> > Functional Requirements:
> > - RF01: Capture GPS location of the analysis.
> > - RF02: Display records on an interactive map.
> > - RF03: Display visual alerts for critical areas.
> > - RF04: Save historical records with filters by date and area.
> > - RF05: Record and edit crop and user information.

> > To explain it better, we decided to divide it into modules that contain certain requirements. They are as follows:
> > Module: User:
> > > - RF01. The system must allow users to register and authenticate using email and password.
> > > - RF02. The system must allow password recovery or change.
> > > - RF03. The system must allow logging out.
> > > - RF04. The system must allow viewing and editing profile data.

> > Module: Cocoa Analysis
> > > - RF05. The system must allow you to record an analysis with: Fruit condition (healthy, ripe, diseased) - Optional comment - Photo (base64 encoded) - Measurement in nanofarads (nF) - Automatic geographic location (GeoJSON).
> > > - RF06. The system must save the analysis associated with: User who performed it - Lot and crop - Date and time (timestamp)

> > Module: Map
> > > - RF07. The system must display all analyses recorded as geotagged points on a map (OpenStreetMap).
> > > - RF08. The system must allow viewing of analysis details in a pop-up panel when clicking on a point (photo, comment, ID, status, tag).

> > Module: Alerts
> > > - RF09. The system must calculate whether a threshold for diseased fruit is exceeded in an area. If the threshold is exceeded, the system must generate an alert and send a push notification to the user.

> > Module: History -
> > > - RF11. The system must allow viewing a filterable analysis history (by date, batch, status, etc.).

> ### 2.2 Background Scanning
> > A. Plantix
> > > URL: https://plantix.net
> > > App that diagnoses diseases by photo. Does not display community maps or critical areas.

> > B. AgroSmart
> > > URL: https://agrosmart.com.br
> > > A tool for large-scale crops, focused on climate and sensors. Not accessible to small farmers.

> > C. CropIn
> > > URL: https://www.cropin.com
> > > A business platform with satellite analysis. Does not allow manual input or community maps.

> > <img width="1169" height="491" alt="image" src="https://github.com/user-attachments/assets/8066ba3e-bdcf-4a6e-b0f7-cd84a3a6a383" />

> > What makes our app different:
> > - Simple, accessible, and specific to cocoa.
> > - Visualizes diseased areas on a community map.
> > - Adapts to the needs and geolocation of cocoa farmers.
> > - Integration with precise sensors.

### 3. User Story Mapping and Product Backlog
> ### 3.1 Story Mapping
> > Main user objective: Monitor the health status of the cacao and view affected areas on a map.

> > Epic 1: User and Crop Management
> > > - HU01: As a farmer, I want to register in the app to save my information.
> > > - HU02: As a farmer, I want to record my crops and plots to organize them.

> > Epic 2: Data Analysis
> > > - HU03: As a farmer, I want to view the status of the fruit (healthy, ripe, diseased).
> > > - HU04: As a farmer, I want my location to be automatically captured when I perform an analysis.
> > > - HU05: As a farmer, I want to save the analysis data for later reference.

> > Epic 3: Map Visualization
> > > - HU06: As a farmer, I want to see all analysis records on a map.
> > > - HU07: As a farmer, I want to identify areas with a high concentration of diseases using colors or alerts.
> > > - HU08: As a farmer, I want to be able to filter the map data by date or field.

> > Epic 4: History and Reports
> > > - HU09: As a farmer, I want to see a history of my analysis records.
> > > - HU10: As a farmer, I want to export my data by area and date.

> > <img width="723" height="256" alt="image" src="https://github.com/user-attachments/assets/1388764c-87d4-4ee5-80eb-41f465061a4d" />

> ### 3.2 Backlog
> > The following is a detailed description of the project backlog:

> > HU03: As a farmer, I want to record a manual analysis.
> > > - Tasks: Create form - Add status fields (healthy, ripe, diseased) - Validate data entry.
> > > - Acceptance Criteria: The user can record the analysis and it is saved correctly.
> > > - Estimate: 3 points.
> > > - Responsible: Frontend Developer.

> > The project backlog (for now) is attached with the HUs:

> > <img width="575" height="444" alt="image" src="https://github.com/user-attachments/assets/1f9bb32d-ba7e-4691-b0c2-999f1d3fd393" />

> ### 3.3 Sprint 1 Planning
> > The HUs related to Sprint 1 are also in the backlog. We emphasized:
> > > - Sending and saving data with FastAPI
> > > - Displaying a map with geotagged points ***
> > > - Sending an alert if the threshold is exceeded
> > > - Push notifications ***

# Architecture Design
> ### 1. Scope
> > The project MVP is limited to:
> > - Automatically geolocating the analysis.
> > - Saving data to the cloud.
> > - Display a map with the records made.
> > - View critical areas using visual alerts.
> > - View record history by area and date.
> > - Sensor integration.
> > - Web dashboard for mass analysis.

> > Regarding the modular structure of the project, we have the following diagrams, for the Frontend and Backend respectively:

> > - <img width="821" height="498" alt="image" src="https://github.com/user-attachments/assets/5d41d9dc-06ba-4bc3-8d8f-1e94e9a542f4"/>
> > - <img width="781" height="413" alt="image (1)" src="https://github.com/user-attachments/assets/7cafc06c-e1ac-4588-ad28-91348249b337"/>

> ### 2. System Dimensions and Non-Functional Requirements
> > - Expected users: up to 100 farmers in pilot tests.
> > - Estimated requests: 1,000-1,500 per month (registration and query).
> > - Expected response time: less than 2 seconds per operation.

Non-functional requirements:
> > - Usability: intuitive interface, rural-friendly design.
> > - Accessibility: possible offline use (temporary local cache).
> > - Security: user authentication (Google/Firebase Auth).
> > - Maintainability: modular code, GitHub repository.
> > - Scalability: future integration with sensors and web dashboard.

> ### 3. Domain Modeling
> > Regarding the domain, we consider the following main entities:
> > - User (id, name, email, role)
> > - Crop (id, name, location, user_id)
> > - Field (id, name, crop_id)
> > - Analysis (id, fruit_status, location, date, field_id)
> > - Zone (id, coordinates, alert_level)
> > - Alert (id, type, zone_id, date)

> ### 4. Component Description
> > A description of the system components that will be used in the project is attached.

> > <img width="814" height="152" alt="image" src="https://github.com/user-attachments/assets/90bb009c-25c6-4c00-91c6-390033386dc0" />

> ### 5. Technologies to be used
> > A summary of the technologies to be used in the project is attached.

> > <img width="808" height="176" alt="image" src="https://github.com/user-attachments/assets/5fcba124-479c-44a2-9ef8-b46557848f8c" />

# Interface Design
> ### 1. Prototype
> > Some of the mockups created for the app are attached:

> > <img width="693" height="374" alt="image" src="https://github.com/user-attachments/assets/047954ed-9a3b-4034-9f12-33690f2c4dbd" />

> ### 2. Prototype Testing
> > The previous mockups are presented to the different Product Owners and everyone agrees on the preliminary designs. Initials of the app.

> > They recommend emphasizing the map, as they believe it is what is most valuable to both them and the end users.