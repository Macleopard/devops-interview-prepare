# CI/CD - Вопросы для собеседования

## Jenkins

### Вопрос 1: Объясните архитектуру Jenkins

**Ответ:**

**Jenkins** - сервер автоматизации для CI/CD, написанный на Java.

**Архитектура Master-Agent:**

```
┌─────────────────────────────────────────────────────────────┐
│                    Jenkins Master                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │  Web UI     │  │  REST API   │  │  Scheduler  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Job Config  │  │   Plugins   │  │ Build Queue │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└────────────────────────────┬────────────────────────────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
    ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
    │   Agent 1   │   │   Agent 2   │   │   Agent 3   │
    │  (Linux)    │   │  (Windows)  │   │  (Docker)   │
    └─────────────┘   └─────────────┘   └─────────────┘
```

**Компоненты:**

**Master:**
- Управляет конфигурацией jobs
- Планирует и распределяет сборки
- Хранит результаты и логи
- Предоставляет UI и API
- Управляет плагинами

**Agents (Slaves):**
- Выполняют сборки
- Могут быть постоянными или динамическими
- Соединяются через SSH, JNLP или WebSocket
- Имеют labels для выбора

**Типы агентов:**
1. **Permanent agents** - постоянно запущенные
2. **Cloud agents** - создаются по требованию (Kubernetes, Docker, EC2)

**Конфигурация агента через JNLP:**
```bash
# На агенте
java -jar agent.jar \
  -jnlpUrl http://jenkins:8080/computer/agent1/jenkins-agent.jnlp \
  -secret <secret> \
  -workDir "/home/jenkins"
```

**Kubernetes plugin - динамические агенты:**
```yaml
# Pod template в Jenkins
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: jnlp
    image: jenkins/inbound-agent:latest
    resources:
      requests:
        memory: "256Mi"
        cpu: "200m"
  - name: docker
    image: docker:dind
    securityContext:
      privileged: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
```

**Ключевые моменты:**
- Master не должен выполнять сборки (безопасность)
- Используйте labels для маршрутизации jobs на агенты
- Kubernetes plugin - best practice для cloud native

---

### Вопрос 2: Чем отличается Declarative Pipeline от Scripted Pipeline?

**Ответ:**

**Declarative Pipeline:**
- Строгая структура
- Проще читать и писать
- Встроенная валидация
- Ограниченные возможности кастомизации

**Scripted Pipeline:**
- Полная свобода Groovy
- Более гибкий
- Сложнее для новичков
- Нет встроенной валидации

**Declarative пример:**
```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        APP_NAME = 'my-app'
    }
    
    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }
    
    parameters {
        string(name: 'BRANCH', defaultValue: 'main', description: 'Branch to build')
        choice(name: 'ENV', choices: ['dev', 'staging', 'prod'], description: 'Environment')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Skip tests')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        
        stage('Test') {
            when {
                expression { params.SKIP_TESTS == false }
            }
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Docker Build') {
            steps {
                script {
                    docker.build("${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER}")
                }
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh "kubectl apply -f k8s/"
            }
        }
    }
    
    post {
        success {
            slackSend(color: 'good', message: "Build ${BUILD_NUMBER} succeeded")
        }
        failure {
            slackSend(color: 'danger', message: "Build ${BUILD_NUMBER} failed")
        }
        always {
            cleanWs()
        }
    }
}
```

**Scripted пример:**
```groovy
node('linux') {
    try {
        stage('Checkout') {
            checkout scm
        }
        
        stage('Build') {
            def mvnHome = tool 'Maven-3.8'
            sh "${mvnHome}/bin/mvn clean package"
        }
        
        stage('Test') {
            parallel(
                'Unit Tests': {
                    sh 'mvn test'
                },
                'Integration Tests': {
                    sh 'mvn verify -Pintegration'
                }
            )
        }
        
        stage('Deploy') {
            if (env.BRANCH_NAME == 'main') {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        docker login -u $DOCKER_USER -p $DOCKER_PASS
                        docker push myimage:${BUILD_NUMBER}
                    '''
                }
            }
        }
        
        currentBuild.result = 'SUCCESS'
    } catch (Exception e) {
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        cleanWs()
    }
}
```

**Сравнение:**
| Особенность | Declarative | Scripted |
|-------------|-------------|----------|
| Структура | Фиксированная | Свободная |
| Валидация | Есть | Нет |
| `when` условия | Встроенные | Через if |
| `post` секция | Встроенная | try/catch/finally |
| Restart stage | Поддерживается | Нет |
| Blue Ocean | Полная поддержка | Частичная |

**Ключевые моменты:**
- Начинайте с Declarative
- Используйте `script {}` блок для Groovy в Declarative
- Scripted для сложных динамических пайплайнов

---

### Вопрос 3: Что такое Shared Libraries и как их использовать?

**Ответ:**

**Shared Libraries** - переиспользуемый Groovy код для Jenkins pipelines.

**Структура библиотеки:**
```
shared-library/
├── vars/
│   ├── myPipeline.groovy      # Global variables (вызываются как myPipeline())
│   ├── buildApp.groovy
│   └── deployToK8s.groovy
├── src/
│   └── org/
│       └── company/
│           ├── Docker.groovy   # Классы
│           └── Utils.groovy
├── resources/
│   └── templates/
│       └── deployment.yaml     # Ресурсы
└── Jenkinsfile                 # Для тестирования библиотеки
```

**vars/buildApp.groovy:**
```groovy
def call(Map config = [:]) {
    def appName = config.appName ?: 'default-app'
    def dockerRegistry = config.dockerRegistry ?: 'docker.io'
    def skipTests = config.skipTests ?: false
    
    pipeline {
        agent any
        
        stages {
            stage('Build') {
                steps {
                    sh "echo Building ${appName}"
                    sh 'mvn clean package'
                }
            }
            
            stage('Test') {
                when {
                    expression { !skipTests }
                }
                steps {
                    sh 'mvn test'
                }
            }
            
            stage('Docker') {
                steps {
                    script {
                        docker.withRegistry("https://${dockerRegistry}", 'docker-creds') {
                            def image = docker.build("${dockerRegistry}/${appName}:${BUILD_NUMBER}")
                            image.push()
                            image.push('latest')
                        }
                    }
                }
            }
        }
    }
}
```

**vars/deployToK8s.groovy:**
```groovy
def call(String namespace, String appName, String imageTag) {
    sh """
        kubectl -n ${namespace} set image deployment/${appName} \
            ${appName}=${appName}:${imageTag}
        kubectl -n ${namespace} rollout status deployment/${appName}
    """
}

// Альтернативный синтаксис с Map
def call(Map args) {
    def namespace = args.namespace ?: 'default'
    def appName = args.appName
    def imageTag = args.imageTag ?: 'latest'
    
    sh """
        kubectl -n ${namespace} set image deployment/${appName} \
            ${appName}=${appName}:${imageTag}
    """
}
```

**src/org/company/Docker.groovy:**
```groovy
package org.company

class Docker implements Serializable {
    def steps
    
    Docker(steps) {
        this.steps = steps
    }
    
    def build(String imageName, String dockerfile = 'Dockerfile') {
        steps.sh "docker build -t ${imageName} -f ${dockerfile} ."
    }
    
    def push(String imageName, String registry, String credentialsId) {
        steps.withCredentials([steps.usernamePassword(
            credentialsId: credentialsId,
            usernameVariable: 'USER',
            passwordVariable: 'PASS'
        )]) {
            steps.sh """
                docker login -u \$USER -p \$PASS ${registry}
                docker push ${imageName}
            """
        }
    }
}
```

**Настройка в Jenkins:**
1. Manage Jenkins → Configure System → Global Pipeline Libraries
2. Указать: Name, Default version (branch), Repository URL

**Использование в Jenkinsfile:**
```groovy
// Импорт библиотеки
@Library('my-shared-library') _

// Или с версией
@Library('my-shared-library@main') _

// Вызов из vars/
buildApp(
    appName: 'my-service',
    dockerRegistry: 'registry.example.com',
    skipTests: false
)

// Или традиционный pipeline с вызовами функций
pipeline {
    agent any
    stages {
        stage('Deploy') {
            steps {
                deployToK8s('production', 'my-app', "${BUILD_NUMBER}")
                // или
                deployToK8s(
                    namespace: 'production',
                    appName: 'my-app',
                    imageTag: "${BUILD_NUMBER}"
                )
            }
        }
    }
}
```

**Использование классов из src:**
```groovy
@Library('my-shared-library') _
import org.company.Docker

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                script {
                    def docker = new Docker(this)
                    docker.build('my-image:latest')
                    docker.push('my-image:latest', 'registry.example.com', 'docker-creds')
                }
            }
        }
    }
}
```

**Ключевые моменты:**
- `vars/` - для простых функций (вызываются напрямую)
- `src/` - для классов (требуют import)
- `resources/` - для файлов (читаются через libraryResource)
- `_` после `@Library` - обязательно для загрузки всех global vars

---

### Вопрос 4: Как безопасно хранить и использовать credentials в Jenkins?

**Ответ:**

**Типы credentials в Jenkins:**
1. **Username with password**
2. **Secret text**
3. **Secret file**
4. **SSH Username with private key**
5. **Certificate**
6. **AWS Credentials**

**Создание credentials:**
- Manage Jenkins → Manage Credentials → Global → Add Credentials

**Использование в Declarative Pipeline:**
```groovy
pipeline {
    agent any
    
    environment {
        // Автоматически создаёт переменные
        DOCKER_CREDS = credentials('docker-registry-creds')
        // Создаст DOCKER_CREDS_USR и DOCKER_CREDS_PSW
        
        // Для secret text
        API_KEY = credentials('api-key-secret')
    }
    
    stages {
        stage('Build') {
            steps {
                sh '''
                    docker login -u $DOCKER_CREDS_USR -p $DOCKER_CREDS_PSW
                    curl -H "Authorization: Bearer $API_KEY" https://api.example.com
                '''
            }
        }
    }
}
```

**withCredentials блок:**
```groovy
stage('Deploy') {
    steps {
        // Username/Password
        withCredentials([usernamePassword(
            credentialsId: 'docker-creds',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_PASS'
        )]) {
            sh 'docker login -u $DOCKER_USER -p $DOCKER_PASS'
        }
        
        // Secret text
        withCredentials([string(
            credentialsId: 'api-token',
            variable: 'TOKEN'
        )]) {
            sh 'curl -H "Authorization: Bearer $TOKEN" https://api.example.com'
        }
        
        // SSH key
        withCredentials([sshUserPrivateKey(
            credentialsId: 'ssh-key',
            keyFileVariable: 'SSH_KEY',
            usernameVariable: 'SSH_USER'
        )]) {
            sh 'ssh -i $SSH_KEY $SSH_USER@server.example.com'
        }
        
        // Secret file
        withCredentials([file(
            credentialsId: 'kubeconfig',
            variable: 'KUBECONFIG'
        )]) {
            sh 'kubectl --kubeconfig=$KUBECONFIG get pods'
        }
        
        // Несколько credentials
        withCredentials([
            usernamePassword(credentialsId: 'docker-creds', usernameVariable: 'D_USER', passwordVariable: 'D_PASS'),
            string(credentialsId: 'slack-token', variable: 'SLACK_TOKEN')
        ]) {
            sh 'echo "Using multiple credentials"'
        }
    }
}
```

**HashiCorp Vault integration:**
```groovy
// С плагином HashiCorp Vault
pipeline {
    agent any
    stages {
        stage('Get Secrets') {
            steps {
                withVault(configuration: [
                    vaultUrl: 'https://vault.example.com',
                    vaultCredentialId: 'vault-approle'
                ], vaultSecrets: [
                    [path: 'secret/data/myapp', secretValues: [
                        [envVar: 'DB_PASSWORD', vaultKey: 'db_password'],
                        [envVar: 'API_KEY', vaultKey: 'api_key']
                    ]]
                ]) {
                    sh 'echo $DB_PASSWORD'
                }
            }
        }
    }
}
```

**Best practices:**
```groovy
// НЕ делайте так - пароль попадёт в логи
sh "docker login -u admin -p ${DOCKER_PASS}"

// Делайте так - маскирование
withCredentials([...]) {
    sh '''
        set +x  # Отключить echo команд
        docker login -u $DOCKER_USER -p $DOCKER_PASS
        set -x
    '''
}

// Или используйте --password-stdin
withCredentials([...]) {
    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
}
```

**Ключевые моменты:**
- Credentials маскируются в логах автоматически
- Используйте Folder credentials для изоляции между проектами
- Vault для централизованного управления секретами
- Никогда не выводите credentials через echo

---

### Вопрос 5: Как настроить Jenkins в Kubernetes?

**Ответ:**

**Helm установка:**
```bash
helm repo add jenkins https://charts.jenkins.io
helm repo update

helm install jenkins jenkins/jenkins \
  --namespace jenkins \
  --create-namespace \
  --set controller.serviceType=LoadBalancer \
  --set controller.adminPassword=admin123 \
  --set persistence.size=50Gi
```

**Кастомный values.yaml:**
```yaml
controller:
  image: jenkins/jenkins
  tag: lts-jdk17
  
  resources:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "2000m"
      memory: "4Gi"
  
  serviceType: ClusterIP
  
  ingress:
    enabled: true
    hostName: jenkins.example.com
    annotations:
      kubernetes.io/ingress.class: nginx
      cert-manager.io/cluster-issuer: letsencrypt
    tls:
    - secretName: jenkins-tls
      hosts:
      - jenkins.example.com
  
  # Плагины
  installPlugins:
    - kubernetes:latest
    - workflow-aggregator:latest
    - git:latest
    - configuration-as-code:latest
    - job-dsl:latest
    - credentials-binding:latest
  
  # JCasC (Jenkins Configuration as Code)
  JCasC:
    configScripts:
      welcome-message: |
        jenkins:
          systemMessage: "Jenkins configured via JCasC"
      
      credentials: |
        credentials:
          system:
            domainCredentials:
            - credentials:
              - usernamePassword:
                  id: "docker-creds"
                  username: "admin"
                  password: "${DOCKER_PASSWORD}"
                  scope: GLOBAL
      
      cloud: |
        jenkins:
          clouds:
          - kubernetes:
              name: "kubernetes"
              serverUrl: "https://kubernetes.default"
              namespace: "jenkins"
              jenkinsUrl: "http://jenkins:8080"
              jenkinsTunnel: "jenkins-agent:50000"
              podLabels:
              - key: "jenkins/agent"
                value: "true"

persistence:
  enabled: true
  size: 50Gi
  storageClass: standard

agent:
  enabled: true
  image: jenkins/inbound-agent
  tag: latest
  resources:
    requests:
      cpu: "256m"
      memory: "256Mi"
    limits:
      cpu: "1000m"
      memory: "1Gi"
```

**Kubernetes Pod Template в pipeline:**
```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.8-openjdk-17
    command:
    - sleep
    args:
    - infinity
    volumeMounts:
    - name: maven-cache
      mountPath: /root/.m2
  - name: docker
    image: docker:24-dind
    securityContext:
      privileged: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
  - name: kubectl
    image: bitnami/kubectl:latest
    command:
    - sleep
    args:
    - infinity
  volumes:
  - name: maven-cache
    persistentVolumeClaim:
      claimName: maven-cache-pvc
  - name: docker-sock
    emptyDir: {}
'''
        }
    }
    
    stages {
        stage('Build') {
            steps {
                container('maven') {
                    sh 'mvn clean package'
                }
            }
        }
        
        stage('Docker Build') {
            steps {
                container('docker') {
                    sh 'docker build -t myapp:${BUILD_NUMBER} .'
                }
            }
        }
        
        stage('Deploy') {
            steps {
                container('kubectl') {
                    sh 'kubectl apply -f k8s/'
                }
            }
        }
    }
}
```

**ServiceAccount для агентов:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-agent
  namespace: jenkins
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jenkins-agent
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin  # В production используйте более ограниченную роль
subjects:
- kind: ServiceAccount
  name: jenkins-agent
  namespace: jenkins
```

**Ключевые моменты:**
- Kubernetes plugin создаёт агентов динамически
- JCasC для configuration as code
- Используйте PVC для кэширования (maven, npm)
- ServiceAccount для доступа к Kubernetes API

---

## GitLab CI

### Вопрос 6: Объясните структуру .gitlab-ci.yml

**Ответ:**

**Основная структура:**
```yaml
# Глобальные настройки
stages:
  - build
  - test
  - deploy

# Глобальные переменные
variables:
  DOCKER_REGISTRY: registry.example.com
  APP_NAME: my-app

# Образ по умолчанию
image: docker:24

# Сервисы (например, docker-in-docker)
services:
  - docker:24-dind

# Выполняется перед каждой job
before_script:
  - echo "Starting job"

# Выполняется после каждой job
after_script:
  - echo "Job finished"

# Jobs
build:
  stage: build
  script:
    - docker build -t $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA .
  tags:
    - docker
  only:
    - main
    - develop

test:
  stage: test
  script:
    - ./run-tests.sh
  artifacts:
    reports:
      junit: test-results.xml

deploy-staging:
  stage: deploy
  script:
    - kubectl apply -f k8s/staging/
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop
  when: manual
```

**Полный пример:**
```yaml
stages:
  - build
  - test
  - security
  - deploy

variables:
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: ""
  GIT_DEPTH: 1

# Шаблоны (переиспользуемые блоки)
.docker_template: &docker_template
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY

.deploy_template: &deploy_template
  image: bitnami/kubectl:latest
  before_script:
    - kubectl config set-cluster k8s --server=$K8S_SERVER --certificate-authority=$K8S_CA
    - kubectl config set-credentials gitlab --token=$K8S_TOKEN
    - kubectl config set-context default --cluster=k8s --user=gitlab
    - kubectl config use-context default

# Build
build:
  <<: *docker_template
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# Tests
unit-tests:
  stage: test
  image: python:3.11
  script:
    - pip install -r requirements.txt
    - pytest tests/ --junitxml=report.xml --cov=app --cov-report=xml
  artifacts:
    reports:
      junit: report.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
  coverage: '/TOTAL.*\s+(\d+%)/'

integration-tests:
  stage: test
  <<: *docker_template
  script:
    - docker-compose -f docker-compose.test.yml up --abort-on-container-exit
  artifacts:
    when: always
    paths:
      - test-results/

# Security scanning
sast:
  stage: security
  image: semgrep/semgrep
  script:
    - semgrep --config=auto --json -o semgrep-report.json .
  artifacts:
    reports:
      sast: semgrep-report.json
  allow_failure: true

container-scan:
  stage: security
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  allow_failure: true

# Deploy
deploy-staging:
  <<: *deploy_template
  stage: deploy
  script:
    - kubectl -n staging set image deployment/$APP_NAME $APP_NAME=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl -n staging rollout status deployment/$APP_NAME
  environment:
    name: staging
    url: https://staging.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"

deploy-production:
  <<: *deploy_template
  stage: deploy
  script:
    - kubectl -n production set image deployment/$APP_NAME $APP_NAME=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl -n production rollout status deployment/$APP_NAME
  environment:
    name: production
    url: https://example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  needs:
    - deploy-staging
```

**Ключевые директивы:**
- `stages` - порядок выполнения
- `rules` / `only` / `except` - условия запуска
- `needs` - зависимости между jobs
- `artifacts` - сохранение файлов между stages
- `cache` - кэширование зависимостей
- `environment` - окружения для деплоя

**Ключевые моменты:**
- Используйте `rules` вместо устаревших `only/except`
- YAML anchors (`&` и `*`) для переиспользования
- `needs` для параллельного выполнения
- CI_* переменные предоставляются GitLab автоматически

---

### Вопрос 7: Как настроить GitLab Runner?

**Ответ:**

**Типы executors:**
1. **Shell** - выполняет на хосте runner'а
2. **Docker** - каждая job в контейнере
3. **Docker Machine** - динамические Docker хосты
4. **Kubernetes** - pods в кластере
5. **SSH** - выполняет на удалённом хосте

**Установка GitLab Runner:**
```bash
# Linux
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt-get install gitlab-runner

# Или Docker
docker run -d --name gitlab-runner --restart always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v gitlab-runner-config:/etc/gitlab-runner \
  gitlab/gitlab-runner:latest
```

**Регистрация runner:**
```bash
# Интерактивно
gitlab-runner register

# Или с параметрами
gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.com/" \
  --registration-token "PROJECT_REGISTRATION_TOKEN" \
  --executor "docker" \
  --docker-image "alpine:latest" \
  --description "Docker Runner" \
  --tag-list "docker,linux" \
  --run-untagged="true" \
  --locked="false"
```

**config.toml для Docker executor:**
```toml
concurrent = 10
check_interval = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "docker-runner"
  url = "https://gitlab.com/"
  token = "xxx"
  executor = "docker"
  
  [runners.docker]
    tls_verify = false
    image = "docker:24"
    privileged = true  # Для docker-in-docker
    disable_entrypoint_overwrite = false
    oom_kill_disable = false
    disable_cache = false
    volumes = [
      "/cache",
      "/var/run/docker.sock:/var/run/docker.sock"  # Альтернатива privileged
    ]
    shm_size = 0
    
  [runners.cache]
    Type = "s3"
    Path = "runner-cache"
    Shared = true
    [runners.cache.s3]
      ServerAddress = "s3.amazonaws.com"
      AccessKey = "xxx"
      SecretKey = "xxx"
      BucketName = "gitlab-runner-cache"
      BucketLocation = "eu-west-1"
```

**Kubernetes executor:**
```toml
[[runners]]
  name = "kubernetes-runner"
  url = "https://gitlab.com/"
  token = "xxx"
  executor = "kubernetes"
  
  [runners.kubernetes]
    host = ""  # Использует in-cluster config
    namespace = "gitlab-runner"
    privileged = true
    
    [[runners.kubernetes.volumes.pvc]]
      name = "cache"
      mount_path = "/cache"
      
    [[runners.kubernetes.volumes.host_path]]
      name = "docker-sock"
      mount_path = "/var/run/docker.sock"
      host_path = "/var/run/docker.sock"
    
    [runners.kubernetes.pod_annotations]
      "prometheus.io/scrape" = "true"
    
    [runners.kubernetes.pod_labels]
      "app" = "gitlab-runner"
```

**Helm установка в Kubernetes:**
```bash
helm repo add gitlab https://charts.gitlab.io

helm install gitlab-runner gitlab/gitlab-runner \
  --namespace gitlab-runner \
  --create-namespace \
  --set gitlabUrl=https://gitlab.com/ \
  --set runnerRegistrationToken="xxx" \
  --set rbac.create=true \
  --set runners.privileged=true
```

**values.yaml для Helm:**
```yaml
gitlabUrl: https://gitlab.com/
runnerRegistrationToken: "xxx"

concurrent: 10
checkInterval: 30

rbac:
  create: true
  clusterWideAccess: false

runners:
  privileged: true
  
  config: |
    [[runners]]
      [runners.kubernetes]
        namespace = "{{.Release.Namespace}}"
        image = "ubuntu:22.04"
        
        [[runners.kubernetes.volumes.pvc]]
          name = "cache"
          mount_path = "/cache"

  cache:
    cacheType: s3
    s3ServerAddress: s3.amazonaws.com
    s3BucketName: gitlab-cache
    s3BucketLocation: eu-west-1
    secretName: s3-cache-credentials

resources:
  limits:
    memory: 256Mi
    cpu: 200m
```

**Ключевые моменты:**
- Docker executor - самый популярный для CI
- Kubernetes executor - для cloud native
- `privileged: true` нужен для docker-in-docker
- Используйте S3 cache для shared кэша между runner'ами

---

### Вопрос 8: Как организовать CI/CD для Kubernetes приложений?

**Ответ:**

**GitOps подход с ArgoCD:**
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  App Repo   │────►│  GitLab CI  │────►│ Manifest    │
│  (source)   │     │  (build)    │     │ Repo        │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                                        ┌──────▼──────┐
                                        │   ArgoCD    │
                                        │   (sync)    │
                                        └──────┬──────┘
                                               │
                                        ┌──────▼──────┐
                                        │ Kubernetes  │
                                        │  Cluster    │
                                        └─────────────┘
```

**App repo .gitlab-ci.yml:**
```yaml
stages:
  - build
  - test
  - publish
  - update-manifests

variables:
  DOCKER_REGISTRY: registry.example.com
  APP_NAME: my-app
  MANIFEST_REPO: git@gitlab.example.com:infra/k8s-manifests.git

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA .
    - docker push $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
  only:
    - main

test:
  stage: test
  image: $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
  script:
    - pytest tests/

publish:
  stage: publish
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker pull $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA
    - docker tag $DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA $DOCKER_REGISTRY/$APP_NAME:latest
    - docker push $DOCKER_REGISTRY/$APP_NAME:latest
  only:
    - main

update-manifests:
  stage: update-manifests
  image: alpine/git
  before_script:
    - apk add --no-cache yq
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
    - ssh-keyscan gitlab.example.com >> ~/.ssh/known_hosts
  script:
    - git clone $MANIFEST_REPO manifests
    - cd manifests
    - yq e ".spec.template.spec.containers[0].image = \"$DOCKER_REGISTRY/$APP_NAME:$CI_COMMIT_SHA\"" -i apps/$APP_NAME/deployment.yaml
    - git config user.email "ci@example.com"
    - git config user.name "GitLab CI"
    - git add .
    - git commit -m "Update $APP_NAME to $CI_COMMIT_SHA"
    - git push origin main
  only:
    - main
```

**Прямой деплой в Kubernetes (без GitOps):**
```yaml
stages:
  - build
  - deploy

variables:
  KUBECONFIG: /tmp/kubeconfig

.kube_config: &kube_config
  before_script:
    - mkdir -p $(dirname $KUBECONFIG)
    - echo "$KUBE_CONFIG" | base64 -d > $KUBECONFIG
    - chmod 600 $KUBECONFIG

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

deploy-staging:
  stage: deploy
  image: bitnami/kubectl:latest
  <<: *kube_config
  script:
    - |
      kubectl -n staging apply -f - <<EOF
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: $CI_PROJECT_NAME
      spec:
        replicas: 2
        selector:
          matchLabels:
            app: $CI_PROJECT_NAME
        template:
          metadata:
            labels:
              app: $CI_PROJECT_NAME
          spec:
            containers:
            - name: app
              image: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
              ports:
              - containerPort: 8080
      EOF
    - kubectl -n staging rollout status deployment/$CI_PROJECT_NAME
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy-production:
  stage: deploy
  image: bitnami/kubectl:latest
  <<: *kube_config
  script:
    - kubectl -n production set image deployment/$CI_PROJECT_NAME app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl -n production rollout status deployment/$CI_PROJECT_NAME
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
```

**С Helm:**
```yaml
deploy:
  stage: deploy
  image: alpine/helm:3
  before_script:
    - mkdir -p ~/.kube
    - echo "$KUBE_CONFIG" | base64 -d > ~/.kube/config
  script:
    - |
      helm upgrade --install $CI_PROJECT_NAME ./helm \
        --namespace $KUBE_NAMESPACE \
        --set image.repository=$CI_REGISTRY_IMAGE \
        --set image.tag=$CI_COMMIT_SHA \
        --set ingress.host=$APP_HOST \
        --wait \
        --timeout 5m
  environment:
    name: $CI_ENVIRONMENT_NAME
    url: https://$APP_HOST
```

**Kaniko для сборки без Docker daemon:**
```yaml
build:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:debug
    entrypoint: [""]
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"$CI_REGISTRY\":{\"auth\":\"$(echo -n $CI_REGISTRY_USER:$CI_REGISTRY_PASSWORD | base64)\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor
        --context $CI_PROJECT_DIR
        --dockerfile $CI_PROJECT_DIR/Dockerfile
        --destination $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
        --destination $CI_REGISTRY_IMAGE:latest
```

**Ключевые моменты:**
- GitOps (ArgoCD/Flux) - best practice для production
- Kaniko для сборки без privileged mode
- Используйте environments в GitLab для отслеживания деплоев
- Manual trigger для production деплоев

---

### Вопрос 9: Как ускорить CI/CD пайплайны?

**Ответ:**

**1. Кэширование зависимостей:**
```yaml
# GitLab CI
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - .npm/
    - node_modules/
    - .m2/repository/
    - .pip-cache/

build:
  script:
    - npm ci --cache .npm --prefer-offline
```

```groovy
// Jenkins
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                cache(maxCacheSize: 250, caches: [
                    arbitraryFileCache(path: '.m2/repository', cacheValidityDecidingFile: 'pom.xml')
                ]) {
                    sh 'mvn clean package'
                }
            }
        }
    }
}
```

**2. Параллельное выполнение:**
```yaml
# GitLab CI - parallel jobs
test:
  stage: test
  parallel: 4
  script:
    - npm run test:ci -- --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL

# Или разные jobs параллельно
test-unit:
  stage: test
  script:
    - npm run test:unit

test-integration:
  stage: test
  script:
    - npm run test:integration

# needs для DAG
deploy:
  stage: deploy
  needs:
    - test-unit  # Не ждёт test-integration
  script:
    - ./deploy.sh
```

**3. Использование lightweight images:**
```yaml
# Плохо - большой образ
image: node:18

# Хорошо - alpine
image: node:18-alpine

# Ещё лучше - distroless для runtime
FROM gcr.io/distroless/nodejs18
```

**4. Multi-stage builds:**
```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/index.js"]
```

**5. Docker layer caching:**
```yaml
# GitLab CI с BuildKit
build:
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_BUILDKIT: 1
  script:
    - docker build 
        --cache-from $CI_REGISTRY_IMAGE:latest 
        --build-arg BUILDKIT_INLINE_CACHE=1 
        -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
```

**6. Shallow clone:**
```yaml
variables:
  GIT_DEPTH: 1  # Только последний коммит
  GIT_STRATEGY: fetch  # Переиспользовать репозиторий
```

**7. Правильное использование rules:**
```yaml
# Запускать только при изменении определённых файлов
build-frontend:
  rules:
    - changes:
        - frontend/**/*
        - package.json
  script:
    - npm run build

# Не запускать для документации
test:
  rules:
    - changes:
        - "**/*.md"
      when: never
    - when: always
```

**8. Artifacts оптимизация:**
```yaml
build:
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour  # Автоудаление
    
# Или только для конкретных jobs
test:
  dependencies:
    - build  # Скачивает artifacts только от build
```

**9. Kubernetes runner autoscaling:**
```yaml
# GitLab Runner values.yaml
runners:
  config: |
    [[runners]]
      [runners.kubernetes]
        cpu_limit = "2"
        memory_limit = "4Gi"
        service_cpu_limit = "1"
        service_memory_limit = "2Gi"
        helper_cpu_limit = "500m"
        helper_memory_limit = "100Mi"
```

**10. Разделение пайплайнов:**
```yaml
# Быстрый пайплайн для MR
include:
  - local: .gitlab/ci/lint.yml
    rules:
      - if: $CI_MERGE_REQUEST_ID

# Полный пайплайн для main
  - local: .gitlab/ci/full.yml
    rules:
      - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

**Метрики для отслеживания:**
- Pipeline duration
- Job duration
- Queue time
- Cache hit rate

**Ключевые моменты:**
- Кэширование - самый большой выигрыш
- `needs` для параллельного выполнения
- Используйте легковесные образы
- Мониторьте время выполнения

---

### Вопрос 10: Как реализовать Blue-Green и Canary deployments?

**Ответ:**

**Blue-Green Deployment:**
```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │  / Ingress      │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
       ┌──────▼──────┐              ┌───────▼─────┐
       │   Blue      │              │   Green     │
       │   (v1.0)    │              │   (v1.1)    │
       │  [active]   │              │  [standby]  │
       └─────────────┘              └─────────────┘
```

**Реализация через Kubernetes Services:**
```yaml
# blue-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
      - name: app
        image: myapp:1.0
---
# green-deployment.yaml (новая версия)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
      - name: app
        image: myapp:1.1
---
# Service - переключается между blue/green
apiVersion: v1
kind: Service
metadata:
  name: myapp
spec:
  selector:
    app: myapp
    version: blue  # Изменить на green для переключения
  ports:
  - port: 80
    targetPort: 8080
```

**CI/CD скрипт для Blue-Green:**
```bash
#!/bin/bash
set -e

CURRENT=$(kubectl get svc myapp -o jsonpath='{.spec.selector.version}')
if [ "$CURRENT" == "blue" ]; then
    NEW="green"
    OLD="blue"
else
    NEW="blue"
    OLD="green"
fi

# Деплой новой версии
kubectl set image deployment/app-$NEW app=myapp:$VERSION
kubectl rollout status deployment/app-$NEW

# Smoke test
kubectl run smoke-test --rm -it --image=curlimages/curl -- \
    curl -f http://app-$NEW:8080/health

# Переключение трафика
kubectl patch svc myapp -p "{\"spec\":{\"selector\":{\"version\":\"$NEW\"}}}"

echo "Switched from $OLD to $NEW"
echo "To rollback: kubectl patch svc myapp -p '{\"spec\":{\"selector\":{\"version\":\"$OLD\"}}}'"
```

**Canary Deployment:**
```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    └────────┬────────┘
                             │
              ┌──────────────┴──────────────┐
              │ 90%                    10%  │
       ┌──────▼──────┐              ┌───────▼─────┐
       │   Stable    │              │   Canary    │
       │   (v1.0)    │              │   (v1.1)    │
       │  3 replicas │              │  1 replica  │
       └─────────────┘              └─────────────┘
```

**Canary с Nginx Ingress:**
```yaml
# Основной Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-main
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-stable
            port:
              number: 80
---
# Canary Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-canary
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"  # 10% трафика
spec:
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-canary
            port:
              number: 80
```

**Canary по header:**
```yaml
annotations:
  nginx.ingress.kubernetes.io/canary: "true"
  nginx.ingress.kubernetes.io/canary-by-header: "X-Canary"
  nginx.ingress.kubernetes.io/canary-by-header-value: "true"
```

**Argo Rollouts (рекомендуется):**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp
spec:
  replicas: 5
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 1h}
      - setWeight: 40
      - pause: {duration: 1h}
      - setWeight: 60
      - pause: {duration: 1h}
      - setWeight: 80
      - pause: {duration: 1h}
      analysis:
        templates:
        - templateName: success-rate
        startingStep: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myapp:1.1
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
  - name: success-rate
    interval: 5m
    successCondition: result[0] >= 0.95
    provider:
      prometheus:
        address: http://prometheus:9090
        query: |
          sum(rate(http_requests_total{status=~"2.."}[5m])) /
          sum(rate(http_requests_total[5m]))
```

**GitLab CI пример Canary:**
```yaml
deploy-canary:
  stage: deploy
  script:
    - kubectl apply -f k8s/canary/
    - kubectl -n production set image deployment/app-canary app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl patch ingress app-canary -p '{"metadata":{"annotations":{"nginx.ingress.kubernetes.io/canary-weight":"10"}}}'
  environment:
    name: production-canary
  when: manual

promote-canary:
  stage: deploy
  script:
    - kubectl -n production set image deployment/app-stable app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl patch ingress app-canary -p '{"metadata":{"annotations":{"nginx.ingress.kubernetes.io/canary-weight":"0"}}}'
  environment:
    name: production
  needs:
    - deploy-canary
  when: manual

rollback-canary:
  stage: deploy
  script:
    - kubectl patch ingress app-canary -p '{"metadata":{"annotations":{"nginx.ingress.kubernetes.io/canary-weight":"0"}}}'
    - kubectl -n production rollout undo deployment/app-canary
  when: manual
```

**Ключевые моменты:**
- Blue-Green: быстрое переключение, требует 2x ресурсов
- Canary: постепенный rollout, меньше риска
- Argo Rollouts - лучшее решение для Kubernetes
- Обязательно настройте мониторинг и автоматический rollback

---

## Git

### Вопрос 11: Как мигрировать Git-проекты между платформами (GitLab, GitHub, Bitbucket)?

**Ответ:**

**Что можно мигрировать:**
- ✅ Код и вся история коммитов
- ✅ Все ветки
- ✅ Все теги
- ✅ Submodules (ссылки)
- ❌ Issues, Merge Requests, CI/CD конфигурации (специфичны для платформы)
- ❌ Webhooks, Deploy keys, Protected branches settings
- ❌ Wiki (отдельный репозиторий)

---

## UI vs CLI миграция

**UI миграция (через веб-интерфейс):**

```
┌─────────────────────────────────────────────────────────────┐
│                     UI Import                                │
│                                                              │
│  Плюсы:                          Минусы:                    │
│  ✓ Простота                      ✗ Ограниченный контроль   │
│  ✓ Не нужен Git                  ✗ Может потерять ветки    │
│  ✓ Автоматизация                 ✗ Зависит от платформы    │
│                                   ✗ Timeout на больших     │
│                                     репозиториях            │
│                                   ✗ Не всегда переносит     │
│                                     ВСЕ ветки и теги        │
└─────────────────────────────────────────────────────────────┘
```

**GitLab UI Import:**
1. New Project → Import project
2. Выбрать источник (GitHub, Bitbucket, etc.)
3. Авторизоваться
4. Выбрать репозитории

**Ограничения UI:**
- GitLab импортирует только **default branch** и несколько последних веток
- Может не перенести все теги
- Большие репозитории могут вызвать timeout
- LFS объекты могут не перенестись

---

**CLI миграция (рекомендуется):**

```
┌─────────────────────────────────────────────────────────────┐
│                     CLI Migration                            │
│                                                              │
│  Плюсы:                          Минусы:                    │
│  ✓ Полный контроль               ✗ Требует Git              │
│  ✓ ВСЕ ветки и теги              ✗ Больше шагов            │
│  ✓ Работает с любым размером     ✗ Нужны права доступа     │
│  ✓ Можно автоматизировать                                   │
│  ✓ Переносит ВСЮ структуру                                  │
└─────────────────────────────────────────────────────────────┘
```

**Полная миграция через CLI:**

```bash
# 1. Клонируем как bare (без рабочих файлов, только .git)
git clone --mirror https://old-gitlab.com/group/project.git
cd project.git

# 2. Проверяем что всё есть
git branch -a        # Все ветки
git tag              # Все теги
git log --oneline -5 # История

# 3. Добавляем новый remote
git remote add new-origin https://new-gitlab.com/group/project.git

# 4. Пушим ВСЁ в новый репозиторий
git push new-origin --mirror

# Флаг --mirror включает:
# - Все ветки (refs/heads/*)
# - Все теги (refs/tags/*)
# - Все remote-tracking branches
# - Все notes
```

**Альтернативный способ (без --mirror):**
```bash
# Если --mirror не работает или нужен больший контроль

# 1. Обычный clone со всеми ветками
git clone https://old-gitlab.com/group/project.git
cd project

# 2. Получить все remote ветки локально
for branch in $(git branch -r | grep -v HEAD); do
    git checkout -b ${branch#origin/} $branch 2>/dev/null || true
done

# 3. Поменять remote
git remote rename origin old-origin
git remote add origin https://new-gitlab.com/group/project.git

# 4. Запушить все ветки
git push origin --all

# 5. Запушить все теги
git push origin --tags
```

---

## Миграция групп/организаций

**Скрипт для массовой миграции:**
```bash
#!/bin/bash
# migrate_group.sh

OLD_BASE="https://old-gitlab.com"
NEW_BASE="https://new-gitlab.com"
GROUP="mygroup"
PROJECTS=(
    "project1"
    "project2"
    "project3"
)

for project in "${PROJECTS[@]}"; do
    echo "=== Migrating $project ==="
    
    # Clone
    git clone --mirror "${OLD_BASE}/${GROUP}/${project}.git"
    cd "${project}.git"
    
    # Push to new location
    git remote add new-origin "${NEW_BASE}/${GROUP}/${project}.git"
    git push new-origin --mirror
    
    cd ..
    rm -rf "${project}.git"
    
    echo "=== Done: $project ==="
done
```

**Через GitLab API (автоматизация):**
```bash
#!/bin/bash
# Получить список всех проектов группы
OLD_GITLAB="https://old-gitlab.com"
OLD_TOKEN="glpat-xxx"
GROUP_ID="123"

# Получить проекты
curl -s -H "PRIVATE-TOKEN: $OLD_TOKEN" \
    "${OLD_GITLAB}/api/v4/groups/${GROUP_ID}/projects?per_page=100" \
    | jq -r '.[].path_with_namespace'
```

---

## Миграция с сохранением структуры групп

```bash
# GitLab: Экспорт проекта через API
curl -X POST -H "PRIVATE-TOKEN: $TOKEN" \
    "https://gitlab.com/api/v4/projects/:id/export"

# Проверить статус
curl -H "PRIVATE-TOKEN: $TOKEN" \
    "https://gitlab.com/api/v4/projects/:id/export"

# Скачать архив
curl -H "PRIVATE-TOKEN: $TOKEN" \
    "https://gitlab.com/api/v4/projects/:id/export/download" \
    -o project_export.tar.gz

# Импорт на новом GitLab
curl -X POST -H "PRIVATE-TOKEN: $NEW_TOKEN" \
    -F "path=project-name" \
    -F "namespace=group-name" \
    -F "file=@project_export.tar.gz" \
    "https://new-gitlab.com/api/v4/projects/import"
```

**Export/Import включает:**
- ✅ Код, ветки, теги
- ✅ Issues и Merge Requests
- ✅ Labels, Milestones
- ✅ Snippets
- ✅ Wiki
- ❌ CI/CD переменные (секреты)
- ❌ Webhooks
- ❌ Deploy tokens

---

## Миграция с LFS

```bash
# 1. Clone с LFS
git lfs install
git clone https://old-gitlab.com/group/project.git
cd project

# 2. Fetch все LFS объекты
git lfs fetch --all

# 3. Поменять remote
git remote set-url origin https://new-gitlab.com/group/project.git

# 4. Push код и LFS
git push origin --all
git push origin --tags
git lfs push origin --all
```

---

## Проверка миграции

```bash
# На новом репозитории
git clone https://new-gitlab.com/group/project.git
cd project

# Проверить ветки
git branch -a
# Должны быть все ветки из старого репозитория

# Проверить теги
git tag
# Должны быть все теги

# Проверить историю
git log --oneline --all | wc -l
# Количество коммитов должно совпадать

# Проверить LFS (если используется)
git lfs ls-files
```

---

## Почему CLI лучше UI для полной миграции?

| Аспект | UI Import | CLI (--mirror) |
|--------|-----------|----------------|
| Все ветки | ❌ Частично | ✅ Все |
| Все теги | ❌ Может потерять | ✅ Все |
| История коммитов | ✅ | ✅ |
| LFS объекты | ❌ Часто проблемы | ✅ С доп. командами |
| Большие репозитории | ❌ Timeout | ✅ Работает |
| Submodules | ❌ Только ссылки | ✅ Ссылки (submodules отдельно) |
| Автоматизация | ❌ Ручная работа | ✅ Скрипты |

**Вывод:**
- **UI** - подходит для быстрой миграции маленьких проектов с одной веткой
- **CLI с --mirror** - **обязательно** для production миграции с сохранением всей структуры

**Ключевые моменты:**
- `git clone --mirror` + `git push --mirror` - полная миграция
- UI может потерять ветки и теги
- Для групп проектов - автоматизируйте через скрипты
- После миграции **всегда проверяйте** ветки, теги, историю
- LFS требует отдельных команд


