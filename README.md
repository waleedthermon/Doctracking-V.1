# DocTrack

DocTrack is a Flask-based project document management tool.

## Features

### Main Dashboard
- Project list table with sortable and filterable headers:
  - Project Number
  - Project Description
  - Office Location (USSM, CACA, CAED, MXAL, CNSH, DEBE, FRIV, GBTY, INMU, JPYO, KRSE, NLPI)
  - Project Manager Email
  - Lead Email
- Icons:
  - ➕ New Project
  - 📂 Open Project
  - ✏️ Edit Project
  - ❌ Close Project
  - ➖ Delete Project

### Project Dashboard
- Team Members Table:
  - Columns: Email, Role (Project Manager, Lead, Checker, Designer, Drafter)
  - Add/Delete members
  - Reassign tasks to Lead when a member is deleted

- Progress Table:
  - Columns: Pipe ISO No, Rev No., Received on, Status, Circuit No., HT ISO No., Customer Doc No, Checker, Designer, Drafter, Other Documents
  - Icons: ➕ Add Pipe ISO, ✏️ Edit, ➖ Delete, ⬇️ Import
  - Highlights same Pipe ISO No with different revisions in red

- Other Documents Table:
  - Columns: Document No., Doc Type, Rev No., Received on
  - Icons: ➕ Add, ✏️ Edit, ➖ Delete, ⬇️ Import

- New Design Button:
  - Opens form with HT ISO No, Circuit No, optional Customer Doc No
  - Multi-select dropdown for documents
  - Updates selected Pipe ISOs with new design info

## Setup Instructions

1. Install dependencies:
   pip install flask

2. Run the application:
   python app.py

3. Open your browser and go to:
   http://127.0.0.1:5000/