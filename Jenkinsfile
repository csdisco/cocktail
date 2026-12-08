@Library('jenkins-library@master') _

def unitTestStatus = "1"

pipeline {
  agent {
    node {
      label "linux && node22"
    }
  }

  options {
    timestamps()
  }

  environment {
    ARTIFACTORY_API_TOKEN = credentials('ARTIFACTORY_API_TOKEN')
    YARN_CACHE_FOLDER = "${WORKSPACE}/node_modules/.disco-yarn-cache"
  }

  stages {
    stage("Pull latest from GitHub") {
      steps {
        cleanWs()
        checkout scm
      }
    }

    stage("Install dependencies") {
      steps {
        sh "yarn install --frozen-lockfile"
      }
    }

    stage("Test") {
      steps {
        script {
          unitTestStatus = sh(script: 'yarn test', returnStatus: true)
          echo "Unit test exit status: ${unitTestStatus}"
        }
      }
    }

    stage('Reporting Unit test status to github') {
      agent {
        label 'linux && docker'
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'artifactory_ro',
            usernameVariable: 'ARTIFACTORY_USER_NAME',
            passwordVariable: 'ARTIFACTORY_API_TOKEN')]) {
          script {
            if (unitTestStatus == 0) {
              echo "Unit tests passed."
              sendFeatureTestResults(
                testResultStatus: "PASSED"
              )
            } else {
              echo "Unit tests failed. Posting results to GitHub PR."
              sendFeatureTestResults(
                testResultStatus: "FAILED"
              )
            }
          }
        }
      }
    }

    stage('Fail the build on a test failure') {
      steps {
        script {
          if (unitTestStatus != 0) {
            error("Unit tests failed. See the Test stage log.")
          }
        }
      }
    }

    stage('Validate Jira Ticket in PR Title') {
      steps {
        script {
          echo "Validate Jira Ticket in PR Title"
          validateGitHubPR()
        }
      }
    }
  }
}
