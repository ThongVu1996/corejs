pipeline {
    agent any 

    environment {
        // --- Application & Image Naming ---
        APP_NAME            = 'corejs'
        REGISTRY_HOST       = 'register.thongdev.site'
        GITLAB_PROJECT_PATH = 'tonylab/corejs' 

        // 1. Định nghĩa Tag động (Quan trọng cho GitOps)
        IMAGE_TAG           = "v${env.BUILD_NUMBER}"

        // 2. Định nghĩa tên Image (Bỏ chữ :latest đi để ghép chuỗi cho dễ)
        FRONTEND_IMAGE      = "${env.REGISTRY_HOST}/${env.GITLAB_PROJECT_PATH}/frontend"
        BACKEND_IMAGE       = "${env.REGISTRY_HOST}/${env.GITLAB_PROJECT_PATH}/backend"
        
        // 3. Tách biệt Credential theo đúng ý bạn
        // Nhớ tạo 2 ID này trong Jenkins (dù bên trong có thể chứa cùng 1 PAT hoặc 2 PAT khác nhau tùy bạn)
        REGISTRY_CREDENTIAL_ID = 'gitlab-registry-creds' 
        REPO_CREDENTIAL_ID     = 'gitlab-repository-creds' 

        // 4 Tên nhánh để code up lên
        BRANCH_NAME= 'argocd-base'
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
                            // Build kèm Tag version
                            echo "INFO: Building Frontend: ${env.FRONTEND_IMAGE}:${env.IMAGE_TAG}"
                            sh "docker build -t ${env.FRONTEND_IMAGE}:${env.IMAGE_TAG} ." 
                        }
                    }
                }
                stage('Build Backend') {
                    steps {
                        dir('CoreAPI') {
                            // Build kèm Tag version
                            echo "INFO: Building Backend: ${env.BACKEND_IMAGE}:${env.IMAGE_TAG}"
                            sh "docker build -t ${env.BACKEND_IMAGE}:${env.IMAGE_TAG} ."
                        }
                    }
                }
            } 
        } 
        
        // --- Stage 2.5: Push Images (Dùng quyền Registry) ---
        stage('2.5. Push Images to Registry') {
            steps {
                script {
                    // CHỈ DÙNG ID CỦA REGISTRY TẠI ĐÂY
                    withCredentials([usernamePassword(credentialsId: env.REGISTRY_CREDENTIAL_ID, passwordVariable: 'REG_PASS', usernameVariable: 'REG_USER')]) {
                        
                        echo "INFO: Logging in to Registry..."
                        // User/Pass ở đây được lấy từ 'gitlab-registry-creds'
                        sh "docker login -u ${REG_USER} -p ${REG_PASS} ${env.REGISTRY_HOST}"
                        
                        echo "INFO: Pushing Images version ${env.IMAGE_TAG}..."
                        sh "docker push ${env.FRONTEND_IMAGE}:${env.IMAGE_TAG}"
                        sh "docker push ${env.BACKEND_IMAGE}:${env.IMAGE_TAG}"
                        
                        sh "docker logout ${env.REGISTRY_HOST}"
                    }
                }
            }
        } 
        
        // --- Stage 3: Manual Approval ---
        stage('3. CTO Approval') {
            steps {
                timeout(time: 1, unit: 'HOURS') { 
                    input message: "Approve deployment of version ${env.IMAGE_TAG}?",
                          ok: 'Proceed to Update Git',
                          submitter: 'cto'
                }
            }
        }
        
        // --- Stage 4: Update Manifest (Dùng quyền Repository) ---
        stage('4. Update Manifest in Git') {
            steps {
                script {
                    // CHỈ DÙNG ID CỦA REPO TẠI ĐÂY
                    withCredentials([usernamePassword(credentialsId: env.REPO_CREDENTIAL_ID, usernameVariable: 'GIT_USER', passwordVariable: 'GIT_PASS')]) {
                        
                        // Cấu hình danh tính cho Bot commit
                        sh "git config user.email 'jenkins-bot@thongdev.site'"
                        sh "git config user.name 'Jenkins Bot'"
                        
                        dir('k8s') {
                            echo "INFO: Updating manifests to version ${env.IMAGE_TAG}"
                            
                            // --- CẬP NHẬT VERSION TRONG FILE YAML ---
                            
                            // Logic: Tìm dòng chứa tên image, thay thế phần sau dấu : bằng tag mới
                            // Frontend
                            sh """
                                sed -i 's|${env.FRONTEND_IMAGE}:.*|${env.FRONTEND_IMAGE}:${env.IMAGE_TAG}|g' frontend-deployment.yaml
                            """
                            
                            // Backend
                            sh """
                                sed -i 's|${env.BACKEND_IMAGE}:.*|${env.BACKEND_IMAGE}:${env.IMAGE_TAG}|g' backend-deployment.yaml
                            """
                            
                            // Kiểm tra log (tùy chọn)
                            sh "grep 'image:' *.yaml"
                            
                            // --- COMMIT VÀ PUSH ---
                            sh "git add ."
                            sh "git commit -m 'Jenkins update image to version ${env.IMAGE_TAG}'"
                            
                            // Dùng GIT_USER/GIT_PASS từ 'gitlab-repository-creds' để xác thực lệnh Push
                            sh "git push https://${GIT_USER}:${GIT_PASS}@gitlab.thongdev.site/${env.GITLAB_PROJECT_PATH}.git HEAD:refs/heads/${BRANCH_NAME}"
                        }
                    }
                }
            }
        } 
    } // End of stage
    
   // Notification
    post {
        success {
            script {
                echo "✅✅✅ PIPELINE SUCCESS ✅✅✅"
                echo "Git Manifest đã được cập nhật lên version: ${env.IMAGE_TAG}"
                echo "ArgoCD sẽ tự động đồng bộ sau vài phút."
                
                // VÍ DỤ GỬI EMAIL (Nếu cài Plugin Email Extension)
                // mail to: 'admin@thongdev.site',
                //      subject: "Deployment Success: Build #${env.BUILD_NUMBER}",
                //      body: "Code mới (${env.IMAGE_TAG}) đã được đẩy lên Git thành công. ArgoCD đang deploy."

                // VÍ DỤ GỬI SLACK (Nếu cài Plugin Slack Notification)
                // slackSend (color: '#36a64f', message: "SUCCESS: Pipeline ${env.JOB_NAME} [${env.BUILD_NUMBER}] finished successfully.")
            }
        }
        failure {
            script {
                echo "❌❌❌ PIPELINE FAILED ❌❌❌"
                echo "Có lỗi xảy ra trong quá trình Build hoặc Push."
                echo "Vui lòng kiểm tra Console Log."
                
                // mail to: 'admin@thongdev.site',
                //      subject: "Deployment FAILED: Build #${env.BUILD_NUMBER}",
                //      body: "Vui lòng kiểm tra Jenkins gấp!"
                
                // slackSend (color: '#FF0000', message: "FAILED: Pipeline ${env.JOB_NAME} [${env.BUILD_NUMBER}] encountered an error.")
            }
        }
        aborted {
            echo "⚠️ Pipeline đã bị hủy (Aborted) bởi người dùng hoặc quá thời gian chờ (Timeout)."
        }
    } // End of post
}
