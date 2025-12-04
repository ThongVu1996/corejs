// Jenkinsfile - Deploy to Kubernetes
pipeline {
    agent any 

    environment {
        // --- Application & Image Naming ---
        APP_NAME            = 'corejs'
        REGISTRY_HOST       = 'register.thongdev.site'
        // (QUAN TRỌNG) Đường dẫn project trên GitLab (ví dụ: tonylab/corejs)
        GITLAB_PROJECT_PATH = 'tonylab/corejs' 

        // (QUAN TRỌNG) Tên image đầy đủ. Phải khớp với file deployment.yaml
        FRONTEND_IMAGE      = "${env.REGISTRY_HOST}/${env.GITLAB_PROJECT_PATH}/frontend:latest"
        BACKEND_IMAGE       = "${env.REGISTRY_HOST}/${env.GITLAB_PROJECT_PATH}/backend:latest"

        // --- K8s Variables ---
        
        // (CẬP NHẬT) K8S_NAMESPACE
        // Tác dụng: Chỉ định "không gian làm việc" (namespace) riêng cho ứng dụng trong K8s.
        // Dùng ở đâu: Được dùng trong Stage 4 (Deploy) với cờ '-n' 
        //             (ví dụ: `kubectl apply -f ... -n ${env.K8S_NAMESPACE}`).
        // Tạo ở đâu: Được định nghĩa trong file `k8s/namespace.yaml`.
        K8S_NAMESPACE       = 'corejs-prod'
        
        // (CẬP NHẬT) K8S_CREDENTIAL_ID
        // Tác dụng: Đây là ID của "chìa khóa" (kubeconfig) mà Jenkins cần để có
        //             quyền đăng nhập và điều khiển cụm K8s của bạn.
        // Dùng ở đâu: Được dùng trong Stage 4 (Deploy) bởi hàm `withKubeConfig(...)`.
        // Tạo ở đâu: Bạn phải tạo credential này thủ công trong Jenkins 
        //             (Giai đoạn 5, Bước 2).
        K8S_CREDENTIAL_ID   = 'k8s-cluster-config'
        
        // ID của PAT (Giai đoạn 2, Credential 2)
        REGISTRY_CREDENTIAL_ID = 'gitlab-registry-creds' 
    }

    stages {
        // --- Stage 1: Get latest code ---
        stage('1. Checkout Code') {
            steps {
                checkout scm 
                echo "SUCCESS: Code checked out from GitLab."
            }
        }        
        // --- Stage 2: Build Production Docker Images ---
        stage('2. Build Docker Images') {
            parallel {
                stage('Build Frontend') {
                    steps {
                        dir('frontend') {
                            echo "INFO: Building Frontend production image: ${env.FRONTEND_IMAGE}"
                            sh "docker build -t ${env.FRONTEND_IMAGE} ." 
                        }
                    }
                }
                stage('Build Backend') {
                    steps {
                        dir('CoreAPI') {
                            echo "INFO: Building Backend image: ${env.BACKEND_IMAGE}"
                            sh "docker build -t ${env.BACKEND_IMAGE} ."
                        }
                    }
                }
            } // End parallel build
        } // End Stage 2
        
        // --- (MỚI) Stage 2.5: Push Images to GitLab Registry ---
        stage('2.5. Push Images to Registry') {
            steps {
                script {
                    // Sử dụng Credential 2 (Username/Password) đã tạo
                    withCredentials([usernamePassword(credentialsId: env.REGISTRY_CREDENTIAL_ID, passwordVariable: 'REG_PASS', usernameVariable: 'REG_USER')]) {
                        
                        echo "INFO: Logging in to ${env.REGISTRY_HOST}..."
                        sh "docker login -u ${REG_USER} -p ${REG_PASS} ${env.REGISTRY_HOST}"
                        
                        echo "INFO: Pushing Frontend image: ${env.FRONTEND_IMAGE}"
                        sh "docker push ${env.FRONTEND_IMAGE}"
                        
                        echo "INFO: Pushing Backend image: ${env.BACKEND_IMAGE}"
                        sh "docker push ${env.BACKEND_IMAGE}"
                        
                        echo "INFO: Logging out..."
                        sh "docker logout ${env.REGISTRY_HOST}"
                    }
                }
            }
        } // End Stage 2.5
        
        // --- Stage 3: Manual Approval Gate ---
        stage('3. CTO Approval') {
            steps {
                timeout(time: 1, unit: 'HOURS') { 
                    input message: 'ACTION REQUIRED: Approve deployment to Production (Kubernetes)?',
                          ok: 'Proceed to Deploy',
                          submitter: 'cto'
                }
            }
        } // End Stage 3
        stage('Check arch') {
            steps {
                echo "=== Checking Jenkins Agent Architecture ==="
                sh 'uname -m'
                sh 'ls -al /usr/local/bin/kubectl || echo "kubectl not found"'
                sh '/usr/local/bin/kubectl version --client || echo "kubectl FAILED"'
                echo "version kubectl"
                sh 'kubectl version --client'
                echo "end version"
            }
        }
        
        // --- (THAY THẾ) Stage 4: Deploy to Kubernetes ---
        stage('4. Deploy to Production (Kubernetes)') {
            steps {
                echo "INFO: Approval received. Deploying application to Kubernetes cluster..."
                script {
                    // (CẬP NHẬT) Dùng Kubeconfig (Secret file) đã upload 
                    withKubeConfig(credentialsId: env.K8S_CREDENTIAL_ID) {
                        // Jenkins sẽ tự động trỏ biến KUBECONFIG đến file bí mật đã upload
                        
                        echo "INFO: Applying K8s manifests..."
                        // Chạy kubectl apply cho các file YAML (trong thư mục k8s của repo)
                        sh """
                        kubectl apply -f k8s/namespace.yaml || true 
                        kubectl apply -f k8s/registry-secret.yaml -n ${env.K8S_NAMESPACE}
                        kubectl apply -f k8s/backend-deployment.yaml -n ${env.K8S_NAMESPACE}
                        kubectl apply -f k8s/backend-service.yaml -n ${env.K8S_NAMESPACE}
                        kubectl apply -f k8s/frontend-deployment.yaml -n ${env.K8S_NAMESPACE}
                        kubectl apply -f k8s/frontend-service.yaml -n ${env.K8S_NAMESPACE}
                        """

                        echo "INFO: Waiting for deployments to roll out..."
                        sh "kubectl rollout status deployment/corejs-frontend -n ${env.K8S_NAMESPACE}"
                        sh "kubectl rollout status deployment/corejs-backend -n ${env.K8S_NAMESPACE}"

                        def nodePort = sh(
                            script: "kubectl get service corejs-frontend-svc -n ${env.K8S_NAMESPACE} -o=jsonpath='{.spec.ports[0].nodePort}'",
                            returnStdout: true
                        ).trim()
                        
                        echo "----------------------------------------------------"
                        echo "✅ KUBERNETES DEPLOYMENT COMPLETE!"
                        echo "   Access Frontend at: http://:${nodePort}"
                        echo "----------------------------------------------------"
                    } // end withKubeconfig
                } // end script
            }
        } // End Stage 4 K8s
    } // End of stages
    
} // End of pipeline
