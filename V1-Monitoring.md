* **Metrics:** AWS CloudWatch (CPU, Memory, Disk I/O)
* **Logging:**
    * App Log: EC2 내부 저장 후 CloudWatch Logs Agent로 수집
    * Access Log: S3 아카이빙
* **Alerting:**
    * CPU 80% 이상 5분 지속 시 Discord/Slack 알림
    * 5xx 에러 발생 시 즉시 알림