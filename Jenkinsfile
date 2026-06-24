pipeline {
    agent any

    // 1. 定義建置參數 (對應 Python 內的 os.environ.get)
    parameters {
        text(name: 'REDIS_INPUT', defaultValue: '', description: '請貼上 Redis 程式碼')
        string(name: 'FILE_NAME', defaultValue: 'output', description: '請輸入輸出的檔案名稱 (可不填副檔名)')
    }

    stages {
        stage('Checkout') {
            steps {
                // 從 GitHub 拉取程式碼與 Jenkinsfile
                checkout scm
            }
        }

        stage('Execute Script') {
            steps {
                // 2. 執行 Python 腳本
                // 注意：根據機器的環境，這裡可能需要改為 python3
                sh 'python3 convert.py'
            }
        }
    }

    post {
        success {
            // 3. 執行成功後，將產生的 CSV 檔案封存為 Artifact，顯示在 Jenkins UI 上供下載
            archiveArtifacts artifacts: '*.csv', allowEmptyArchive: false
        }
        always {
            // 4. 清理工作目錄，避免殘留檔案影響下次建置 (視需求決定是否啟用)
            cleanWs()
        }
    }
}
