pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/enedara/devops-final.git'
            }
        }

        stage('Build JAR') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package'
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }

        stage('Upload to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                    set +x
                    cat > nexus-settings.xml <<SETTINGS
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
SETTINGS
                    trap 'rm -f nexus-settings.xml' EXIT
                    ./mvnw -s nexus-settings.xml deploy:deploy-file \
                      -Dfile=target/final-app-0.0.1-SNAPSHOT.jar \
                      -DpomFile=pom.xml \
                      -DrepositoryId=nexus \
                      -Durl=http://nexus:8081/repository/maven-snapshots/
                    '''
                }
            }
        }
    }
}
