# UIP-16

# UIP-16 – Project Repository

This repository contains the full project files, documentation, and implementation code for the **UIP-16** project.  
It includes all resources such as task details, project data, status tracking, and updates that are part of the development workflow.

---

## 📌 Project Overview

The **UIP-16** repository is designed to store and manage:

- **Task Details**
- **Project Information**
- **Work Status Tracking**
- **Assignments and Progress (Percent Completed)**
- **Project Keys / Metadata**
- **Last Updated Information**
- **Description of Each Project / Task**

The repository acts as a centralized storage system to track project progress and maintain all version-controlled files.

---

## 📁 Repository Contents

### **1. Task Information**
- `TaskID`
- `Title`
- `Assignee`
- `Percent Completed`
- `Status`

### **2. Project Metadata**
- `ProjectName`
- `ProjectKey`
- `Description`
- `LastUpdate`
- `Created By`

### **3. Stored Files**
- JSON / text files containing structured project data  
- Progress tracking files  
- Configuration data

---

## 🚀 Features

- Centralized project data storage  
- Easy retrieval of all repo files using GitHub API  
- Can be integrated with:
  - **OpenAI API** for summaries  
  - **Dashboards**  
  - **Automation tools**  
  - **Workload trackers**

---

## 🧠 How to Fetch This Repo’s Data (Example)

If you want to fetch all files from this repo using **Python + GitHub API**, use this:

```python
import requests

user = "KALAIVANIMAHALATCHOUMY"
repo = "UIP-16"

url = f"https://api.github.com/repos/{user}/{repo}/contents"

response = requests.get(url)
files = response.json()

for f in files:
    print(f["name"], f["download_url"])
