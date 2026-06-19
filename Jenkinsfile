pipeline{
agent any
tools{
maven 'Maven'
}

stages{

stage('Build') {
steps {
sh 'mvn clean package'
}
}

stage('Test') {
steps {
sh 'mvn test'
}
}

stage('Run') {
steps {
sh 'java -jar target/mavenapp-1.0-SNAPSHOT.jar'
}
}
}
post {
success { 
echo 'Build success'
}
failure {
echo 'Build fail'
}
}
}
