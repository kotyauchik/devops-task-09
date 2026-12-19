pipeline {
    agent any
    parameters {
        choice(name: 'ACTION', choices: ['BUILD_AND_TEST', 'PROMOTE_TO_PROD'], description: 'Выберите этап')
        string(name: 'VERSION', defaultValue: 'v1.0', description: 'Версия артефакта (например, v1.0 или v2.0)')
    }
    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "myapp"
    }
    stages {
        stage('1. Build & Push Artifact') {
            when { expression { params.ACTION == 'BUILD_AND_TEST' } }
            steps {
                sh """
                    echo "=== Сборка образа ${REGISTRY}/${IMAGE_NAME}:${params.VERSION} ==="
                    docker build -t ${REGISTRY}/${IMAGE_NAME}:${params.VERSION} .
                    docker push ${REGISTRY}/${IMAGE_NAME}:${params.VERSION}
                """
            }
        }
        stage('2. Deploy to TEST & Healthcheck') {
            when { expression { params.ACTION == 'BUILD_AND_TEST' } }
            steps {
                sh """
                    echo "=== Развёртывание ${params.VERSION} на TEST (порт 8081) ==="
                    docker rm -f app-test || true
                    docker run -d --name app-test --restart=always -p 8081:80 ${REGISTRY}/${IMAGE_NAME}:${params.VERSION}
                    sleep 2
                    curl -f http://localhost:8081
                """
            }
        }
        stage('3. Verify & Promote to PROD (No Rebuild)') {
            when { expression { params.ACTION == 'PROMOTE_TO_PROD' } }
            steps {
                sh """
                    echo "=== Поиск артефакта ${params.VERSION} в хранилище ==="
                    if ! docker pull ${REGISTRY}/${IMAGE_NAME}:${params.VERSION}; then
                        echo "ОШИБКА: Артефакт версии ${params.VERSION} не найден в Registry! Отмена релиза."
                        exit 1
                    fi
                    echo "=== Продвижение проверенного артефакта в PROD (порт 8082) ==="
                    docker rm -f app-prod || true
                    docker run -d --name app-prod --restart=always -p 8082:80 ${REGISTRY}/${IMAGE_NAME}:${params.VERSION}
                    sleep 2
                    curl -f http://localhost:8082
                """
            }
        }
    }
}
