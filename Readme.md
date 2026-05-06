# Prometheus

![alt text](prometheus.svg)

Reference: https://prometheus.io/download/

### setup
* Create EC2 Instance & Login to the instance.
```
switch to root				  : sudo su -
Move to installation directory: cd /opt

```
* Downlaod Prometheus, Extract tar file and Rename directory if required 
```
Download Prometheus: wget https://github.com/prometheus/prometheus/releases/download/v3.10.0/prometheus-3.10.0.linux-amd64.tar.gz

tar -xf prometheus-3.10.0.linux-amd64.tar.gz
   
mv prometheus-3.10.0.linux-amd64 prometheus
```

* Create systemctl service and paste the below conent 
```
vim /etc/systemd/system/prometheus.service
```
```
[Unit]
Description=Prometheus Server

[Service]
ExecStart=/opt/prometheus/prometheus --config.file=/opt/prometheus/prometheus.yml

[Install]
WantedBy=multi-user.target
```
* Start service:
```
systemctl daemon-reload
systemctl start prometheus
systemctl enable prometheus
systemctl status prometheus
```
* check port of prometheus using 
```
netstat -lntp
Prometheus runs on port: 9090
```
* Access Prometheus
```
http://<EC2-IP>:9090
```
