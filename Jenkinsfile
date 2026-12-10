pipeline {
    agent any

    stages {
        stage('Récupération du projet') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/Yas-smine1/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Génération du livrable') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn sonar:sonar -Dsonar.projectKey=DevOps-AppGestionDesProjets'
                    }
                }
            }
        }

        stage('Build de l\'image Docker') {
            steps {
                sh 'docker build -f Dockerfile -t spring-backend:latest backend'
                sh 'docker images'
            }
        }

        stage('Lancement du conteneur') {
            steps {
                sh '''
                    docker network create app-net || true
                    docker start mysql-db || docker run -d --name mysql-db --network app-net \
                        -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=appdb mysql:8
                    sleep 30
                    docker rm -f spring-backend || true
                    docker run -d --name spring-backend --network app-net -p 8081:8080 \
                        -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql-db:3306/appdb \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=root \
                        spring-backend:latest
                    sleep 15
                    docker ps
                '''
            }
        }
    }

    post {
        failure { echo 'Échec du build.' }
        success { echo 'Build réussi.' }
    }
}
