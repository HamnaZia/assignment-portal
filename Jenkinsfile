pipeline {
    agent any

    triggers { githubPush() }

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        IMAGE       = 'assignment-portal-fa23-bse-018'
        IMAGE_TAG   = "${env.BUILD_NUMBER}"
        TEST_DOCKER  = "portal-test-docker-${env.BUILD_NUMBER}"
        TEST_COMPOSE = "portal-test-compose-${env.BUILD_NUMBER}"
    }

    stages {
        stage('Docker Info') {
            steps {
                sh 'docker version'
                sh 'docker compose version'
            }
        }

        stage('Build') {
            steps {
                sh 'rm -rf reports && mkdir reports'
                sh 'docker build -t $IMAGE:$IMAGE_TAG .'
            }
        }

        stage('Test with Docker') {
            steps {
                sh 'docker run --name $TEST_DOCKER $IMAGE:$IMAGE_TAG python -m pytest -v -p no:cacheprovider --junitxml=/tmp/report.xml -o junit_suite_name=docker-run'
            }
            post {
                always {
                    sh 'docker cp $TEST_DOCKER:/tmp/report.xml reports/docker.xml || true'
                }
            }
        }

        stage('Test with Compose') {
            steps {
                sh 'docker compose run --name $TEST_COMPOSE test python -m pytest -v -p no:cacheprovider --junitxml=/tmp/report.xml -o junit_suite_name=compose-run'
            }
            post {
                always {
                    sh 'docker cp $TEST_COMPOSE:/tmp/report.xml reports/compose.xml || true'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d --no-build portal'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''
                        echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
                        docker tag $IMAGE:$IMAGE_TAG $DH_USER/$IMAGE:$GIT_COMMIT
                        docker push $DH_USER/$IMAGE:$GIT_COMMIT
                        docker logout
                    '''
                }
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        ID=$(docker compose ps -q portal)
                        STATE=$(docker inspect -f '{{.State.Health.Status}}' $ID)
                        echo "Attempt $i: $STATE"
                        if [ "$STATE" = "healthy" ]; then
                            curl -fsS http://host.docker.internal:5000/ > /dev/null
                            echo "Portal is healthy and answering HTTP"
                            exit 0
                        fi
                        sleep 2
                    done
                    docker compose logs portal
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'reports/*.xml'
            sh 'docker rm -f $TEST_DOCKER $TEST_COMPOSE || true'
        }
    }
}
