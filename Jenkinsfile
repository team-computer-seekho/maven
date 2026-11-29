pipeline {
    agent {
        label 'linux'
    }

    stages {
        stage('Git Clone') {
            steps {
                checkout scm
                echo 'Source code downloaded successfully'
            }
        }

        stage('Compile') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Publish Reports') {
            steps {
                junit 'target/surefire-reports/*.xml'
            }
        }
    }

    post {
        success {
            echo 'Build completed successfully!'
        }
        failure {
            echo 'Build failed. Check console output.'
        }
    }
}


// pipeline {
//     agent any

//     tools {
//         // maven 'MAVEN_HOME'
//         maven 'MAVEN_HOME' // Make sure this matches your Jenkins global tool config
//     }

//     stages {
//         stage('Welcome Stage') {
//             steps {
//                 echo "Welcome to Pipeline"
//             }
//         }

//         stage('Maven Build') {
//             steps {
//                 bat 'mvn install'
//                 bat 'mvn clean install' // Includes test by default
//             }
//         }

//         stage('Run Tests') {
//             steps {
//                 echo "Running Unit Tests"
//                 // Optional: You can explicitly run 'mvn test' here
//                 bat 'mvn test'
//             }
//         }

//         stage('Publish Test Results') {
//             steps {
//                 junit 'target/surefire-reports/*.xml' // Standard JUnit report location for Maven
//             }
//         }

//         stage('Build Successs') {
//             steps {
//                 echo "Build Successful"
//             }
//         }
//     }
// }

// pipeline {
//     agent any
//
//     stages {
//
//         stage('Build') {
//             steps {
//                 echo "Building Maven Project"
//                 sh 'mvn clean package'
//             }
//         }
//
//         stage('Deploy to Dev') {
//             when {
//                 branch 'b1'
//             }
//             steps {
//                 echo "Deploying to Dev Environment"
//             }
//         }
//
//         stage('Deploy to Production') {
//             when {
//                 branch 'master'
//             }
//             steps {
//                 echo "Deploying to Production Environment"
//             }
//         }
//
//     }
// }
