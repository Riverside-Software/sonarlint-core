pipeline {
  agent { label 'Linux-Office03' }
  options {
    buildDiscarder(logRotator(daysToKeepStr:'10'))
    timeout(time: 60, unit: 'MINUTES')
    skipDefaultCheckout()
    disableConcurrentBuilds()
  }

  stages {
    stage ('Build sonarlint-core') {
      steps {
        checkout([$class: 'GitSCM', branches: scm.branches, extensions: scm.extensions + [[$class: 'CleanCheckout']], userRemoteConfigs: scm.userRemoteConfigs])
        script {
          withEnv(["MVN_HOME=${tool name: 'Maven 3', type: 'hudson.tasks.Maven$MavenInstallation'}", "JAVA_HOME=${tool name: 'JDK21', type: 'jdk'}"]) {
            sh "$MVN_HOME/bin/mvn -Dmaven.test.failure.ignore=true -P dist-no-arch,dist-windows_x64,dist-linux_x64 -DdeployAtEnd=true clean deploy"
          }
        }
      }
    }
  }
}
