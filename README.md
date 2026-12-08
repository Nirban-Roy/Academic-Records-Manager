<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:614385,100:516395&height=180&section=header&text=Academic%20Records%20Manager&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Records%20and%20performance%20charts%20in%20Python&descAlignY=58" alt="Academic Records Manager" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/Academic-Records-Manager/)**

</div>

A menu-driven program that manages a college's records using CSV files.

## ✨ Features

| | |
|---|---|
| 🧑‍🎓 **Students** | Create, update, remove and report cards |
| 📚 **Courses** | Performance and statistics |
| 👥 **Batches and departments** | Lists and performance |
| 📝 **Examinations** | Enter marks and review |
| 📊 **Charts** | Pie, line and scatter plots |

## 🔄 How it works

```mermaid
flowchart TD
    A(["main.py menu"]):::input --> B["Student, course, batch,<br/>department, exam modules"]:::process
    B <--> S[("student.csv")]:::data
    B <--> C[("course.csv")]:::data
    B <--> T[("batch.csv")]:::data
    B <--> D[("department.csv")]:::data
    B --> E[/"Reports and charts"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
pip install matplotlib
python main.py
```

## 🗂️ Directory structure

```text
Academic-Records-Manager/
├── batch.csv
├── batch.py
├── course.csv
├── course.py
├── department.csv
├── department.py
├── examination.py
├── index.html
├── main.py
├── student.csv
└── student.py
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
