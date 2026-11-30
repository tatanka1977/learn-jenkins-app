pipeline {
    agent any

    stages {
        stage('Build') {
            steps {

                cleanWs()
                echo 'Building laptop'
                sh '''
                   mkdir -p build
                   touch build/computer.txt
                   echo "Mainboard" >> build/computer.txt
                   cat build/computer.txt
                   echo "Display" >> build/computer.txt
                   cat build/computer.txt
                   echo "keyboard" >> build/computer.txt
                   cat build/computer.txt
                '''
            }
        }
        stage('Test'){
            steps{
                echo 'Testing laptop'
                sh 'test -f build/computer.txt'
            }
        }
    }
    
    post{
        success{
            archiveArtifacts artifacts: "build/**"
        }

    }
}
