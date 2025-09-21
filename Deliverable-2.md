# Business Plan
### 1. Business Plan
> ### 1.1 Executive Summary
> > - **Business Description:**
> > > CocoApp is an innovative technological solution specifically designed to revolutionize cacao farming in the Antioquia region of Colombia. The web application integrates capacitive sensor technology developed at EAFIT's SISE (Embedded Systems Seedbed) with artificial intelligence algorithms to address two critical problems affecting cacao farmers:
> > > - Late and inaccurate detection of cacao diseases (especially Moniliasis)
> > > - Difficulty in determining the optimal harvest time

> > > The application functions as an "agricultural SIATA," creating a real-time interactive map that visualizes disease outbreaks and cacao ripening stages in different growing areas. Farmers use capacitive sensors connected to ESP32 microcontrollers that, along with GPS geolocation, allow them to:
> > > - Automatically identify the fruit's condition (unripe, ripe, diseased)
> > > - Create community alerts about affected areas
> > > - Generate heat maps to visualize disease patterns
> > > - Maintain a detailed analysis history by area and date

> > - **Founders / Management Team:**
> > > The CocoApp team is made up of Systems Engineering students from EAFIT University with complementary skills and relevant experience:
> > > - Software development experience: Handling web technologies (React Native), databases (Firebase/Supabase), and embedded systems (ESP32)
> > > - Local context knowledge: Deep understanding of agricultural challenges in Antioquia
> > > - Diverse technical capabilities: Frontend, backend, sensor management, data analysis
> > > - Multidisciplinary approach: Combining systems engineering with agroindustrial knowledge

> > > Additionally, we have the support of the university's Embedded Systems Seedbed, which is staffed by students from Physics and Agricultural Engineering, as well as professors who are fully versed in these areas.
> > > The work team is:

> > > <img width="551" height="325" alt="image" src="https://github.com/user-attachments/assets/b56ebd35-14dd-4bd5-bb96-0d33d0b44f76" />

> > - **Products / Services:**
> > > Main Product: Web application that includes:

> > > - Cacao Analysis Module:
> > > > - Analysis log with fruit status, comments, and Base64-encoded photos
> > > > - Automatic measurement in nanofarads (nF) using capacitive sensors
> > > > - Automatic geographic location capture (GeoJSON)

> > > - Interactive Maps Module:
> > > > - OpenStreetMap display of all recorded analyses
> > > > - Geotagged points with detailed information
> > > > - Pop-up panels with photos, comments, measurements, and fruit status

> > > - Smart Alerts Module:
> > > > - Automatic calculation of diseased fruit thresholds by area
> > > > - Generation of alerts when critical thresholds are exceeded
> > > > - Push notifications to affected users

> > > - User Management Module:
> > > > - Secure registration and authentication
> > > > - Profile and crop management
> > > > - Password recovery

> > > - History Module:
> > > > - Filterable query of historical analyses
> > > > - Filters by date, field, status, zone
> > > > - Trend and pattern analysis

> > - **Target Market:** 
> > > Our primary target market is small and medium-sized cocoa producers in Antioquia, who represent a significant part of the region’s cocoa industry. We also target agricultural cooperatives, producer associations, and cocoa processing companies seeking to improve the efficiency and quality of their supply chain.

> > > - Primary Market: Small and medium-sized cocoa producers in Antioquia
> > > > - Estimated Size: Approximately 25,000 producers in the region
> > > > - Characteristics: Family-owned farms of 1-10 hectares
> > > > - Profile: Producers with limited access to specialized technology for crop diagnosis

> > > - Secondary Market:
> > > > - Agricultural associations: Cooperatives and cocoa federations
> > > > - Agro-industrial researchers: For pattern and behavior analysis
> > > > - Cocoa exporting companies: Interested in traceability and quality
> > > > - Consulting agronomists: Providing advisory services to producers

> > - **Competition:** 
> > > Key differentiators of CocoApp:

> > > - Compared to Plantix:
> > > > - CocoApp includes community maps and visualization of critical zones
> > > > - Integration with physical sensors for greater accuracy
> > > > - Specific focus on Antioquian cocoa

> > > - Compared to AgroSmart:
> > > > - Designed for small farmers (not only large-scale crops)
> > > > - Simple and accessible interface
> > > > - Competitive prices for the local market

> > > - Compared to CropIn:
> > > > - Allows both manual and automatic data entry
> > > > - Collaborative community maps
> > > > - Does not require costly satellite analysis


> > - **Short- and Long-Term Objectives:** 

> > > - Short Term (Year 1):
> > > > - Reach 300 active users  
> > > > - Consolidate presence in the Antioquian market  
> > > > - Achieve operational profitability  
> > > > - Validate and refine detection algorithms  

> > > - Long Term (+5 years):
> > > > - Expand to other cocoa-producing regions in Colombia  
> > > > - Reach over 3,000 registered users  
> > > > - Develop additional features (harvest prediction, supply chain management)  
> > > > - Explore international expansion to neighboring countries (Ecuador, Peru)  
> > > > - Establish partnerships with international companies in the cocoa sector  

> ### 1.2 Business Description
> > - **History and Background:**

> > > - History and Background
> > > > - CocoApp emerges as a response to a problem identified during research carried out within the academic framework of the Embedded Systems Research Group (SISE) at Universidad EAFIT. The development team identified that in Colombia, particularly in Antioquia, cocoa diseases (especially Moniliasis) cause significant losses in fruit productivity and quality. It was established that for Integrative Project 2, CocoApp is a great proposal to be developed with Systems Engineering students.

> > > - Problem Context:
> > > > - Colombia is globally recognized for producing fine-flavor cocoa  
> > > > - Antioquia contributes significantly to this reputation  
> > > > - Traditional methods of disease detection are late and inaccurate  
> > > > - Farmers rely on visual criteria, which can cause 30–40% annual losses  
> > > > - Manual determination of ripeness is subjective and inconsistent  

> > > - Key Milestones:
> > > > - 2024-1: Problem identification through field research  
> > > > - 2024-2: Proposal of the (electronic) solution to the problem  
> > > > - 2025-1: Publication of research paper  
> > > > - 2025-2/Sprint 0: Definition of architecture and functional requirements (software)  
> > > > - 2025-2/Sprint 1: Development of MVP with basic functionalities (software)  

> > - **Mission and Vision:**
> > > Mission:  
> > > - To strengthen the cocoa sector in Antioquia through innovative and accessible technological tools that enable farmers to optimize their crops, detect diseases early, and ensure the quality and optimal ripening of cocoa. We transform cocoa production by making it more efficient, sustainable, and profitable, contributing to the well-being of farmers and the economic development of the region.  

> > > Vision:  
> > > - To be the leading platform in technological solutions for cocoa cultivation optimization in Colombia and Latin America by 2029, recognized for significantly contributing to improved productivity, sustainability of the cocoa sector, and the quality of life of thousands of rural producers.  

> > - **Values:**
> > > - Accessibility: We develop technology that is within reach of small and medium-sized producers, with intuitive interfaces and fair prices.  
> > > - Accuracy: We are committed to the precision of our diagnoses and recommendations, constantly validating our algorithms with experts and real data.  
> > > - Sustainability: We promote agricultural practices that protect the environment and are sustainable in the long term.  
> > > - Innovation: We maintain a constant focus on improving and updating our technology to always offer the best solutions.  
> > > - Community: We foster collaboration among producers through shared maps and community alerts.  
> > > - Transparency: We operate with honesty in all our commercial and technical relationships.  

> ### 1.3 Market Analysis
> > - **Market Research:**
> > > Sources Used:
> > > - Data from the National Federation of Cocoa Growers (Fedecacao)  
> > > - Studies from the Ministry of Agriculture of Colombia  
> > > - Research from Universidad EAFIT (Demographic surveys conducted in SISE)  
> > > - Interviews with local producers during project development (Finca Yariguíes)  

> > > Key Findings:
> > > - Market Size:
> > > > - Antioquia has approximately 25,000 cocoa producers  
> > > > - 80% are small producers (less than 5 hectares)  
> > > > - Total cultivated area: ~50,000 hectares in the region  
> > > > - Average annual production: 15,000 tons  
> > > - Identified Problems:
> > > > - 30–40% annual losses due to undetected diseases  
> > > > - Subjectivity in ripeness evaluation causes 25% quality variations  
> > > > - Limited access to specialized technology in 90% of farms  
> > > > - Lack of updated technical information reported by 75% of producers  

> > - **Market Segmentation:**
> > > The market is divided into 3 segments: 

> > > - Primary Segment: Small Technified Producers (60% of the target market)
> > > > - Characteristics: Farms of 1–5 hectares, owners aged 35–55  
> > > > - Needs: Simple tools to improve productivity and quality  
> > > > - Payment capacity: COP $200,000 – $500,000 annually in technology  
> > > > - Behavior: Open to adopting technology if a clear ROI is demonstrated  

> > > - Secondary Segment: Medium Producers (25% of the target market)
> > > > - Characteristics: Farms of 5–20 hectares, semi-industrial operations  
> > > > - Needs: Integrated monitoring and management systems  
> > > > - Payment capacity: COP $1,000,000 – $3,000,000 annually in technology  
> > > > - Behavior: Require technical validation and specialized support  

> > > - Tertiary Segment: Advisors and Cooperatives (15% of the target market)
> > > > - Characteristics: Agronomical engineers, regional cooperatives  
> > > > - Needs: Tools to provide better services to their members  
> > > > - Payment capacity: B2B models with differentiated pricing  
> > > > - Behavior: Influencers in decisions regarding technology adoption 

> > - **Target Customers:**
> > > We identified 2 buyer prototypes or main clients: 

> > > - Primary Buyer Persona: "Don Elías - The Small Technified Producer"
> > > > - Demographics: 45 years old, male, owner of 3 hectares  
> > > > - Income: COP 15–25 million annually (variable depending on harvest)  
> > > > - Location: Rural areas of municipalities such as Urrao, Andes, Jardín  
> > > > - Motivations: Increase productivity, improve quality, reduce losses  
> > > > - Digital behavior: Uses WhatsApp, checks Facebook, attends training sessions  
> > > > - Pain points: Losses due to undetected diseases, difficulty with harvest timing  
> > > > - Objections: Subscription cost, ease of use, reliability of the technology  

> > > - Secondary Buyer Persona: "Sofía Vargas - Consulting Agronomist"
> > > > - Demographics: 32 years old, female, independent consultant  
> > > > - Income: COP 30–50 million annually  
> > > > - Location: Medellín with frequent visits to farms  
> > > > - Motivations: Provide more accurate services, differentiate from competitors  
> > > > - Digital behavior: LinkedIn, scientific journals, professional conferences  
> > > > - Pain points: Inaccurate diagnoses, travel time, constant need for updates  
> > > > - Objections: Additional cost of tools, learning curve, integration with workflows  

> > - **Analysis and Competition:**
> > > Direct Competitors:
> > > - Agrosmart (Brazil – with possible expansion)
> > > > - Strengths: Experience in digital agriculture, mature technology, success stories  
> > > > - Weaknesses: Not specific to cocoa, focus on large-scale crops, high price  
> > > > - Strategy: ROI demonstrations, technical webinars  
> > > > - Market share: ~5% in Colombia  

> > > - Tecnologías Aplicadas S.A.S. (Local)
> > > > - Strengths: Knowledge of the local market, established relationships  
> > > > - Weaknesses: Generic solutions, lower technological capacity  
> > > > - Strategy: Direct relationship with farmers, customization  
> > > > - Market share: ~8% in Antioquia  

> > > Indirect Competitors:
> > > - Drone Service Providers
> > > > - Strengths: Advanced visual technology, mapping capability  
> > > > - Weaknesses: High cost, not specific to cocoa diseases  
> > > > - Market share: ~3% of the agricultural market  

> > > - Traditional Cooperatives
> > > > - Strengths: Established trust, contact network  
> > > > - Weaknesses: Manual methods, technical limitations  
> > > > - Market share: ~40% of producers are members  

> > > Competitive Advantages of CocoApp:
> > > - Specialization: Only solution specifically designed for cocoa  
> > > - Integration: Combines physical sensors with intelligent software  
> > > - Accessibility: Interface designed for small producers  
> > > - Community maps: Unique collaborative functionality in the market  
> > > - Price: Subscription model accessible to the target market  


> ### 1.4 Product or Service
> > - **Product / Service Description:**
> > > CocoApp is a comprehensive web application that combines specialized hardware (capacitive sensors) with intelligent software to provide a complete monitoring and diagnostic solution for cocoa crops.

> > > System Components:
> > > - Hardware - Capacitive Sensors:
> > > > - Device: Sensors developed at EAFIT’s SISE
> > > > - Connectivity: ESP32 microcontroller with Bluetooth and WiFi
> > > > - Function: Measures fruit capacitance to determine internal state
> > > > - Accuracy: Detection in nanofarads (nF) with high precision
> > > > - Power supply: Rechargeable battery with 8 hours of continuous use

> > > - Software - Web Application:
> > > > - User Module:
> > > > > - Registration and authentication via email and password
> > > > > - Password recovery and change
> > > > > - Profile management with crop data
> > > > > - Secure logout

> > > > - Cocoa Analysis Module:
> > > > > - Data capture: Pod state (healthy, ripe, diseased)
> > > > > - Documentation: Optional farmer comments
> > > > > - Visual evidence: Photos encoded in base64
> > > > > - Technical measurement: Automatic values in nanofarads
> > > > > - Geolocation: Automatic location in GeoJSON format
> > > > > - Association: Linked to user, plot, crop, and timestamp

> > > > - Interactive Maps Module:
> > > > > - Base platform: OpenStreetMap for visualization
> > > > > - Representation: Geo-tagged points for each analysis
> > > > > - Interactivity: Pop-up panels with full details
> > > > > - Information displayed: Photo, comment, nF measurement, status, labels

> > > > - Intelligent Alerts Module:
> > > > > - Algorithm: Automatic calculation of thresholds by geographic area
> > > > > - Activation: Alerts generated when critical limits are exceeded
> > > > > - Notification: Push notifications to users in affected areas
> > > > > - Escalation: Different alert levels depending on severity

> > > > - History and Analysis Module:
> > > > > - Query: Interface filterable by multiple criteria
> > > > > - Available filters: Date, plot, pod status, geographic area
> > > > > - Export: Reports in PDF and Excel format
> > > > > - Temporal analysis: Trend graphs and seasonal patterns

> > - **Value Proposition:**
> > > For Small Producers: "CocoApp allows you to detect cocoa diseases 15 days before they become visible, increasing your production by up to 30% and reducing losses due to incorrect harvest timing."

> > > Key Benefits:
> > > - Automated Early Detection:
> > > > - Identifies Moniliasis up to 2 weeks earlier than visual methods
> > > > - Reduces disease-related losses from 30% to 8%
> > > > - Algorithms specifically trained with Antioquian cocoa

> > > - Harvest Timing Optimization:
> > > > - Determines the exact point of optimal ripeness
> > > > - Improves bean quality by 25%
> > > > - Increases selling prices due to better quality

> > > - Community Intelligence:
> > > > - Shared maps show regional patterns
> > > > - Early alerts for the entire community
> > > > - Collective learning on best practices

> > > - Ease of Use:
> > > > - Interface designed for farmers with minimal digital experience
> > > > - Only requires a smartphone and sensor
> > > > - Technical support in Colombian Spanish

> > > - Economic Accessibility:
> > > > - 70% cheaper than hiring a monthly agronomist
> > > > - Flexible subscription model depending on farm size

> > - **Product Life Cycle:**
> > > - Phase 1: Introduction (Months 1-12) Objective: Market validation and early adopters Strategies:
> > > > - Pilot program with 50 selected farms
> > > > - 3-month free trials to validate effectiveness
> > > > - Intensive feedback collection for improvements
> > > > - Development of documented success stories Key metrics: 500 registered users, 95% satisfaction, technical validation

> > > - Phase 2: Growth (Months 13-36) Objective: Scaling and market penetration Strategies:
> > > > - Aggressive digital marketing in rural social networks
> > > > - Partnerships with cooperatives and associations
> > > > - Referral program with incentives
> > > > - Expansion to neighboring municipalities Key metrics: 2,500 active users, 20% market share in pilot areas

> > > - Phase 3: Maturity (Years 4-7) Objective: Market dominance and diversification Strategies:
> > > > - Development of premium features
> > > > - Integration with other agricultural systems
> > > > - Specialized consulting services
> > > > - Expansion to other crops (coffee, avocado) Key metrics: 8,000 users, leadership in Antioquia, national expansion

> > > - Phase 4: Evolution (Years 8+) Objective: Continuous innovation and international expansion Strategies:
> > > > - Emerging technologies (IoT, advanced AI)
> > > > - International markets (Ecuador, Peru, Venezuela)
> > > > - Comprehensive digital agriculture platform
> > > > - Financial services for farmers

> ### 1.5 Implementation
> > - **Key Milestones:**
> > > - Technical Milestones:
> > > > - Month 2: Fully functional and tested MVP
> > > > - Month 4: Technical validation by external experts
> > > > - Month 6: Detection accuracy >90% in pilot tests
> > > > - Month 12: Consistent response time <2 seconds
> > > > - Month 18: Full integration with third-party systems

> > > - Commercial Milestones:
> > > > - Month 6: 50 active pilot users
> > > > - Month 9: 200 paying subscribers
> > > > - Month 12: 500 active users, operational break-even
> > > > - Month 15: 1,000 users, sustainable profitability
> > > > - Month 18: 2,000 users, regional leadership

> > > - Quality Milestones:
> > > > - Month 3: User satisfaction >85%
> > > > - Month 6: NPS (Net Promoter Score) >50
> > > > - Month 12: Retention rate >80%
> > > > - Month 18: Satisfaction >95%, NPS >70

> > - **Required Resources:**
> > > - Human Resources: 
> > > > - Initial Team (5 people):
> > > > > - CEO/Product Manager: General management, strategy, stakeholder relations
> > > > > - CTO/Lead Developer: Technical architecture, backend development, sensor integration
> > > > > - Frontend Developer: Interface development, user experience, testing
> > > > > - Agronomy Specialist: Technical validation, user support, content development

> > > > - Expansion Month 6 (+2 people):
> > > > > - Digital Marketing Specialist: Campaigns, social media, lead generation
> > > > > - Customer Success Manager: Technical support, training, customer retention

> > > > - Expansion Month 12 (+3 people):
> > > > > - Sales Representative: Direct sales, business partnerships
> > > > > - Data Analyst: Usage analysis, algorithm optimization, reporting
> > > > > - QA Tester: Quality assurance, systematic testing

> > > - Technological Resources:
> > > > - Cloud Infrastructure (Months 1-18):
> > > > > - Hosting: AWS/Google Cloud 
> > > > > - Database: Firebase/Supabase 
> > > > > - Mapping services: OpenStreetMap 

> > > > - Hardware and Development:
> > > > > - Capacitive sensors: $50 USD/unit 
> > > > > - Development equipment: Laptops, testing devices 
> > > > > - Software tools: Licenses, IDE, services 

> > > Resource Justification: Each resource is sized to support the projected growth while maintaining high service quality. Investment in specialized technical talent is critical to differentiate us from competitors, while investment in marketing is necessary to overcome technological adoption barriers in the traditional agricultural sector.


### 2. Code Development
> ### 2.1 Sprint 1 Development
> > **Functional compliance:**
> > > Architecture: Client-Server with modular components
> > > - Frontend (Client):
> > > > - Technology: React Native
> > > > - State: Context API for global management
> > > > - Navigation: React Navigation v6
> > > > - Components: Modular and reusable
> > > > - Styles: Native StyleSheet

> > > - Backend (Server):
> > > > - Database: Firebase Firestore
> > > > - Authentication: Firebase Auth
> > > > - Storage: Firebase Storage (for future images)
> > > > - Hosting: Firebase Hosting

> > **Technical development management:**

> > > - Version Control:
> > > > - Repository: GitHub with clear organizational structure
> > > > - Branching Strategy: GitHub Flow implemented
> > > > - main: Main branch with production code
> > > > - /Other branches: Development branch with latest features

> > Commits and Documentation:
> > - Descriptive commit messages following convention: type(scope): description
> > - Technical documentation updated in each sprint
> > - Pull requests with mandatory review before merge
> > - Version tags for each release

> > Finally, we recall that we had set the following goal for the sprint: Have the functional flow to view data analysis with notifications if there are alerts. 

> > To demonstrate the work done, we've provided some examples of the progress, and in the Backlog, you'll be able to see the HUs that were completely closed and those that are still in progress. 
> > > <img width="624" height="532" alt="image" src="https://github.com/user-attachments/assets/86da5e0e-e86b-4263-b99a-ef3f07078847" />
> > > <img width="722" height="519" alt="image" src="https://github.com/user-attachments/assets/cd3d468f-9fb2-4a29-88fd-54181a2eb78c" />
> > > <img width="1067" height="485" alt="image" src="https://github.com/user-attachments/assets/0f682655-a550-4780-a1ff-6c2b0c5bf70b" />

### 3. Functional Test Case Design
> ### 3.1 Test cases:
> > *Approach:* Functional testing based on user story acceptance criteria, following the Behavior Driven Development (BDD) methodology.
> > Test Case Structure:
> > - Given or Since or As a [initial situation]
> > - When or Upon [action executed]
> > - Then or Therefore [expected result]

> > For this purpose, the following user stories were tested:
> > - UH01: Map
> > - UH04: Check Critical Areas
> > - UH05: Send Notifications
> > - UH06: Process GeoJSON

> ### 3.2 Test execution and errors:

> > *T-001: View the map with the segmented areas of the farm: UH01*
> > > Test Case CP-001.1: Map Display
> > > > - Since I am a farmer, I want to see my farm segmented.
> > > > - When I log in to the app, I want to see the map section.
> > > > - Then the system should allow me to select my farm and show it segmented by its areas.
> > > > > - Execution Result: PASSED
> > > > > - Observations: Works correctly on web devices.

> > > Test Case CP-001.2: Real Map Display
> > > > - As a farmer, I want to see my actual farm segmented.
> > > > - When I log in to the app, I want to see the map section.
> > > > - Therefore, the system should allow me to select my farm on an actual map and display it segmented by area.
> > > > > - Execution Result: PASSED
> > > > > - Observations: Works correctly on web devices.

> > > Test Case CP-001.3: Cocoa Real Map Display
> > > > - As a farmer, I want to see my actual farm segmented with cocoa trees in each area.
> > > > - When I log in to the app, I want to see the map section.
> > > > - Therefore, the system should allow me to select my farm on a real map, display it segmented by area, and show me the cocoa trees in the area.
> > > > > - Execution result: PASSED
> > > > > - Observations: Works correctly on web devices.

> > *T-002: Check critical zones on the map to generate alerts: UH04*
> > > Test Case CP-002.1: Critical Zone
> > > > - As a system, I want to check a critical zone.
> > > > - When reading the fruit data, I need to verify if one crosses the threshold.
> > > > - Then, I need to associate the field/crop and the alert status.
> > > > > - Execution result: PASSED

> > > Test Case CP-002.2: Alert Generation
> > > > - As a system, I want to generate an alert if a zone crosses the threshold.
> > > > - When reading the data associated with the field, I check the alert status.
> > > > - Then, I need to send an alert to see the status of the critical zone.
> > > > > - Execution result: PASSED
> > > > > -  Notes: Works correctly on web devices.

> > *T-003: Send push notification if there is an alert: UH05*
> > > Test Case CP-003.1: Receive alert
> > > > - As a system, I want to receive an alert from a critical area.
> > > > - Upon receiving the alert, check if the threshold was exceeded.
> > > > - Then, I need to associate the field/crop with the alert status so I can send it.
> > > > > - Execution result: PASSED

> > > Test Case CP-003.2: Send notification
> > > > - As a system, I want to send a notification if a zone exceeds the threshold.
> > > > - Upon receiving the alert status, I generate the notification.
> > > > - Then, I send the push notification to the user so they can see the status of the critical area. 
> > > > > - Execution result: PASSED
> > > > > - Notes: Works correctly on web devices.

> > *T-004: GeoJSON Reading: UH06*
> > > Test Case CP-004.1: Read File
> > > > - As a system, I want to process GeoJSON files
> > > > - Upon receiving the file, I must process the data
> > > > - Then, I must associate the described map type and process the coordinates
> > > > > - Execution Result: PASSED

> > > Test Case CP-004.2: Generate Points
> > > > - As a system, I want to generate points on the map
> > > > - Upon receiving the processed data and coordinates
> > > > - Then, I place the points on the map
> > > > > - Execution Result: PASSED

> > > Test Case CP-004.3: Generate Map
> > > > - As a system, I want to generate a map with the points
> > > > - Upon receiving the points, I associate them with the corresponding map type
> > > > - Then, I generate the map with the points and display it to the user.
> > > > > - Execution result: PASSED
> > > > > - Notes: Works correctly on web devices.

> ### 3.3 Connection HU-CP-Errors:
> > Traceability Matrix:
> > > <img width="734" height="109" alt="image" src="https://github.com/user-attachments/assets/c9bf4c80-ffbe-4590-b466-7056d782977e" />

> > Quality Analysis:
> > > - Core Features (Map): 100% functional
> > > - Main Features (Analysis): 100% functional
> > > - Secondary Features (Visualization): 100% functional
> > - *Overall Quality of Sprint 1: 100% satisfactory*
 
### 4. Software Quality Checklist 
> ### 4.1 Naming Standards
> > Adopted Standard: JavaScript Standard Style + React Native Best Practices  
> > - Justification: We selected JavaScript Standard Style because it is widely adopted by the React Native development community, requires no additional configuration, and is backed by companies such as GitHub, MongoDB, and Zendesk. For React Native specifically, we follow the conventions established in Facebook’s official documentation.

> > - References:
> > > - [JavaScript Standard Style](https://standardjs.com/)
> > > - [React Native Style Guide](https://github.com/facebook/react-native)
> > > - [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript) (complementary reference)

> > - Implemented Conventions:
> > > - File Names:
> > > > - React Components: PascalCase (e.g., AnalysisForm.js, UserProfile.js)
> > > > - Services and utilities: camelCase (e.g., authService.js, geoLocation.js)
> > > > - Constants: UPPER_SNAKE_CASE (e.g., API_ENDPOINTS.js)
> > > > - Folders: kebab-case (e.g., user-management/, analysis-module/)

> > > - Variable and Function Names:
> > > > - Variables: camelCase (e.g., userName, analysisData)
> > > > - Functions: camelCase with descriptive verbs (e.g., getUserData(), validateAnalysis())
> > > > - Constants: UPPER_SNAKE_CASE (e.g., MAX_UPLOAD_SIZE, DEFAULT_LOCATION)
> > > > - React Components: PascalCase (e.g., <AnalysisForm />, <MapView />)

> > > - CSS/Style Names:
> > > > - Style classes: camelCase (e.g., container, primaryButton)
> > > > - IDs: camelCase (e.g., mainContent, navigationBar)

> > > - Database (Firebase):
> > > > - Collections: snake_case (e.g., user_profiles, cacao_analysis)
> > > > - Document fields: camelCase (e.g., createdAt, userId)


> ### 4.2 Static Code Analysis
> > Implemented Tools:
> > - ESLint - Main Static Analysis
> > > - Version: ESLint 8.0+
> > > - Configuration: Standard with specific rules for React Native
> > > - Integration: Pre-commit hooks + CI/CD pipeline

> > - Prettier - Automatic Code Formatter
> > > - Version: Prettier 2.8+
> > > - Integration: Auto-format on save + pre-commit hooks
> > > - Configuration: Compatible with ESLint to avoid conflicts

> > - React Native Specific - Metro
> > > - Integration: Bundle size analysis and optimization
> > > - Configuration: Detection of unused imports and tree-shaking

> > Selection Justification:
> > - ESLint: Industry standard, extensible, broad rule support
> > - Prettier: Eliminates debates about formatting, saves time in code reviews
> > - Integration: Full automation reduces human errors


> ### 4.3 Implemented Extras
> > Branching Strategy - GitHub Flow
> > - Implemented Strategy: GitHub Flow (simplified)
> > > - Main branch: main (production code)
> > > - Feature branches: feature/feature-name
> > > - Bugfix branches: bugfix/error-name
> > > - Hotfix branches: hotfix/urgent-fix

> > - Workflow:
> > > - Create branch from main: git checkout -b feature/user-authentication
> > > - Develop functionality with descriptive commits
> > > - Push branch and create Pull Request
> > > - Mandatory code review by at least 1 developer
> > > - Tests
> > > - Merge into main only with approval
> > > - Automatic deploy from main

> > - Planned Improvements for Sprint 2:
> > > - Implement SonarQube for deeper code analysis
> > > - Add automated security tests
> > > - Integrate performance analysis
> > > - Implement conventional commits for better traceability


### 5. Evidence of Ceremonies 
> ### 5.1 Sprint Planning
> > Weekly meeting summary: 
> > - Meeting 1: 
> > > - Establish Sprint Goal: "Implement basic authentication and analysis registration features"
> > > - Select user stories from the Product Backlog
> > > - Estimate complexity using Planning Poker
> > > - Assign responsibilities per story

> > - Meeting 2: 
> > > - Implementation of screen navigation
> > > - GeoJSON configuration
> > > - Basic Analysis Visualization

> > - Meeting 3: 
> > > - Setup of code quality tools
> > > - Interactive Map with Analysis Points
> > > - Basic Alerts System

> > - Meeting 4: 
> > > - Validation of acceptance criteria
> > > - Preliminary estimates completed


> ### 5.2 Evidence
> > We attach some images as evidence of the work carried out: 
> > > - <img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a9f49bb5-d425-4f25-81f3-8e7ff7349024" />
> > > - <img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/d64e4b1d-e8a7-4af6-9d48-41a92553bef8" />
> > > - <img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/90bcccd8-91c8-4999-a753-8b8a04d18ac8" />

> ### 5.3 Updated Backlog
> > We attach the updated backlog (so far):  
> > - <img width="872" height="546" alt="image" src="https://github.com/user-attachments/assets/386a5bef-9d18-41bb-9369-aa8b615954dc" />

> ### 5.4 Presentation
> > The presentation of Sprint 1 was held in class on September 10, 2025. We used the following slide deck: _https://www.canva.com/design/DAGu3OVkqWU/tbxqAmvHQXSFzLXdTOSS6w/edit?utm_content=DAGu3OVkqWU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton_




