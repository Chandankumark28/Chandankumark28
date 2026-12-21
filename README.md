<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Chandan Kumar K — ML & Deep Learning · Backend & Monitoring Systems · Data Analytics" src="assets/banner-light.svg" width="100%">
</picture>

<a href="https://github.com/Chandankumark28">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=17&duration=2600&pause=900&color=14B8A6&center=true&vCenter=true&width=640&lines=Training+CNNs+and+Siamese+networks+on+real+images;Building+monitoring+%26+alerting+backends+with+FastAPI;Detecting+network+intrusions+with+ML;Open+to+entry-level+roles+%E2%80%94+say+hi+below" alt="What I'm working on">
</a>

<br>

<a href="https://www.linkedin.com/in/chandank28/"><img src="https://img.shields.io/badge/LinkedIn-0B0B0C?style=for-the-badge&logo=linkedin&logoColor=14B8A6" alt="LinkedIn"></a>
<a href="mailto:chandankumarkck28@gmail.com"><img src="https://img.shields.io/badge/Email-0B0B0C?style=for-the-badge&logo=gmail&logoColor=F59E0B" alt="Email"></a>
<a href="https://github.com/Chandankumark28?tab=repositories"><img src="https://img.shields.io/badge/Repositories-0B0B0C?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>

</div>

---

### <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=1200&pause=600000&color=14B8A6&vCenter=true&repeat=false&width=360&height=36&lines=%24+cat+about.md" alt="$ cat about.md" height="36">

I'm a **B.Tech Computer Science** graduate from **Presidency University, Bengaluru**. I build deep learning models for images, from biometrics to plant disease, and the backend systems that watch servers, websites and networks. I've published work at an **IEEE international conference** and in **IJISAE**.

I've interned at **Bharat Electronics Ltd**, where I built finger-vein biometric authentication with Siamese networks, and at **Dyashin Technosoft**, where I worked on SQL analysis and Power BI dashboards.

<table>
<tr>
<td width="33%" valign="top">

**🔭 Researching**<br>
Vision models for biometrics and plant-disease diagnosis

</td>
<td width="33%" valign="top">

**🌱 Learning**<br>
MLOps, observability (Prometheus, Grafana, ELK) and Kubernetes

</td>
<td width="33%" valign="top">

**🛠️ Building**<br>
Monitoring, security and ML-powered web apps with FastAPI + React

</td>
</tr>
</table>

---

### <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=1200&pause=600000&color=14B8A6&vCenter=true&repeat=false&width=360&height=36&lines=%24+ls+%7E%2Fwork" alt="$ ls ~/work" height="36"><br><sub>click a project to open it</sub>

<details>
<summary><b>📡 PulseWatch</b> · Linux server health monitoring and alerting</summary>
<br>

A psutil agent on each server pushes CPU, memory, disk and network metrics to a FastAPI backend. Rules turn them into alerts, and a React dashboard shows the fleet live. It also exports to Prometheus/Grafana, Nagios and ELK, and runs on Kubernetes.

```mermaid
flowchart LR
    A[psutil agent] -->|metrics| B[FastAPI API]
    B --> C[(Database)]
    B --> D{Alert rules}
    D -->|breach| E[Notifications]
    C --> F[React dashboard]
    B -.-> G[Prometheus / Grafana / ELK]
```

`Python` `FastAPI` `React` `Prometheus` `Kubernetes` · [repo](https://github.com/Chandankumark28/linux-server-health-monitor)
</details>

<details>
<summary><b>🛡️ Network Intrusion Detection</b> · threat prediction on CICIDS2017</summary>
<br>

Classifies network flows as benign or as an attack type. A Random Forest and a TensorFlow neural network were trained on CICIDS2017 and served through FastAPI. Predictions are stored in PostgreSQL and shown on a web dashboard. Everything runs in Docker.

```mermaid
flowchart LR
    A[Network flow features] --> B[FastAPI /predict]
    B --> C{Model}
    C --> D[Random Forest]
    C --> E[TensorFlow NN]
    D --> F[Label + confidence]
    E --> F
    F --> G[(PostgreSQL)] --> H[Dashboard]
```

`Python` `scikit-learn` `TensorFlow` `PostgreSQL` `Docker` · [repo](https://github.com/Chandankumark28/network-intrusion-detection)
</details>

<details>
<summary><b>🖐️ Finger Vein Authentication</b> · Siamese networks at Bharat Electronics Ltd (IJISAE, accepted)</summary>
<br>

Verifies a person from their finger-vein pattern. Images are preprocessed with OpenCV, a CNN extracts features, and a Siamese network compares two samples by Euclidean distance. The model was evaluated with SSIM and confusion matrices.

```mermaid
flowchart LR
    A[Vein image A] --> C[Shared CNN encoder]
    B[Vein image B] --> C
    C --> D[Embedding A]
    C --> E[Embedding B]
    D --> F{Euclidean distance}
    E --> F
    F -->|below threshold| G[Same person]
    F -->|above threshold| H[Different person]
```

`Python` `TensorFlow` `OpenCV` `Siamese networks` · [repo](https://github.com/Chandankumark28/FINGER-VEIN-AUTHENTICATION-)
</details>

<details>
<summary><b>🌡️ Thermal Emotion Recognition</b> · emotions from facial and palm heat patterns</summary>
<br>

Classifies seven emotions from thermal images of the face and palm. It reads blood-flow and heat changes instead of visible expressions. The project covers augmentation and normalisation, CNN training, and an automated inference pipeline.

`Python` `TensorFlow` `Keras` `CNN` · [repo](https://github.com/Chandankumark28/Emotion-Recognition-Through-Thermal-blood-flow-Patterns)
</details>

<details>
<summary><b>🥭 Mango Leaf Disease Diagnosis</b> · optimised Vision Transformer (IEEE international conference)</summary>
<br>

Multi-class classification of mango leaf diseases versus healthy leaves, using CNNs and an optimised Vision Transformer. Evaluated with accuracy, precision, recall, F1 and confusion matrices.

`Python` `TensorFlow` `ViT` `OpenCV`
</details>

<details>
<summary><b>🌐 More projects</b> · uptime monitoring, civic reporting, resume screening</summary>
<br>

- **[Uptime Sentinel](https://github.com/Chandankumark28/uptime-sentinel)**: website uptime, SSL certificate and incident monitoring with FastAPI + React, a Nagios plugin, ELK/Grafana and cloud integrations
- **[AquaWatch](https://github.com/Chandankumark28/civic-water-issue-reporting-system)**: citizens report water issues on a Leaflet map; React + Django REST with JWT auth
- **[Resume Screening System](https://github.com/Chandankumark28/resume-screening-system)**: ranks resumes and recommends jobs with scikit-learn, TensorFlow and PyTorch behind Django REST / FastAPI
- **[Node Editor](https://github.com/Chandankumark28/NODE-EDITOR)**: a browser-based node graph editor
</details>

---

### <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=1200&pause=600000&color=14B8A6&vCenter=true&repeat=false&width=360&height=36&lines=%24+stack+--list" alt="$ stack --list" height="36">

<table>
<tr><td><b>Languages</b></td><td><img src="https://skillicons.dev/icons?i=python,js,html,css&theme=dark" height="40" alt="Python, JavaScript, HTML, CSS"></td></tr>
<tr><td><b>ML &amp; Deep Learning</b></td><td><img src="https://skillicons.dev/icons?i=tensorflow,pytorch,sklearn,opencv&theme=dark" height="40" alt="TensorFlow, PyTorch, scikit-learn, OpenCV">
<br>
<img src="https://img.shields.io/badge/Keras-0B0B0C?style=flat-square&logo=keras&logoColor=D00000" alt="Keras">
<img src="https://img.shields.io/badge/NumPy-0B0B0C?style=flat-square&logo=numpy&logoColor=4DABCF" alt="NumPy">
<img src="https://img.shields.io/badge/Pandas-0B0B0C?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
<img src="https://img.shields.io/badge/Siamese_Networks-0B0B0C?style=flat-square" alt="Siamese Networks">
<img src="https://img.shields.io/badge/Vision_Transformers-0B0B0C?style=flat-square" alt="Vision Transformers">
</td></tr>
<tr><td><b>Backend &amp; Web</b></td><td><img src="https://skillicons.dev/icons?i=fastapi,django,react,postgres,mysql&theme=dark" height="40" alt="FastAPI, Django, React, PostgreSQL, MySQL"></td></tr>
<tr><td><b>Monitoring &amp; DevOps</b></td><td><img src="https://skillicons.dev/icons?i=docker,kubernetes,prometheus,grafana,linux&theme=dark" height="40" alt="Docker, Kubernetes, Prometheus, Grafana, Linux">
<br>
<img src="https://img.shields.io/badge/ELK_Stack-0B0B0C?style=flat-square&logo=elasticstack&logoColor=00BFB3" alt="ELK Stack">
<img src="https://img.shields.io/badge/Nagios-0B0B0C?style=flat-square&logo=nagios&logoColor=white" alt="Nagios">
</td></tr>
<tr><td><b>Data &amp; Analytics</b></td><td>
<img src="https://img.shields.io/badge/Power_BI-0B0B0C?style=flat-square&logo=powerbi&logoColor=F2C811" alt="Power BI">
<img src="https://img.shields.io/badge/Excel-0B0B0C?style=flat-square&logo=microsoftexcel&logoColor=217346" alt="Excel">
<img src="https://img.shields.io/badge/SQL-0B0B0C?style=flat-square&logo=mysql&logoColor=4479A1" alt="SQL">
</td></tr>
<tr><td><b>Tools</b></td><td><img src="https://skillicons.dev/icons?i=git,github,vscode&theme=dark" height="40" alt="Git, GitHub, VS Code">
<img src="https://img.shields.io/badge/Google_Colab-0B0B0C?style=flat-square&logo=googlecolab&logoColor=F9AB00" alt="Google Colab">
<img src="https://img.shields.io/badge/Jupyter-0B0B0C?style=flat-square&logo=jupyter&logoColor=F37626" alt="Jupyter">
</td></tr>
</table>

---

### <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=1200&pause=600000&color=14B8A6&vCenter=true&repeat=false&width=360&height=36&lines=%24+git+log+--graph" alt="$ git log --graph" height="36">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Chandankumark28/Chandankumark28/output/snake-dark.svg">
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/Chandankumark28/Chandankumark28/output/snake.svg" width="100%">
</picture>

---

### <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=1200&pause=600000&color=14B8A6&vCenter=true&repeat=false&width=360&height=36&lines=%24+.%2Fvisitor.sh" alt="$ ./visitor.sh" height="36"><br><sub>pick your path</sub>

<details>
<summary>🧑‍💼 <b>I'm hiring</b></summary>
<br>

I'm looking for **entry-level roles** in software engineering, ML / data science, backend or SRE / monitoring. I bring:

- Hands-on deep learning for images (CNNs, Siamese networks, Vision Transformers), with **two publications**
- Full-stack systems with FastAPI, Django and React, plus Prometheus, Grafana, ELK and Docker
- Data analysis with SQL and Power BI from my internship

📫 [Email me](mailto:chandankumarkck28@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/chandank28/).
</details>

<details>
<summary>🔬 <b>I want to collaborate on research</b></summary>
<br>

I'm interested in biometric authentication, medical and agricultural image classification, and ML for network security. If you're working on any of these, [open a discussion](https://github.com/Chandankumark28/Chandankumark28/issues/new?title=Research%20collab%3A%20&body=Hi%20Chandan%2C%20I%27m%20working%20on%20...) and tell me about it.
</details>

<details>
<summary>🤝 <b>I want to build something together</b></summary>
<br>

Have an idea for an ML model, a dashboard or a monitoring tool? [Open an issue](https://github.com/Chandankumark28/Chandankumark28/issues/new?title=Project%20idea%3A%20&body=What%20I%20want%20to%20build%3A%0A) and let's talk.
</details>

<br>

<div align="center">

<a href="https://github.com/Chandankumark28/Chandankumark28/issues/new?title=%F0%9F%91%8B%20Hi%20from%20&body=Name%3A%0AWhere%20I%20found%20you%3A%0AMessage%3A%0A"><img src="https://img.shields.io/badge/👋_Sign_the_guestbook-14B8A6?style=for-the-badge" alt="Sign the guestbook"></a>
<a href="https://github.com/Chandankumark28/Chandankumark28/issues/new?title=%E2%9D%93%20Question%3A%20&body=Ask%20me%20anything%20about%20deep%20learning%2C%20FastAPI%2C%20or%20monitoring%20systems."><img src="https://img.shields.io/badge/❓_Ask_me_anything-0B0B0C?style=for-the-badge" alt="Ask me anything"></a>

<sub>Both buttons open a pre-filled GitHub issue. I read every one.</sub>

</div>
