// Scripted pipeline for Assignment3-Website-Deployment
// No credentials are stored here: the repository is public.
def REPO_URL = 'https://github.com/N4bih4/Jenkins-Assignment3-55678.git'
def DEPLOY_DIR = '/var/jenkins_home/website'   // only this subpath of the Jenkins volume is mounted (read-only) into Nginx
def REQUIRED_MARKER = 'data-site="assignment3"'

// Concurrent builds are disabled in the job settings. A properties() step here would remove the job's triggers.

node {
    stage('Checkout GitHub') {
        deleteDir()   // built-in step: cleans this job's workspace only; the deploy directory is separate
        checkout scmGit(branches: [[name: '*/main']],
                        userRemoteConfigs: [[url: REPO_URL]])
        sh 'git rev-parse HEAD'   // logs the checked-out commit SHA
    }

    stage('Verify Website') {
        sh """
            test -s index.html || { echo 'FAIL: index.html missing or empty'; exit 1; }
            grep -q '${REQUIRED_MARKER}' index.html || { echo 'FAIL: required marker not found'; exit 1; }
            echo 'Verification passed'
        """
    }

    stage('Deploy Website') {
        sh """
            mkdir -p '${DEPLOY_DIR}'
            if cmp -s index.html '${DEPLOY_DIR}/index.html'; then
                echo 'Content unchanged, deployment skipped'
            else
                TMP='${DEPLOY_DIR}/.index.tmp.\$\$'
                cp index.html "\$TMP"
                chmod 644 "\$TMP"
                mv -f "\$TMP" '${DEPLOY_DIR}/index.html'
                echo 'Deployed index.html to ${DEPLOY_DIR}'
            fi
        """
    }
}
