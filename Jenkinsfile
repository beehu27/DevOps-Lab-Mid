
pipeline {
    agent {
        label 'fa23-bai-016-linux'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job Name: $JOB_NAME"
                    echo "Build Number: $BUILD_NUMBER"
                    echo "Agent Name: $NODE_NAME"
                    python3 --version
                    git --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    mkdir -p reports
                    set +e
                    .venv/bin/pytest --json-report \
                        --json-report-file=reports/pytest-report.json
                    TEST_EXIT=$?
                    set -e
                    echo "$TEST_EXIT" > test_exit_code.txt
                '''
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    .venv/bin/python scripts/create_report.py
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'reports/*.json',
                                 allowEmptyArchive: false
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    .venv/bin/python -c "
import json
import requests

with open('reports/testreport.json', 'r') as f:
    report = json.load(f)

response = requests.post(
    'http://host.docker.internal:5001/report',
    json=report
)

print(response.status_code)
print(response.text)
response.raise_for_status()
"
                '''
            }
        }
    }

    post {
        always {
            script {
                if (fileExists('test_exit_code.txt')) {
                    def testExit = readFile('test_exit_code.txt').trim()

                    if (testExit != '0') {
                        currentBuild.result = 'FAILURE'
                    }
                }
            }
        }
    }
}
