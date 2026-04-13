pipeline {
    agent any

    environment {
        CONTAINER_ID = ""
        SUM_PY_PATH = "/app/sum.py"
        DIR_PATH = "."
        TEST_FILE_PATH = "test_variables.txt"
    }

    stages {

        stage('Build') {
            steps {
                bat 'docker build -t sum-image .'
            }
        }

        stage('Run') {
            steps {
                script {
                    def output = bat(script: 'docker run -dit sum-image', returnStdout: true)
                    def lines = output.split('\n')
                    CONTAINER_ID = lines[-1].trim()
                    echo "Container ID: ${CONTAINER_ID}"
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    def testLines = readFile(TEST_FILE_PATH).split('\n')

                    for (line in testLines) {
                        if (line.trim() == "") continue

                        def vars = line.split(' ')
                        def arg1 = vars[0]
                        def arg2 = vars[1]
                        def expectedSum = vars[2].toFloat()

                        def output = bat(
                            script: "docker exec ${CONTAINER_ID} python /app/sum.py ${arg1} ${arg2}",
                            returnStdout: true
                        )

                        def result = output.split('\n')[-1].trim().toFloat()

                        if (result == expectedSum) {
                            echo "TEST PASSED: ${arg1} + ${arg2}"
                        } else {
                            error "TEST FAILED: ${arg1} + ${arg2}"
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            bat "docker stop ${CONTAINER_ID}"
            bat "docker rm ${CONTAINER_ID}"
        }
    }
}