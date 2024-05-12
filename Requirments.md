## Functional Requirements
### **1. Mikve Search:**
- The system must allow clients to search for Mikves using address or location data.
- The system must support filtering Mikves based on various criteria:
	1. Accessibility options (e.g., wheelchair accessible, parking available)
	2. Sanitation status (e.g., excellent, good, fair, poor)
	3. Immersion without an attendant (e.g., available, not available)
- The system must display search results on a map and in a scrollable list, sorted by proximity.
- The system must handle scenarios where no Mikves match the search criteria or the location is invalid.

### **2. Show Mikve Details:**
- The system must display detailed information for a selected Mikve: name, phone number (if available), address, parking, accessibility features, hygiene etc.
- The system must provide an option for clients to navigate to the Mikve via google maps.

### **3. Login:**
- The system must allow the Admin to log in using a single admin account.
- The system must validate the Admin's credentials against the database.

### **4. Download Data:**
- The system must allow the Admin to export Mikve data into an Excel file.

### **5. Edit Mikve:**
- The system must allow the Admin to edit details of an existing Mikve.
- The system must validate the input data during the Mikve editing process.

### **6. Add Mikve:**
- The system must provide a button for the Admin to add a new Mikve.
- The system must validate the new Mikve data. The system will check that the desired content appears in each column.

### **7. Delete Mikve:**
- The system must enable the Admin to delete a Mikve.
- The system must confirm the deletion process with the Admin.

### **8. Sanitation Status Update:**
- The system must allow the Admin to upload a file containing sanitation data for multiple Mikves.
- The system must validate the uploaded file to ensure it is in a supported format and contains valid data.
- The system must calculate a sanitation status for each Mikve using its own algorithm.
- The system must update the Database with the calculated sanitation status for each Mikve.
- The system must provide a message to the Admin on the status update, if successful or not.

### **9. Admin Mikve Search:**
- The system must allow the Admin to search for a specific Mikve using search criteria for example, city, name, street, id etc .
- The system must display the search results to the Admin, including details of each Mikve that matches the criteria.
- The system displays an error when no Mikve matches the search criteria.

## Non-Functional Requirements
### **1. Usability:**
- The interface must be intuitive, requiring no more than five clicks to show a list of mikves . 
- The system should provide contextual error messages that are specific to the action being performed, suggesting clear next steps for resolution.

### **2. Performance:**
- The system should display search results within 3 seconds of the user submitting the search query. 

### **3. Accessibility:**
- The website or application must ensure accessibility for users with disabilities, including text enlargement and color mode changes 

### **4. Usability:**
- The file upload and sanitation status update process must be user-friendly the admin should be able to drag a file and or upload manually by selecting from the files. 
- The search and management options in the Admin interface should be clearly labeled by using text-box and appropriate buttons.
- Error messages during file upload will be displayed with a red explanation mark and provide guidance on how to correct issues .

### **5. Performance:**
- The system should process file uploads and sanitation status updates efficiently, returning results within a maximum of 10 seconds.
- Admin Mikve searches should return results within 2 seconds.

### **6. Security:**
- The Admin interface for searching, updating, and deleting Mikves should be secure and protect against unauthorized access, by logging in before doing the action.
