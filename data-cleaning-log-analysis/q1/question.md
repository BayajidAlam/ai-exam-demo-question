# Project 3 – Data Cleaning & Log Analysis with grep, sed, and awk

**Goal:** Use grep, sed, and awk to clean employee data and extract insights from server logs

**Task**

1. Create the data files:

    ```bash
    mkdir -p textlab/data loglab

    cat > textlab/data/employees.csv << 'EOF'
    id,name,department,salary,status
    E001,Alice Johnson,Engineering,85000,active
    E002,Bob Smith,MARKETING,72000,active
    E003,Carol White,engineering,91000,inactive
    E004,Dave Brown,Sales,65000,active
    E005,Eve Davis,ENGINEERING,88000,active
    E006,Frank Miller,Marketing,71000,active
    E007,Grace Lee,sales,67000,inactive
    E008,Henry Wilson,Engineering,93000,active
    E009,Iris Clark,SALES,78000,active
    E010,Jack Turner,marketing,69000,inactive
    EOF

    cat > loglab/access.log << 'EOF'
    192.168.1.10 GET /api/users 200 14ms
    192.168.1.11 GET /api/orders 200 22ms
    192.168.1.12 POST /api/upload 500 891ms
    192.168.1.10 GET /api/users 200 12ms
    192.168.1.13 DELETE /api/session 200 8ms
    192.168.1.14 GET /api/reports 200 134ms
    192.168.1.12 POST /api/upload 500 903ms
    192.168.1.15 GET /api/users 200 10ms
    192.168.1.16 GET /api/orders 200 19ms
    192.168.1.10 GET /api/reports 200 128ms
    192.168.1.17 POST /api/login 200 45ms
    192.168.1.18 GET /api/users 200 11ms
    192.168.1.11 POST /api/login 401 33ms
    192.168.1.19 GET /api/orders 200 24ms
    192.168.1.12 POST /api/upload 500 1024ms
    192.168.1.20 GET /api/users 200 9ms
    192.168.1.21 GET /api/reports 200 141ms
    192.168.1.10 DELETE /api/session 200 7ms
    192.168.1.22 GET /api/users 200 13ms
    192.168.1.23 POST /api/login 200 42ms
    192.168.1.11 GET /api/orders 404 15ms
    192.168.1.24 GET /api/users 200 8ms
    192.168.1.12 POST /api/upload 500 987ms
    192.168.1.25 GET /api/reports 200 119ms
    192.168.1.14 GET /api/users 200 11ms
    192.168.1.10 POST /api/login 200 38ms
    192.168.1.26 GET /api/orders 200 21ms
    192.168.1.27 GET /api/users 200 10ms
    192.168.1.12 POST /api/upload 500 1102ms
    192.168.1.28 GET /api/reports 200 136ms
    EOF
    ```

2. **Part A – Employee Data Cleaning** using `employees.csv`:
    - Use `grep -i` to find all Engineering employees
    - Use `grep -cw` to count active and inactive employees separately
    - Use `sed` to normalize all department names to Title Case (Engineering, Marketing, Sales) and save as `textlab/data/employees_clean.csv`
    - Use `awk` on the cleaned file to:
        - Print the name and department of active employees
        - Count employees per department

3. **Part B – Log Analysis** using `loglab/access.log`:
    - Use `grep` to count total 500 errors
    - Use `grep` to find all failed login attempts

**Submit only:** `analysis-report.md` — a single markdown file with every command, its full output, and a one-sentence explanation for each result.
