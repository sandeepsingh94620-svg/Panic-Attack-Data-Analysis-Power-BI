# Panic-Attack-Data-Analysis-Power-BI
This Power BI project is designed to provide insights into **panic attacks**, their frequency, triggers, and patterns. The dashboard helps visualize trends and supports research or awareness initiatives by presenting interactive analytics on mental health data.

Link :https://app.powerbi.com/links/Aasn90mumg?ctid=e0d6db51-483a-41a8-bc9f-57219bf8811f&pbi_source=linkShare&bookmarkGuid=a8fdeeeb-cc27-4e42-8777-b010caa45058

💻 Technologies Used
• 📊 Power BI Dashboard
• 🔄 Power Query (Data Cleaning & Transformation)
• 🎨 Canva (Images & Background Design)
• 🧮 DAX (KPIs & Calculations)
• 🗂️ Data Modeling

🗂️ Data Source
• 🌐 Snowflake – Used as the primary cloud-based data warehouse to store, manage, and to structured query.

# Dax Calculations
"Age Group IF = if('PANIC_ATTACK_DATA'[AGE]<=17,""Child"",
                    if('PANIC_ATTACK_DATA'[AGE]<=24,""Adolescent"",
                            if('PANIC_ATTACK_DATA'[AGE]<=64,""Adult"",""Senior"")
                    )
)"
"Age Group Switch = SWITCH(true(),'PANIC_ATTACK_DATA'[AGE]<=17,""Child"",'PANIC_ATTACK_DATA'[AGE]<=24,""Adolescent"",
'PANIC_ATTACK_DATA'[AGE]<=64,""Adult"",""Senior"") "
% Patients Dizziness = DIVIDE(COUNTROWS(FILTER('PANIC_ATTACK_DATA','PANIC_ATTACK_DATA'[DIZZINESS]=true())),COUNTROWS('PANIC_ATTACK_DATA'),0) * 100

