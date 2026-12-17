pipeline {
    agent { label 'linux' }
    tools {
        nodejs '24'
    }

    options {
        // Keep the build records, with their console logs, for the last 5 builds,
        // and archived files only for the most recent one.
        buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
    }

    stages {
        stage("Checkout"){
            steps {
                checkout scm
            }
        }
        stage("Install dependencies"){
            steps {
                sh 'npm ci'
            }
        }
        stage("Build"){
            steps {
                sh 'npm run build'
            }
        }
        stage("Archive"){
            steps {
                // Fingerprinting allows us to find where a build came from (ie archive files -> version)
                archiveArtifacts artifacts: 'apps/admin/dist/**/*', fingerprint: true
                archiveArtifacts artifacts: 'apps/viewer/dist/**/*', fingerprint: true
            }
        }
        /*
        TODO Follow up with team to figure out what credentials are needed for this operation.
        stage("Deploy"){
            when {
                buildingTag()
            }
            steps {
                sh 'chmod +x deploy_viewer.sh'
                sh 'chmod +x deploy_admin.sh'
                sh './deploy_viewer.sh'
                sh './deploy_admin.sh'
            }
        }*/
    }
    post {
        cleanup {
            // Delete the whole workspace after every build, node_modules included, so the
            // agents don't run out of disk. cleanWs leaves the @tmp and @script folders next to
            // the workspace, so those are removed too. A cleanup problem never fails the build.
            catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                cleanWs(deleteDirs: true, notFailBuild: true)
                dir("${env.WORKSPACE}@tmp") { deleteDir() }
                dir("${env.WORKSPACE}@script") { deleteDir() }
            }
        }
    }
}
