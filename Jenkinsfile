pipeline {
agent any

```
stages {
    stage('Clone repo') {
        steps {
            git branch: 'main', url: 'https://github.com/pramendraatwork/Devops-Project1-Two-Tier-Flask-App.git'
        }
    }

    stage('Build image') {
        steps {
            bat 'docker build -t flask-app .'
        }
    }

    stage('Deploy with docker compose') {
        steps {
            // stop existing containers (ignore errors)
            bat 'docker compose down'
            // start app and rebuild image
            bat 'docker compose up -d --build'
        }
    }
}
```

}
