node('any') {
    def type = 'scripted'
    def artifactoryID = 'artifactory-server'
    def artifactoryRepo = 'generic-local'
    def timestamp = new Date().format("yyyyMMdd_HHmmss", TimeZone.getTimeZone('GMT+2'))

    def DOCKER_IMAGE = "todos-app"
    def DOCKER_TAG = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}"

    stage('Checkout') {
        checkout scm
    }

    stage('Build Docker Image') {
	    sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} ./app"
        sh "docker tag ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest"
    }

    stage('Publish to Artifactory') {
        def server = Artifactory.server(artifactoryID)
        def uploadSpec = """{
            "files": [
                {
                    "pattern": "app/**",
                    "target": "${artifactoryRepo}/${type}/${timestamp}/"
                }
            ]
        }"""
        server.upload(uploadSpec)
        echo "Uploaded app files to Artifactory"
    }
}