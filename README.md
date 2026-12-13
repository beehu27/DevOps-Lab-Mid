# DevOps Lab Mid - Assignment Submission Portal

## 1. Project Description

This project is an Assignment Submission Portal developed for the DevOps Lab Mid assignment.

Students can submit the following information through the Flask web application:

- Student Name
- Registration Number
- Assignment Title
- Submission URL

The application validates the submitted information, saves valid submissions, and displays saved records.

## 2. Installation

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment (Windows)

```powershell
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Run Application

Start the Flask application:

```bash
python app/main.py
```

Open the application in your browser:

http://127.0.0.1:5000

## 4. Run Automated Tests

Execute the tests using pytest:

```bash
pytest
```

The project includes three automated tests:

- Valid submission is saved and displayed.
- Missing registration number is rejected.
- Invalid submission URL is rejected.

## 5. Project Structure

```text
DevOps-Lab-Mid/
│
├── app/
│   ├── main.py
│   ├── submissions.json
│   └── templates/
│       └── index.html
│
├── tests/
│   ├── conftest.py
│   └── test_submission.py
│
├── receiver/
│   └── receiver.py
│
├── scripts/
│   ├── create_report.py
│   └── send_email.py
│
├── reports/
│   ├── pytest-report.json
│   └── testreport.json
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── Jenkinsfile
├── Dockerfile.agent
├── requirements.txt
└── README.md
```

## 6. Local Report Receiver

The local report receiver accepts test reports sent by the Jenkins pipeline.

Start the receiver:

```bash
python receiver/receiver.py
```

Receiver endpoint:

http://localhost:5001/report

## 7. Jenkins CI/CD Pipeline

This project uses Jenkins for Continuous Integration (CI) and automated testing.

### 7.1 Controller and Agent Architecture

- Jenkins Controller manages jobs, build scheduling, and build history.
- Jenkins Agent executes pipeline stages and automated tests.
- Controller and Agent run in separate Docker containers.
- The Controller uses zero built-in executors.
- The Agent uses a separate workspace with persistent storage.
- Docker CPU and memory limits are configured for both containers.

### 7.2 Pipeline Stages

The Jenkins pipeline contains the following stages:

1. **Checkout:** Retrieves the latest project code from GitHub.
2. **Environment Check:** Displays job name, build number, agent name, Python version, and Git version.
3. **Install Dependencies:** Installs required Python packages.
4. **Test:** Executes automated pytest test cases.
5. **Generate Report:** Creates a JSON report containing actual test results.
6. **Archive Artifacts:** Stores JSON reports as Jenkins build artifacts.
7. **Send Report:** Sends the generated report to the local report receiver.

### 7.3 Automatic Build Trigger

Jenkins uses Poll SCM to check the GitHub repository approximately every two minutes.

When new code changes are detected, Jenkins automatically starts the pipeline.

### 7.4 Test Reports

The pipeline generates two JSON reports:

- `reports/pytest-report.json` — Contains detailed pytest execution results.
- `reports/testreport.json` — Contains repository information, branch, commit SHA, Jenkins build ID, test results, and overall status.

Reports are archived as Jenkins build artifacts and sent to the local report receiver.

### 7.5 Failure Handling

If any automated test fails:

- Jenkins marks the build as FAILED.
- The pipeline continues to generate the test report.
- The report is archived.
- The report is sent to the local receiver.

After fixing the code, a new successful build can be generated.

## 8. Docker Controller-Agent Demonstration

The assignment demonstrates:

- Separate Jenkins Controller and Agent containers.
- Agent connection with the Controller.
- Pipeline execution on the Agent.
- Build queuing when the Agent is stopped.
- Execution of the queued build after restarting the Agent.
- CPU and memory monitoring using Docker statistics.

## 9. GitHub Repository

GitHub Repository:

https://github.com/beehu27/DevOps-Lab-Mid

## 10. Conclusion

This project demonstrates an automated DevOps workflow using Flask, Python, pytest, Jenkins, Docker, and GitHub.

The Jenkins Controller manages pipeline execution while the Agent performs automated testing. JSON reports are generated, archived, and delivered to a local report receiver. Automatic triggering and failure handling help ensure that code changes are tested reliably.