# RippleWealth – AI-Driven Investment Risk Intelligence Platform
Pace University – MS in Computer Science Capstone (CS691)

***

## Project Description

### Project Overview
The RippleWealth platform is an AI-driven investment risk intelligence system designed to detect early risk signals from real-world disruption events — including weather incidents, supply chain delays, labor strikes, and logistics disturbances — before they are reflected in stock prices. The primary objective of the platform is to move beyond reactive price-based analysis and instead provide anticipatory, data-driven portfolio risk insights.

RippleWealth uses a multi-agent AI architecture and Large Language Model (LLM)–based causal reasoning to trace how small external events can propagate across industries and impact publicly traded companies and investor portfolios. The system delivers explainable insights through interactive Knowledge Graph visualizations and portfolio risk metrics, enabling users to understand, evaluate, and proactively manage their investment risk exposure.

### Key Features

The key features of the RippleWealth platform include:

* **Early disruption signal detection:** Monitors non-financial real-world events such as weather, logistics, and labor news as early risk indicators.

* **AI-based causal chain analysis:** Uses multi-agent AI and LLM reasoning to simulate how disruption events cascade across industries and companies.

* **Portfolio risk exposure mapping:** Connects detected events directly to affected companies and user portfolios.

* **Interactive Knowledge Graph visualization:** Displays event-to-company-to-portfolio relationships in an explainable visual format.

* **Risk metrics and stress testing:** Calculates risk indicators such as Value-at-Risk (VaR) and supports scenario-based portfolio stress analysis.

* **Explainable AI insights:** Provides transparent reasoning paths instead of black-box predictions.

***

## Team Members

<table style="width:100%" border="0" cellspacing="0" cellpadding="10">
  <tr>
    <td align="center" valign="center">
      <img src="https://raw.githubusercontent.com/SharvaniKadarla/RippleWealth/main/TeamPhotos/sharvanikadarla.jpeg" width="250"><br />
      <b>Sharvani Kadarla</b><br />
      <i>Project Manager & Software Developer</i><br />
      <a href="mailto:student pace email id">sk10362n@pace.edu</a>
    </td>
    <td align="center" valign="center">
      <img src="https://raw.githubusercontent.com/SharvaniKadarla/RippleWealth/main/TeamPhotos/deepalisawant.jpeg" width="250"><br />
      <b>Deepali Sawant</b><br />
      <i>Frontend & Visualization Engineer</i><br />
      <a href="mailto:student pace email id">ds83110n@pace.edu</a>
    </td>
  </tr>

  <tr>
    <td align="center" valign="center">
      <img src="https://raw.githubusercontent.com/SharvaniKadarla/RippleWealth/main/TeamPhotos/jaisheel.jpeg" width="250"><br />
      <b>Jai Sheel Bhasker Paladugu</b><br />
      <i>AI / Machine Learning Engineer</i><br />
      <a href="mailto:student pace email id">jp03982n@pace.edu</a>
    </td>
    <td align="center" valign="center">
      <img src="https://raw.githubusercontent.com/SharvaniKadarla/RippleWealth/main/TeamPhotos/ashishreddy.jpeg" width="250"><br />
      <b>Ashish Reddy Majjigapu</b><br />
      <i>Backend & Data Engineering Lead</i><br />
      <a href="mailto:student pace email id">am37448n@pace.edu</a>
    </td>
  </tr>
</table>


***

## Project Design

The RippleWealth web application will be implemented as an end-to-end system for portfolio risk analysis and event impact modeling. First, financial, market, and event datasets will be collected, cleaned, and stored in structured databases. The backend, developed with FastAPI, will handle data access, risk calculations, and scenario simulations, ensuring scalability and performance. The AI and analytics layer will construct causal graphs to model butterfly-effect propagation of events across companies and sectors, and employ AI models along with LLMs to generate explainable insights for portfolio management. Finally, the frontend layer, built using Streamlit or web frameworks, will provide interactive dashboards, visualizations of portfolio risk, and knowledge graph representations of event impact, enabling users to make informed decisions. The system will be fully integrated, allowing smooth data flow from ingestion to visualization, with a modular design for maintainability and extensibility.

### 1. System Architecture Diagram

![System Architecture](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Diagrams/System%20Architecture%20Diagram.png)

### 2. Context Diagram

![Context Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Diagrams/Context%20Diagram.png)

### 3. Sequence Diagram

![Sequence Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Diagrams/Sequence%20Diagram.png)

### 4. State Diagram

![State Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Diagrams/State%20Diagram.png)

### 5. Database Schema Diagram

![Database Schema](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Diagrams/Database%20Schema%20Diagram.png)

***

### Languages and Tools

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original-wordmark.svg" title="Python" alt="Python" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original-wordmark.svg" title="FastAPI" alt="FastAPI" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/neo4j/neo4j-original-wordmark.svg" title="Neo4j" alt="Neo4j" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vscode/vscode-original-wordmark.svg" title="Visual Studio Code" alt="Visual Studio Code" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original-wordmark.svg" title="MySQL" alt="MySQL" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original-wordmark.svg" title="PostgreSQL" alt="PostgreSQL" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postman/postman-original-wordmark.svg" title="Postman" alt="Postman" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlalchemy/sqlalchemy-original-wordmark.svg" title="sqlalchemy" alt="sqlalchemy" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original-wordmark.svg" title="Git" alt="Git" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original-wordmark.svg" title="GitHub" alt="GitHub" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" title="javascript" alt="javascript" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original-wordmark.svg" title="react" alt="react" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original-wordmark.svg" title="html5" alt="html5" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original-wordmark.svg" title="css3" alt="css3" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vite/vite-original-wordmark.svg" title="vite" alt="vite" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pandas/pandas-original-wordmark.svg" title="pandas" alt="pandas" width="120" height="120"/>&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original-wordmark.svg" title="Jira" alt="Jira" width="120" height="120"/>&nbsp;


***

## RippleWealth Final Application Artifacts


### Final MVP Demo

[Watch Project Name MVP Demo](https://youtu.be/kTGQj9Y4vWo?si=HbqMUV6RYidhvgRp)

### Application Manuals

#### Deployment Manual

[View Deployment Manual](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/Deployment%20Manual/RippleWealth%20Deployment%20Manual.pdf) | [View Deployment Manual as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/Deployment%20Manual/RippleWealth%20Deployment%20Manual.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/Deployment%20Manual/RippleWealth%20Deployment%20Manual.docx">Download Deployment Manual as Word Document</a>

#### API Documentation

[View API Documentation](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/API%20Documentation/API%20Documentation.pdf) | [View API Documentation as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/API%20Documentation/API%20Documentation.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/API%20Documentation/API%20Documentation.docx">Download API Documentation as Word Document</a>

#### RippleWealth Technical Paper

[View Technical Paper as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/Technical%20Paper/RippleWealth%20Technical%20Paper.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Application%20Artifacts/Technical%20Paper/RippleWealth%20Technical%20Paper.docx">Download Technical Paper as Word Document</a>


***


## CS691 - Spring 2026 Deliverables

### Presentations (Sprint Reviews)

#### Sprint 0
**Dates:** Jan 28, 2026 - Feb 17, 2026

1. [Watch Deliverable 1 Presentation Video](https://youtu.be/Ge0O40eYzMI?si=P4-2cxFwSmFo7wt1) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/tree/main/ProjectDocs/Sprint%200/Presentation%20Video%20Recordings">Click here to download mp4 File</a>
<br />1a. [View Deliverable 1 Presentation Slides as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%200/Sprint%200%20Deliverable%201%20Presentation.pdf)
<br />1b. <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%200/Sprint%200%20Deliverable%201%20Presentation.pptx">Download Deliverable 1 Presentation Slides as PowerPoint</a>


#### Sprint 1
**Dates:** Feb 24, 2026 - Mar 10, 2026

2. [Watch Deliverable 2 Presentation Video - Part 1](https://youtu.be/oQm7FK7DykU?si=wnFr_GEGWOFQJ0jn) | [Watch Deliverable 2 Presentation Video - Part 2](https://youtu.be/BOZpqIWgh-U?si=5F3SBgQHPlXt1VoC) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/tree/main/ProjectDocs/Sprint%201/Presentation%20Video%20Recordings">Click here to download mp4 File</a>
<br />2a. [View Deliverable 2 Presentation Slides as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%201/Sprint%201%20Deliverable%202%20Presentation.pdf)
<br />2b. <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%201/Sprint%201%20Deliverable%202%20Presentation.pptx">Download Deliverable 2 Presentation Slides as PowerPoint</a>
<br />2c. [Watch Demo 1](https://youtu.be/yInxworvy0k?si=pIZasoWotLHfMyUg) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%201/RippleWealth%20-%20Sprint%201%20Live%20Application%20Demo.mp4">Click here to download mp4 File</a>


#### Sprint 2
**Dates:** Mar 11, 2026 - Apr 08, 2026

3. [Watch Deliverable 3 Presentation Video](https://youtu.be/LSzONA_efdw?si=wn9gwky9RLGOSJhr) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/tree/main/ProjectDocs/Sprint%202/Presentation%20Video%20Recordings">Click here to download mp4 File</a>
<br />3a. [View Deliverable 3 Presentation Slides as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%202/Sprint%202%20Deliverable%203%20Presentation.pdf)
<br />3b. <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%202/Sprint%202%20Deliverable%203%20Presentation.pptx">Download Deliverable 3 Presentation Slides as PowerPoint</a>
<br />3c. [View Technical Paper as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Technical%20Paper/RippleWealth%20Technical%20Paper.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Technical%20Paper/RippleWealth%20Technical%20Paper.docx">Download Technical Paper as Word Document</a>
<br />3d. [Watch Demo 2](https://youtu.be/PWIyrmAx1Qg?si=6Px22JkTIKns8CEd) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%202/RippleWealth%20-%20Sprint%202%20Live%20Application%20Demo.mp4">Click here to download mp4 File</a>


#### Sprint 3
**Dates:** Apr 08, 2026 - May 06, 2026

4. [Watch Deliverable 4 Presentation Video](https://youtu.be/4VEbwIzPlLQ) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/tree/main/ProjectDocs/Sprint%203/Presentation%20Video%20Recordings">Click here to download mp4 File</a>
<br />4a. [View Deliverable 4 Presentation Slides as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Sprint%203%20Deliverable%204%20Presentation.pdf)
<br />4b. <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Sprint%203%20Deliverable%204%20Presentation.pptx">Download Deliverable 4 Presentation Slides as PowerPoint</a>
<br />4c. [Watch MVP Demo](https://youtu.be/kTGQj9Y4vWo?si=HbqMUV6RYidhvgRp) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/RippleWealth%20-%20Sprint%203%20Live%20Application%20Demo-Final%20MVP%20Demo.mp4">Click here to download mp4 File</a>

### Sprint Burndown Charts and Completed Tasks

1. [Sprint 0 - Deliverable 1 Completed Tasks](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Sprint%20Burndown%20Charts%20and%20Completed%20Tasks/Sprint%200%20Completed%20Tasks.pdf)
2. [Sprint 1 - Deliverable 2 Burndown Chart and Completed Tasks](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Sprint%20Burndown%20Charts%20and%20Completed%20Tasks/Sprint%201%20Burndown%20Chart%20and%20Completed%20Tasks.pdf)
3. [Sprint 2 - Deliverable 3 Burndown Chart and Completed Tasks](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Sprint%20Burndown%20Charts%20and%20Completed%20Tasks/Sprint%202%20Burndown%20Chart%20and%20Completed%20Tasks.pdf)
4. [Sprint 3 - Deliverable 4 Burndown Chart and Completed Tasks](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Sprint%20Burndown%20Charts%20and%20Completed%20Tasks/Sprint%203%20Burndown%20Chart%20and%20Completed%20Tasks.pdf)

### Retrospectives

1. [Sprint 0 Retrospective](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Retrospective/Sprint%200%20Retrospective.pdf)
2. [Sprint 1 Retrospective](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Retrospective/Sprint%201%20Retrospective.pdf)
3. [Sprint 2 Retrospective](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Retrospective/Sprint%202%20Retrospective.pdf)
4. [Sprint 3 Retrospective](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Retrospective/Sprint%203%20Retrospective.pdf)

### Team Working Agreement

[Team Working Agreement as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%200/Team%20Working%20Agreement.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%200/Team%20Working%20Agreement.docx">Download Team Working Agreement as Word Document</a>


***

### Diagrams

[System Architecture Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Diagrams/System%20Architecture%20Diagram.png) | [Sequence Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Diagrams/Sequence%20Diagram.png) | [Context Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Diagrams/Context%20Diagram.png) | [State Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Diagrams/State%20Diagram.png) | [Database Schema Diagram](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Diagrams/Database%20Schema%20Diagram.png)

***


## Additional Project Artifacts

### Product Personas
[Persona 1 - Ethan Miller](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Persona%201.pdf)
<br/>
[Persona 2 - Sophia Chen](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Persona%202.pdf)
<br/>
[Persona 3 - Carlos Ramirez](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Sprint%203/Persona%203.pdf)


### User Stories

[View User Stories Spreadsheet as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/User%20Stories/User%20Stories.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/User%20Stories/User%20Stories.csv">Download User Stories as Excel Workbook</a>

### Acceptance Criteria
[View Acceptance Criteria as PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Acceptance%20Criteria/Acceptance%20Criteria.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Acceptance%20Criteria/Acceptance%20Criteria.xlsx">Download Acceptance Criteria as Excel Workbook</a>

### Application Test Cases
[View Test Cases PDF](https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Test%20Cases/Test%20Cases.pdf) | <a id="raw-url" href="https://github.com/SharvaniKadarla/RippleWealth/blob/main/ProjectDocs/Artifacts/Additional%20Project%20Artifacts/Test%20Cases/Test%20Cases.xlsx">Download Test Cases as Excel Workbook</a>