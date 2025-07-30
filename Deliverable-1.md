# Project Documentation
## 1. Introduction
> ### 1.1 Purpose
> > The purpose of this document is to define the requirements for the "Scanner CV" project, a mobile application developed with Flutter and Dart that allows scanning résumés and extracting relevant information using artificial intelligence (AI) and optical character recognition (OCR).
> ### 1.2 Scope
> > "Scanner CV" will facilitate the process of analyzing and organizing résumés for recruiters and candidates by allowing:
> > * Scanning physical and digital documents.
> > * Extracting key information with AI.
> > * Recognizing synonyms to categorize skills and experience.
> > * Identifying the candidate's image with AI.
> > * Exporting the information in structured formats.
> ### 1.3 Product overview
> > #### 1.3.1 Product perspective
> > "Scanner CV" is a standalone application designed to run on Android devices. It will integrate with cloud services for storage and advanced analysis.
> > #### 1.3.2 Product functions
> > * Scanning paper and digital résumés.
> > * Extracting relevant information using AI.
> > * Automatic classification of work experience and skills.
> > * Image analysis to associate with the candidate's profile.
> > * Exporting data in JSON, CSV, and PDF formats.
> > #### 1.3.3 User characteristics
> > The main users will be:
> > * Recruiters looking to automate candidate evaluation.
> > * Professionals who want to digitize and enhance their CV.
> > * Companies requiring quick profile storage and retrieval.
> > #### 1.3.4 Limitations
> > * OCR performance may be affected by the quality of the scanned document.
> > * Currently only compatible with Android.
> ### 1.4 Definitions
> > * OCR (Optical Character Recognition): Technology for recognizing text in images.
> > * AI (Artificial Intelligence): Algorithms that enable advanced data analysis.
> > * Flutter: A framework for mobile application development.
> > * Dart: Programming language used in Flutter.
## 2. References
> * Official Flutter documentation: [https://flutter.dev/](https://flutter.dev/)
> * Official Dart documentation: [https://dart.dev/](https://dart.dev/)
## 3. Specific requirements
> ### 3.1 External interfaces
> > * Device camera and gallery for capturing résumés.
> > * OCR API.
> > * Firebase or similar storage service.
> ### 3.2 Functions
> > Image capture or file selection.  
> > Text processing and extraction.  
> > Information analysis and organization.  
> > Data export and saving.
> ### 3.3 Usability Requirements
> > Intuitive and user-friendly interface.  
> > Fast response time.  
> > Integration with other apps (such as document managers).
> ### 3.4 Performance requirements
> > OCR with a minimum accuracy of 90%.  
> > CV processing in under 10 seconds.  
> > Support for documents up to 5 MB.
> ### 3.5 Logical database requirements
> > Storage of processed profiles.  
> > Data indexing for fast search.
> ### 3.6 Design constraints
> > Use of Flutter and Dart for compatibility.  
> > External APIs limited to Google Cloud Vision and Firebase.  
> > Data transmission and storage security.