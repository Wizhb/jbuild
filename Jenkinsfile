node {
    // Définition du registre et de l'image
    def registryProjet = "registry.gitlab.com/wizhb1/presentations-jenkins"
    def IMAGE = "${registryProjet}:version-${env.BUILD_ID}".toLowerCase()
    def img

    stage('Clone') {
        git 'https://github.com/Wizhb/jenkins-build-docker.git'
    }

    stage('Build') {
        img = docker.build("${IMAGE}", ".")
    }

    stage('Run') {
        img.withRun("--name run-${env.BUILD_ID} -p 80:80") { c ->
            sh 'curl -s http://localhost'
        }
    }

    stage('Push') {
        docker.withRegistry('https://registry.gitlab.com', 'reg1') {
            img.push("latest")      // push le tag latest
            img.push()              // push le tag version-${BUILD_ID}
        }
    }
}

