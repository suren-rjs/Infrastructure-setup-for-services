# Kubernetes Service Connection Guide (Distributed Services)

This document contains the connection details for accessing your services running in Minikube via your Tailscale IP.

## Infrastructure Summary
- **Server IP (Tailscale):** `100.76.67.76`
- **Namespace:** `distributed-services`
- **Kubernetes Node:** `minikube` (`192.168.49.2`)

---

## 1. MSSQL (Database)
- **Service Name:** `mssql`
- **External Port:** `30216`
- **Internal Port:** `1433`
- **Credentials:**
  - **User:** `sa`
  - **Password:** `P@ssw0rd1234`

### JDBC Connection String
```text
jdbc:sqlserver://100.76.67.76:30216;databaseName=master;user=sa;password=P@ssw0rd1234;encrypt=false;trustServerCertificate=true;loginTimeout=30;
```

### ADO.NET Connection String
```text
Server=100.76.67.76,30216;Initial Catalog=master;User ID=sa;Password=P@ssw0rd1234;Encrypt=False;TrustServerCertificate=True;
```

---

## 2. Redis (Cache)
- **Service Name:** `redis`
- **External Port:** `30217`
- **Internal Port:** `6379`

### Spring Boot Config
```properties
spring.data.redis.host=100.76.67.76
spring.data.redis.port=30217
```

---

## 3. Kafka (Messaging)
- **Service Name:** `kafka-svc`
- **External Port:** `30218`
- **Internal Port:** `30218` (External Listener)

### Spring Boot Config
```properties
spring.kafka.bootstrap-servers=100.76.67.76:30218
```

---

## 4. Zipkin (Tracing)
- **Service Name:** `zipkin-svc`
- **External Port:** `30219`
- **Internal Port:** `9411`

### Web UI
- URL: [http://100.76.67.76:30219](http://100.76.67.76:30219)

### Spring Boot Config
```properties
management.zipkin.tracing.endpoint=http://100.76.67.76:30219/api/v2/spans
```

---

## Connectivity Management (Fedora Host)

### Start Proxies (Background)
Create a script `start-proxy.sh`:
```bash
#!/bin/bash
IP="100.76.67.76"
NS="distributed-services"

echo "Starting K8s Proxies on $IP..."

sudo pkill -f "kubectl port-forward"

nohup kubectl port-forward --address $IP svc/mssql -n $NS 30216:1433 > /dev/null 2>&1 &
nohup kubectl port-forward --address $IP svc/redis -n $NS 30217:6379 > /dev/null 2>&1 &
nohup kubectl port-forward --address $IP svc/kafka-svc -n $NS 30218:30218 > /dev/null 2>&1 &
nohup kubectl port-forward --address $IP svc/zipkin-svc -n $NS 30219:9411 > /dev/null 2>&1 &

echo "Done. Services are alive in the background."
```

### Troubleshooting
- **Connection Refused:** Ensure the `kubectl port-forward` process is alive (`ps aux | grep port-forward`).
- **Prelogin Error:** Restart the port-forward script to clear stale connections.
- **Firewall:** Ensure Fedora allows traffic on the **30000-32767** range:
  `sudo ufw allow 30000:32767/tcp`
