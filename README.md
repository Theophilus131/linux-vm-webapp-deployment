\# Linux VM Deployment \& Web App Hosting on AWS EC2



\## 🚀 Overview



This project demonstrates how to deploy a Linux virtual machine on AWS EC2, configure networking and firewall rules, and host a simple web application accessible via the internet.



\---



\## 🧰 Technologies Used



\* AWS EC2

\* Ubuntu Linux

\* SSH

\* Python (HTTP Server)

\* UFW Firewall



\---



\## ⚙️ Step 1: Launch EC2 Instance



\* Created an Ubuntu EC2 instance on AWS

\* Configured Security Group:



&#x20; \* Port 22 (SSH)

&#x20; \* Port 8080 (Web App)



\---



\## 🔐 Step 2: Connect via SSH



```bash

ssh -i my-key.pem ubuntu@<your-public-ip>

```



\---



\## 🖥️ Step 3: Verify System



```bash

cat /etc/\*version \&\& date

ifconfig

```



\---



\## 🌐 Step 4: Deploy Web Application



```bash

mkdir myapp

cd myapp

echo "<h1>Hello from my Linux VM</h1>" > index.html

python3 -m http.server 8080

```



Access in browser:



```

http://<ubuntu@16.170.148.16>:8080

```



\---



\## 🔥 Step 5: Configure Firewall



```bash

sudo ufw allow 22

sudo ufw allow 8080

sudo ufw enable

sudo ufw status

```



\---



\## 🌍 Step 6: Public Access



\* Public IP: `16.170.148.16`

\* Web App: http://16.170.148.16:8080



\---



\## 📸 Screenshots



\### System Info



!\[System Info](screenshots/qn3-system-info.png)



\### Network Configuration



!\[Ifconfig](screenshots/qn3-ifconfig.png)



\### Server Running



!\[Server](screenshots/qn4-server-running.png)



\### Browser Output



!\[Browser](screenshots/qn4-browser.png)



\### UFW Firewall



!\[UFW](screenshots/qn5-ufw.png)



\### AWS Security Group



!\[AWS](screenshots/qn5-aws-security.png)



\---



\## ✅ Outcome



Successfully deployed and exposed a web application to the internet using AWS EC2 with proper networking and security configuration.



\---



\## 📌 Author



Theophilus Danladi Umar



"# linux-vm-webapp-deployment" 
