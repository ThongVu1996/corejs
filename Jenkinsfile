pipeline {
    agent any

    environment {
        // --- 1. CẤU HÌNH HARBOR (QUAN TRỌNG) ---
        HARBOR_DOMAIN       = "harbor.thongdev.site"
        
        // 🔥 TÊN PROJECT TRÊN HARBOR (ĐÃ SỬA) 🔥
        HARBOR_PROJECT      = "argocd-harbor"

        // Tên gói Helm Chart (đặt tên gì cũng được)
        HELM_CHART_NAME     = "corejs-chart"

        // Thông tin Git (Để checkout code)
        GITLAB_PROJECT_PATH = 'tonylab/corejs'

        // --- 2. VERSIONING ---
        // Version động cho Docker Image: v1, v2, v3...
        BUILD_VERSION       = "v${env.BUILD_NUMBER}"
        
        // Version cho Helm Chart (Bắt buộc format x.y.z): 0.1.1, 0.1.2...
        CHART_VERSION       = "0.1.${env.BUILD_NUMBER}"

        // --- 3. CREDENTIALS ---
        // ID user/pass đăng nhập Harbor (Tạo trong Jenkins)
        HARBOR_CREDS_ID   = 'harbor-registry-creds'
        
        // ID user/pass Git (để checkout code)
        REPO_CREDS_ID       = 'gitlab-repository-creds'

        // --- 4. THƯ MỤC LÀM VIỆC ---
        SOURCE_HELM_DIR     = "helm"
        BUILD_HELM_DIR      = "helm_build_area"
    }

    stages {
        // --- Stage 1: Lấy Code về ---
        stage('1. Checkout Code') {
            steps {
                cleanWs() // Dọn dẹp workspace
                checkout scm
                echo "✅ Code checked out from GitLab."
            }
        }

        // --- Stage 2: Build & Push Docker Images ---
        stage('2. Build & Push Docker Images') {
            steps {
                script {
                    echo "🚀 Building Docker Images version: ${BUILD_VERSION}..."
                    
                    // Login vào Harbor
                    withCredentials([usernamePassword(credentialsId: HARBOR_CREDS_ID, usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                         sh 'echo $PASS | docker login ${HARBOR_DOMAIN} -u $USER --password-stdin'
                    }

                    // --- Build Frontend ---
                    // Image: harbor.thongdev.site/argocd-harbor/frontend:v...
                    dir('frontend') {
                        sh "docker build -t ${HARBOR_DOMAIN}/${HARBOR_PROJECT}/frontend:${BUILD_VERSION} ."
                        sh "docker push ${HARBOR_DOMAIN}/${HARBOR_PROJECT}/frontend:${BUILD_VERSION}"
                    }

                    // --- Build Backend ---
                    // Image: harbor.thongdev.site/argocd-harbor/backend:v...
                    dir('CoreAPI') { // Lưu ý: Đảm bảo tên thư mục backend đúng với git của bạn
                        sh "docker build -t ${HARBOR_DOMAIN}/${HARBOR_PROJECT}/backend:${BUILD_VERSION} ."
                        sh "docker push ${HARBOR_DOMAIN}/${HARBOR_PROJECT}/backend:${BUILD_VERSION}"
                    }
                    
                    echo "✅ Images frontend & backend đã được đẩy lên project ${HARBOR_PROJECT}"
                }
            }
        }

        // --- Stage 3: Package & Publish Helm Chart (Thay thế cho bước Update Manifest cũ) ---
        stage('3. Package & Push Helm Chart') {
            steps {
                script {
                    echo "📦 Packaging Helm Chart version: ${CHART_VERSION}..."
                    
                    // Login Helm vào Harbor (OCI)
                    withCredentials([usernamePassword(credentialsId: HARBOR_CREDS_ID, usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                         sh 'echo $PASS | helm registry login ${HARBOR_DOMAIN} -u $USER --password-stdin'
                    }
                    
                    // Chuẩn bị thư mục build sạch
                    sh "rm -rf ${BUILD_HELM_DIR} && mkdir ${BUILD_HELM_DIR}"
                    
                    dir("${BUILD_HELM_DIR}") {
                        // 1. Copy code Helm gốc ra đây để xử lý
                        sh "cp -r ../${SOURCE_HELM_DIR}/* ."
                        
                        // 2. Sửa tag trong values.yaml thành version mới vừa build
                        // Logic: Tìm dòng tag: "latest" và đổi thành tag: "v..."
                        sh "sed -i 's|tag: \"latest\"|tag: \"${BUILD_VERSION}\"|g' values.yaml"
                        
                        // 3. Đóng gói Chart thành file .tgz
                        sh "helm package . --version ${CHART_VERSION} --app-version ${BUILD_VERSION}"
                        
                        // 4. Đẩy gói Chart lên Harbor (vào cùng project argocd-harbor)
                        sh "helm push \$(ls *.tgz) oci://${HARBOR_DOMAIN}/${HARBOR_PROJECT}"
                    }
                    
                    // Logout an toàn
                    sh "helm registry logout ${HARBOR_DOMAIN}"
                }
            }
        }
    }

    // --- Notification (Giữ nguyên logic thông báo của bạn) ---
    post {
        success {
            script {
                echo "✅✅✅ PIPELINE SUCCESS ✅✅✅"
                echo "Artifacts (Images & Chart) version ${BUILD_VERSION} đã sẵn sàng trên Harbor."
                echo "ArgoCD sẽ tự động phát hiện version mới và đồng bộ."
                
                // VÍ DỤ GỬI EMAIL (Nếu cài Plugin Email Extension)
                // mail to: 'admin@thongdev.site',
                //      subject: "Deployment Success: Build #${env.BUILD_NUMBER}",
                //      body: "Version ${BUILD_VERSION} đã lên Harbor project ${HARBOR_PROJECT}."
            }
        }
        failure {
            script {
                echo "❌❌❌ PIPELINE FAILED ❌❌❌"
                echo "Có lỗi xảy ra. Vui lòng kiểm tra Console Log."
            }
        }
        aborted {
            echo "⚠️ Pipeline đã bị hủy (Aborted)."
        }
    }
}
