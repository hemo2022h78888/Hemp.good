<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Exam Model · Hypertension · Atherosclerosis · Anemia · Liver · Renal · Diabetes · Ulcer · Gallbladder</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Segoe UI', Roboto, system-ui, sans-serif;
            background: #eef2f7;
            color: #1e293b;
            padding: 20px 15px;
        }
        .exam-wrapper {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 32px;
            box-shadow: 0 20px 40px -10px rgba(0,20,40,0.25);
            overflow: hidden;
            padding: 0 0 25px 0;
        }
        /* header with timer */
        .header-timer {
            background: linear-gradient(98deg, #0b3b5c 0%, #1d5a7a 100%);
            color: white;
            padding: 18px 30px;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            border-bottom: 5px solid #f7b731;
        }
        .header-timer h1 {
            font-weight: 500;
            font-size: 1.7rem;
            letter-spacing: 0.5px;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .header-timer h1 span {
            background: #f7b731;
            color: #0b3b5c;
            font-size: 1rem;
            font-weight: 700;
            padding: 6px 16px;
            border-radius: 40px;
        }
        .timer-box {
            background: #0a1f2c;
            padding: 12px 28px;
            border-radius: 60px;
            font-size: 2.2rem;
            font-weight: 700;
            font-family: 'Courier New', monospace;
            box-shadow: 0 4px 0 #051016;
            display: flex;
            align-items: center;
            gap: 10px;
            border: 1px solid #3c7a9c;
        }
        .timer-box small {
            font-size: 1rem;
            font-weight: 300;
            opacity: 0.9;
            font-family: 'Segoe UI';
        }
        .submit-btn {
            background: #f7b731;
            border: none;
            color: #0b3b5c;
            font-weight: 700;
            font-size: 1.2rem;
            padding: 12px 30px;
            border-radius: 60px;
            cursor: pointer;
            transition: 0.15s;
            margin-left: 15px;
            border: 2px solid #e0a82b;
        }
        .submit-btn:hover {
            background: #ffce6b;
            transform: scale(1.02);
        }
        /* topics accordion */
        .topics-container {
            padding: 25px 30px 15px 30px;
        }
        .topic-card {
            background: #f9fcff;
            border-radius: 24px;
            margin-bottom: 20px;
            border: 1px solid #d9e5ed;
            overflow: hidden;
            transition: box-shadow 0.2s;
        }
        .topic-card:hover {
            box-shadow: 0 10px 20px -8px rgba(0,55,80,0.2);
        }
        .topic-title {
            background: #ecf3f9;
            padding: 18px 25px;
            font-size: 1.6rem;
            font-weight: 600;
            color: #0b3b5c;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 15px;
            border-left: 10px solid #1d7a9c;
            transition: background 0.15s;
        }
        .topic-title:hover {
            background: #ddebf5;
        }
        .topic-title .arrow {
            font-size: 2rem;
            font-weight: 300;
            color: #1d7a9c;
        }
        .topic-questions {
            padding: 10px 25px 25px 25px;
            border-top: 2px dashed #bdd3e4;
            background: #ffffff;
        }
        .hidden-section {
            display: none;
        }
        .question-block {
            margin: 24px 0 30px 0;
        }
        .q-subhead {
            font-size: 1.3rem;
            font-weight: 600;
            color: #144a66;
            border-bottom: 2px solid #f0c45a;
            padding-bottom: 6px;
            margin-bottom: 20px;
        }
        .mcq-item, .tf-item {
            background: #f4f9ff;
            padding: 12px 20px;
            margin: 8px 0;
            border-radius: 20px;
            border-left: 6px solid #5fa3c9;
        }
        .mcq-question {
            font-weight: 600;
            margin-bottom: 8px;
        }
        .mcq-options {
            display: flex;
            flex-wrap: wrap;
            gap: 20px 40px;
            margin-top: 8px;
            padding-left: 15px;
        }
        .mcq-options label {
            display: flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
        }
        .tf-options {
            display: flex;
            gap: 30px;
            margin-top: 8px;
            padding-left: 15px;
        }
        hr {
            margin: 20px 0;
            border: 1px solid #cee0eb;
        }
        .note-count {
            background: #cbe0fe;
            padding: 4px 14px;
            border-radius: 30px;
            font-size: 0.9rem;
            font-weight: 600;
        }
        footer {
            text-align: right;
            padding: 15px 30px 0;
            color: #3b5c72;
        }
        /* mobile */
        @media (max-width: 700px) {
            .header-timer {
                flex-direction: column;
                gap: 15px;
                align-items: start;
            }
            .timer-box { font-size: 1.8rem; }
        }
    </style>
</head>
<body>
<div class="exam-wrapper" id="examWrapper">
    <div class="header-timer">
        <h1>📋 INTEGRATED EXAM <span>3 HOURS</span></h1>
        <div style="display: flex; align-items: center; gap: 15px; flex-wrap: wrap;">
            <div class="timer-box" id="timerDisplay">03:00:00</div>
            <button class="submit-btn" id="forceSubmitBtn" onclick="autoSubmit()">⏱️ FINISH EXAM</button>
        </div>
    </div>

    <div class="topics-container" id="topicsContainer">
        <!-- DYNAMIC ACCORDION + ALL QUESTIONS (exactly as given, no omission) -->
    </div>
    <footer>— interactive exam, each title click reveals its questions —</footer>
</div>

<script>
        (function() {
            // ---------- complete data structure (every single question) ----------
            const examData = [
                {
                    topic: "🔹 Hyper blood pressure “hypertension”",
                    subtopics: [
                        {
                            type: "MCQs",
                            questions: [
                                { q: "What is considered normal blood pressure?", options: ["a) 140/90 mmHg","b) 130/80 mmHg","c) 120/80 mmHg","d) 150/100 mmHg"] },
                                { q: "Hypertension is often referred to as:", options: ["a) The loud killer","b) The silent killer","c) The gentle disease","d) The rapid illness"] },
                                { q: "Which of the following is NOT a symptom of high blood pressure?", options: ["a) Constant headache","b) Chest pain","c) Improved vision","d) Nose bleeding"] },
                                { q: "Systolic blood pressure is measured when:", options: ["a) The heart is at rest","b) The heart contracts and pumps blood","c) Blood is in the lungs","d) The patient sleeps"] },
                                { q: "What is the ideal abdominal circumference for women to reduce hypertension risk?", options: ["a) 100 cm","b) 80 cm","c) 75 cm","d) 65 cm"] },
                                { q: "Which hormone secreted by kidneys affects blood pressure?", options: ["a) Insulin","b) Renin","c) Dopamine","d) Glucagon"] },
                                { q: "Which of these increases blood pressure?", options: ["a) Potassium","b) Fiber","c) Nicotine","d) Water"] },
                                { q: "A stage 2 hypertension is diagnosed when systolic pressure is:", options: ["a) 120–129 mmHg","b) 130–139 mmHg","c) Less than 120 mmHg","d) 140 mmHg or more"] },
                                { q: "What should be the sodium intake for a person with severe hypertension?", options: ["a) <1000 mg","b) 3000 mg","c) 2000-3000 mg","d) 5000 mg"] },
                                { q: "Which of the following is NOT recommended for a hypertensive patient?", options: ["a) Green tea","b) Fish twice a week","c) Chips and pickles","d) Garlic"] },
                                { q: "Which vitamin acts as an antioxidant and helps in blood pressure control?", options: ["a) Vitamin K","b) Vitamin C","c) Vitamin D","d) Vitamin B12"] },
                                { q: "A diuretic helps reduce blood pressure by:", options: ["a) Increasing blood sugar","b) Removing sodium and water","c) Increasing cholesterol","d) Narrowing blood vessels"] },
                                { q: "Which of the following is high in potassium?", options: ["a) Chips","b) Pickles","c) Roasted potatoes","d) Sausages"] },
                                { q: "Which of the following does NOT directly affect blood pressure?", options: ["a) Salt","b) Stress","c) Exercise","d) Hair length"] },
                                { q: "Which of the following helps calm blood vessels and reduce hypertension?", options: ["a) Alcohol","b) Omega-3 fatty acids","c) Preserved meats","d) Cortisone"] },
                                { q: "What is the recommended sodium intake for someone with severe high blood pressure?", options: ["a) 2000–3000 mg","b) 1000–2000 mg","c) Less than 1000 mg","d) More than 3000 mg"] },
                                { q: "Which of the following increases the risk of hypertension due to abdominal obesity?", options: ["a) Increased insulin sensitivity","b) Reduced salt retention","c) Increased re-absorption of sodium","d) Decreased fluid volume"] },
                                { q: "Which of the following foods is HIGH in potassium and recommended for hypertensive patients?", options: ["a) Salted chips","b) Grapefruit","c) Cheddar cheese","d) Pickles"] },
                                { q: "Which mineral is directly proportional to extracellular fluid volume and blood pressure?", options: ["a) Potassium","b) Calcium","c) Sodium","d) Iron"] },
                                { q: "Which is NOT a recommended lifestyle change for controlling high blood pressure?", options: ["a) Reducing salt intake","b) Eating preserved meats","c) Exercising","d) Increasing fluid intake"] },
                                { q: "What natural additive can be used to enhance flavor while reducing salt intake?", options: ["a) Butter","b) Mustard","c) Lemon","d) Mayonnaise"] },
                                { q: "What is the recommended abdominal circumference for women to help manage blood pressure?", options: ["a) <75 cm","b) <87 cm","c) <90 cm","d) <100 cm"] },
                                { q: "Which of these is a benefit of physical activity in hypertensive patients?", options: ["a) Raises blood cholesterol","b) Reduces oxygen flow","c) Improves lipoprotein levels","d) Increases artery stiffness"] },
                                { q: "Which of these is NOT recommended for someone with high blood pressure?", options: ["a) Green tea","b) Smoked sausage","c) Garlic","d) Orange juice"] },
                                { q: "What is the role of diuretics in treating high blood pressure?", options: ["a) Increase sodium absorption","b) Promote fat storage","c) Reduce sodium and water in the body","d) Narrow the arteries"] }
                            ]
                        },
                        {
                            type: "True/False",
                            questions: [
                                "The systolic pressure is the pressure when the heart is resting.",
                                "A blood pressure of 180/95 mmHg is considered very high.",
                                "Smoking helps reduce blood pressure.",
                                "Potassium helps dilate small blood vessels.",
                                "Garlic is harmful for people with hypertension.",
                                "Obesity can increase the risk of hypertension.",
                                "The renin hormone helps widen blood vessels.",
                                "Blood pressure is highest when the heart is at rest.",
                                "People with hypertension should completely avoid caffeine.",
                                "High blood pressure is often diagnosed early due to obvious symptoms.",
                                "Fish oils are beneficial for heart and blood pressure.",
                                "Kidney failure can be a complication of untreated hypertension.",
                                "Measuring blood pressure should be done randomly any time of the day.",
                                "Cold soaked hibiscus can help in managing blood pressure.",
                                "The diastolic pressure is the lower number in a blood pressure reading.",
                                "Reducing table salt intake can help lower high blood pressure.",
                                "Sodium intake should be increased to help reduce hypertension.",
                                "Potassium dilates small blood vessels and helps remove sodium.",
                                "Cold soaked hibiscus is harmful for people with high blood pressure.",
                                "Diuretics help lower blood pressure by removing excess sodium and water.",
                                "A diet high in animal fats is ideal for hypertensive patients.",
                                "Eating fish rich in Omega-3 twice a week is recommended.",
                                "Green tea may help reduce blood pressure.",
                                "Processed meats like sausages are encouraged in a hypertensive diet.",
                                "Exercise helps activate blood circulation and improve heart health."
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Atherosclerosis",
                    subtopics: [
                        {
                            type: "MCQs",
                            questions: [
                                { q: "What is the primary cause of atherosclerosis?", options: ["a) Infection","b) Fatty deposits in the arteries","c) Dehydration","d) High protein intake"] },
                                { q: "Which of the following is NOT a consequence of atherosclerosis?", options: ["a) Increased vitality of the organ","b) Artery narrowing","c) Organ damage","d) Blood clots"] },
                                { q: "What can result from the rupture of a weakened artery wall?", options: ["a) Fever","b) Bleeding","c) Weight gain","d) Improved circulation"] },
                                { q: "What percent of Egyptians are affected by atherosclerosis?", options: ["a) 20%","b) 40%","c) 60%","d) 10%"] },
                                { q: "Which of the following contributes to the development of atherosclerosis?", options: ["a) Low blood pressure","b) Exercise","c) Smoking","d) High HDL levels"] },
                                { q: "What blood component should be higher to reduce atherosclerosis risk?", options: ["a) LDL","b) TG","c) HDL","d) TC"] },
                                { q: "Which vitamin deficiency can lead to excess homocysteine levels?", options: ["a) Vitamin D","b) Vitamin B6","c) Vitamin C","d) Vitamin K"] },
                                { q: "Stable angina causes artery narrowing of no more than:", options: ["a) 90%","b) 50%","c) 70%","d) 30%"] },
                                { q: "Heart infarction occurs due to:", options: ["a) Slow pulse","b) Blocked coronary artery","c) High HDL","d) Low blood sugar"] },
                                { q: "Ideal LDL level should be:", options: ["a) <200","b) >100","c) <100","d) >60"] },
                                { q: "Which test is NOT used to diagnose atherosclerosis?", options: ["a) Blood pressure test","b) CT scan","c) Lipid profile","d) ECG stress test"] },
                                { q: "Which is recommended for atherosclerosis prevention?", options: ["a) Smoking","b) Obesity","c) Exercise","d) High-fat diet"] },
                                { q: "Omega-3 fatty acids help by:", options: ["a) Increasing LDL","b) Thickening blood","c) Increasing clot formation","d) Enhancing blood fluidity"] },
                                { q: "Which fruit helps reduce atherosclerosis due to its antioxidants?", options: ["a) Banana","b) Pomegranate","c) Apple","d) Pear"] },
                                { q: "Which herb is beneficial for atherosclerosis?", options: ["a) Basil","b) Thyme","c) Nutmeg","d) Cinnamon"] },
                                { q: "What percentage of total fats should come from monounsaturated fatty acids?", options: ["a) 5–10%","b) 15–20%","c) 10–15%","d) <5%"] },
                                { q: "Cholesterol intake should not exceed:", options: ["a) 100 mg/day","b) 150 mg/day","c) 200 mg/day","d) 300 mg/day"] },
                                { q: "Which of these foods is NOT desirable for atherosclerosis patients?", options: ["a) Egg white","b) Lean fish","c) Skimmed milk","d) Shrimp"] },
                                { q: "Which of the following has 0 mg cholesterol?", options: ["a) Butter","b) Vegetable oils","c) Cheddar cheese","d) Chicken skin"] }
                            ]
                        },
                        {
                            type: "True/False",
                            questions: [
                                "Atherosclerosis only affects the heart.",
                                "LDL cholesterol contributes to plaque formation.",
                                "Fibrinogen increases blood viscosity.",
                                "High HDL is considered protective.",
                                "Stable angina occurs at rest.",
                                "Unstable angina may occur with less effort or even at rest.",
                                "A heart infarction causes permanent heart damage.",
                                "Chest pain from angina always radiates to the right arm.",
                                "CT scans are used to detect arterial blockages.",
                                "High blood pressure and diabetes are risk factors for atherosclerosis.",
                                "Omega-3 fatty acids increase blood clotting.",
                                "Water consumption helps reduce blood viscosity.",
                                "Parsley and coriander can be beneficial herbs.",
                                "Saturated fat should exceed 20% of total fat intake.",
                                "Cholesterol should be limited to 200 mg/day.",
                                "Liver contains high levels of cholesterol.",
                                "Vegetables are high in cholesterol.",
                                "Green tea is considered beneficial for heart health.",
                                "Licorice root increases atherosclerosis risk.",
                                "Full-fat dairy is recommended for heart patients."
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Anemia",
                    subtopics: [
                        {
                            type: "True/False",
                            questions: [
                                "Anemia reduces the blood's ability to carry oxygen to the tissues.",
                                "Hemoglobin is made up of heme and globin.",
                                "Vitamin C inhibits the absorption of iron.",
                                "Pregnant women need more iron than non-pregnant women.",
                                "Anemia can cause dizziness and hair loss.",
                                "Iron deficiency is the only cause of anemia.",
                                "Eating too much tea and coffee may reduce iron absorption.",
                                "Normocytic anemia has red blood cells of normal size.",
                                "Pernicious anemia results from a lack of vitamin B12 or folic acid.",
                                "Red blood cells are produced in the liver.",
                                "Children from 6 months to 6 years need at least 11 g/100 ml of hemoglobin.",
                                "Animal iron is absorbed better than plant iron.",
                                "Intrinsic factor is needed for the absorption of vitamin B12.",
                                "Thalassemia is a genetic disorder that reduces hemoglobin production.",
                                "The life span of a red blood cell is 120 days."
                            ]
                        },
                        {
                            type: "MCQs",
                            questions: [
                                { q: "What is the main function of hemoglobin?", options: ["A. Produce energy","B. Carry oxygen","C. Destroy bacteria","D. Transport waste"] },
                                { q: "Iron is most effectively absorbed when consumed with:", options: ["A. Fiber","B. Tea","C. Vitamin C","D. Coffee"] },
                                { q: "Which condition is associated with microcytic hypochromic anemia?", options: ["A. Vitamin D deficiency","B. Iron deficiency anemia","C. Sickle cell anemia","D. Hemophilia"] },
                                { q: "A sign of anemia on the nails is:", options: ["A. White spots","B. Curved edges","C. Longitudinal lines","D. Red dots"] },
                                { q: "Which group needs the highest daily intake of iron?", options: ["A. Males","B. Children","C. Pregnant women","D. Elderly"] },
                                { q: "Red blood cells are produced in:", options: ["A. Liver","B. Bone marrow","C. Kidney","D. Spleen"] },
                                { q: "Which vitamin helps convert iron into its absorbable form?", options: ["A. Vitamin A","B. Vitamin C","C. Vitamin D","D. Vitamin K"] },
                                { q: "Which of the following is NOT a cause of anemia?", options: ["A. Folic acid deficiency","B. Fiber-rich diet","C. High blood pressure","D. Kidney failure"] },
                                { q: "The hormone responsible for red blood cell production is:", options: ["A. Insulin","B. Erythropoietin","C. Thyroxine","D. Adrenaline"] },
                                { q: "Anemia due to bone marrow failure can result from:", options: ["A. Increased iron intake","B. Anti-cancer drugs","C. Exercise","D. Vitamin C"] },
                                { q: "Pernicious anemia results from lack of:", options: ["A. Iron","B. Calcium","C. Vitamin B12","D. Vitamin D"] },
                                { q: "What is the hemoglobin level for pregnant women?", options: ["A. 11 g/100 ml","B. 13 g/100 ml","C. 15 g/100 ml","D. 10 g/100 ml"] },
                                { q: "Favism anemia is triggered by:", options: ["A. Meat","B. Tea","C. Fava beans","D. Dairy"] },
                                { q: "Which of the following decreases iron absorption?", options: ["A. Vitamin C","B. Red meat","C. Coffee","D. Lemon"] },
                                { q: "Which of the following is an animal source of iron?", options: ["A. Spinach","B. Lentils","C. Egg yolk","D. Quinoa"] }
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Liver Cirrhosis + Liver diseases",
                    subtopics: [
                        {
                            type: "Cirrhosis True/False",
                            questions: [
                                "Cirrhosis is the replacement of liver cells by fibrous tissue.",
                                "Liver cirrhosis increases the liver’s ability to detoxify ammonia.",
                                "Early stages of cirrhosis are easily diagnosed without a liver biopsy.",
                                "Fibrous tissue in cirrhosis can block blood flow in the portal vein.",
                                "Yellowing of the eyes is a symptom of liver cirrhosis.",
                                "Ascites is caused by increased albumin levels.",
                                "Esophageal varices may occur due to liver cirrhosis.",
                                "Cirrhosis always develops within 1-2 years of liver damage.",
                                "Paracentesis is a procedure used to remove abdominal fluid.",
                                "The third degree of cirrhosis often shows ascites and foot swelling.",
                                "In hepatic coma, protein intake is completely stopped initially.",
                                "Patients with protein sensitivity may develop high ammonia in blood.",
                                "Liver cirrhosis never affects brain function.",
                                "In cirrhosis, fat intake should be from vegetable sources.",
                                "In the presence of ascites, sodium intake should be increased."
                            ]
                        },
                        {
                            type: "Cirrhosis MCQs",
                            questions: [
                                { q: "What is liver cirrhosis?", options: ["A. Inflammation of the liver","B. Destruction of hepatocytes replaced by fibrous tissue","C. Accumulation of fat in the liver","D. Enlargement of liver lobes"] },
                                { q: "Which toxin accumulates due to liver cirrhosis?", options: ["A. Glucose","B. Calcium","C. Ammonia","D. Cholesterol"] },
                                { q: "What is the most accurate way to diagnose early cirrhosis?", options: ["A. Liver enzymes test","B. X-ray","C. Liver biopsy","D. Ultrasound"] },
                                { q: "A typical sign of cirrhosis visible in the eyes is:", options: ["A. Redness","B. Yellowing","C. Swelling","D. Blurring"] },
                                { q: "Which of these is a symptom of advanced cirrhosis?", options: ["A. Increased energy","B. Strong appetite","C. Ascites","D. Rapid heartbeat"] },
                                { q: "What is ascites?", options: ["A. Vomiting","B. Liver inflammation","C. Fluid in the abdomen","D. Liver bleeding"] },
                                { q: "Which vein is affected in portal hypertension?", options: ["A. Renal vein","B. Jugular vein","C. Portal vein","D. Hepatic vein"] },
                                { q: "Which of the following can cause cirrhosis?", options: ["A. Environmental pollution","B. Herbal medicines","C. Food preservatives","D. All of the above"] },
                                { q: "Which nutrient may increase ammonia when not properly digested?", options: ["A. Carbohydrates","B. Proteins","C. Fats","D. Water"] },
                                { q: "Which condition results from high ammonia levels in blood?", options: ["A. Jaundice","B. Diarrhea","C. Hepatic coma","D. Fatty liver"] },
                                { q: "During hepatic coma, the initial protein intake is:", options: ["A. Increased","B. Normal","C. Zero","D. Unlimited"] },
                                { q: "Recommended protein sources in cirrhosis include:", options: ["A. Red meat","B. Egg white","C. Fried chicken","D. Sausages"] },
                                { q: "What percentage of daily calories in cirrhosis should come from fat?", options: ["A. 10%","B. 20%","C. 40%","D. 60%"] },
                                { q: "In the case of ascites, sodium intake should be:", options: ["A. Unlimited","B. 200–500 mg/day","C. 3000 mg/day","D. 1500–2000 mg/day"] },
                                { q: "What type of meals is recommended in liver cirrhosis?", options: ["A. Large and infrequent","B. Small and frequent","C. Skipped meals","D. High-sugar meals"] }
                            ]
                        },
                        {
                            type: "Liver diseases T/F",
                            questions: [
                                "The liver is the smallest organ in the human body.",
                                "The liver stores vitamins A, D, E, and K.",
                                "The liver does not play a role in fat metabolism.",
                                "Fatty liver disease is more common in obese individuals.",
                                "Hepatitis can only be caused by viruses.",
                                "ALT and AST levels are often elevated in fatty liver disease.",
                                "Hepatitis A is transmitted only through blood.",
                                "Garlic powder may help reduce liver fat.",
                                "Curcumin increases liver inflammation.",
                                "People with hepatitis often feel tired easily.",
                                "The liver converts toxic substances into harmless ones.",
                                "The liver does not store minerals.",
                                "Vitamin B is stored completely in the liver.",
                                "Hepatitis C spreads through contaminated food.",
                                "Plant-based fats are recommended in liver disease diets."
                            ]
                        },
                        {
                            type: "Liver diseases MCQs",
                            questions: [
                                { q: "Which vitamin is not stored in the liver?", options: ["a) A","b) C","c) D","d) K"] },
                                { q: "Fatty liver can be caused by:", options: ["a) Obesity","b) Diabetes","c) Alcohol","d) All of the above"] },
                                { q: "ALT and AST are:", options: ["a) Hormones","b) Liver enzymes","c) Vitamins","d) Minerals"] },
                                { q: "Which food is high in vitamin E?", options: ["a) Sunflower seeds","b) Oats","c) Tuna","d) Coffee"] },
                                { q: "Hepatitis A spreads through:", options: ["a) Air","b) Contaminated food","c) Blood","d) Mosquitoes"] },
                                { q: "The liver is located in:", options: ["a) Lower left abdomen","b) Upper right abdomen","c) Middle chest","d) Left lung"] },
                                { q: "Which of the following helps reduce liver inflammation?", options: ["a) Curcumin","b) Sugar","c) Butter","d) Salt"] },
                                { q: "Omega-3 is found in:", options: ["a) Salmon","b) Cheese","c) White bread","d) Chicken"] },
                                { q: "The liver stores:", options: ["a) Iron","b) Copper","c) Zinc","d) All of the above"] },
                                { q: "Cirrhosis means:", options: ["a) Fat deposition","b) Inflammation","c) Liver fibrosis","d) Liver regeneration"] },
                                { q: "Recommended protein intake in hepatitis is:", options: ["a) 0.5 g/kg","b) 1-1.5 g/kg","c) 2-3 g/kg","d) No protein needed"] },
                                { q: "Coffee can:", options: ["a) Harm the liver","b) Protect the liver","c) Has no effect","d) Increase fat"] },
                                { q: "Dark brown urine may be a symptom of:", options: ["a) Fatty liver","b) Cirrhosis","c) Hepatitis","d) Diabetes"] },
                                { q: "Which food is restricted in liver disease?", options: ["a) Leafy greens","b) Fried foods","c) Avocados","d) Coffee"] },
                                { q: "RDA of carbohydrates in hepatitis is:", options: ["a) 20%","b) 40%","c) 55-60%","d) 70%"] }
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Renal Dialysis & Renal Diseases",
                    subtopics: [
                        {
                            type: "Dialysis MCQs",
                            questions: [
                                { q: "What condition results from accumulation of acids in chronic kidney failure?", options: ["a) Alkalosis","b) Acidosis","c) Hypokalemia","d) Hypercalcemia"] },
                                { q: "What is a potential consequence of potassium retention in kidney failure?", options: ["a) Bone fractures","b) Arrhythmias","c) Low blood pressure","d) Increased calcium absorption"] },
                                { q: "How does phosphorus retention affect the body in kidney failure?", options: ["a) Increases blood calcium","b) Decreases blood calcium, causing weak bones","c) Improves vitamin D production","d) Reduces homocysteine"] },
                                { q: "Why do kidney failure patients often have low calcium levels?", options: ["a) Excessive vitamin D","b) High dietary calcium","c) Ineffective kidneys in producing active vitamin D","d) Reduced phosphorus retention"] },
                                { q: "What is a symptom of bone disease caused by calcium withdrawal in kidney failure?", options: ["a) Increased muscle strength","b) Ease of bone fracture","c) Reduced heart rate","d) Improved RBC"] },
                                { q: "What does elevated homocysteine in chronic renal failure increase the risk of?", options: ["a) Bone disease","b) Cardiovascular disease","c) Acidosis","d) Inflammation"] },
                                { q: "What is the primary purpose of renal dialysis?", options: ["a) Increase calcium absorption","b) Remove metabolic waste and excess fluids/salts","c) Produce active vitamin D","d) Lower homocysteine"] },
                                { q: "How is the filtering fluid introduced in peritoneal dialysis?", options: ["a) Artificial kidney","b) Catheter in peritoneal cavity","c) IV injection","d) Oral intake"] },
                                { q: "What is the typical volume of filtering solution used in peritoneal dialysis?", options: ["a) 500 ml","b) About 2 liters","c) 5 liters","d) 10 liters"] },
                                { q: "In continuous mobile peritoneal dialysis, how often is the solution changed daily?", options: ["a) Once every 24h","b) 4 to 5 times a day","c) Every 12h","d) Twice weekly"] },
                                { q: "What is a feature of continuous periodic peritoneal dialysis?", options: ["a) Performed manually during day","b) Uses machine at night 8–12h","c) Done weekly","d) No changes"] },
                                { q: "What is a nutritional disadvantage of peritoneal dialysis?", options: ["a) Increased calcium absorption","b) Loss of large amounts of nutrients through peritoneum","c) Reduced protein requirements","d) Decreased need for fish oil"] },
                                { q: "What benefit does 6g fish oil daily for 8 weeks provide dialysis patients?", options: ["a) Increases phosphorus","b) Reduces itching and improves RBC","c) Enhances bone strength","d) Lowers sodium"] },
                                { q: "How long does a typical hemodialysis session last?", options: ["a) 1–2h","b) 4–6h","c) 12–24h","d) 48h"] },
                                { q: "What is required for hemodialysis to allow blood flow into the filter?", options: ["a) Peritoneal catheter","b) Surgical opening in the vein","c) Oral medication","d) Subcutaneous implant"] },
                                { q: "What should a dietitian assess about a dialysis patient’s condition?", options: ["a) Only BP","b) Type of disease, RDA, teeth, associated diseases","c) Only psychological","d) Only height/weight"] },
                                { q: "What is the recommended protein intake for hemodialysis patients?", options: ["a) 0.5–0.6 g/kg","b) 1.2–1.4 g/kg","c) 2.0–2.5 g/kg","d) No protein"] },
                                { q: "Why should sodium intake be controlled in dialysis patients?", options: ["a) Increase fluid retention","b) Prevent thirst and heart strain","c) Enhance potassium","d) Reduce bone strength"] },
                                { q: "What is the fluid intake recommendation for hemodialysis patients with urine retention?", options: ["a) Unlimited","b) 500–750 ml + urine volume or 1000 ml","c) No fluids","d) 2000 ml daily"] },
                                { q: "Which nutrient source is preferred for calories in dialysis patients without diabetes?", options: ["a) High-protein foods","b) Plant oils and carbohydrates","c) Sodium-rich foods","d) Phosphorus supplements"] }
                            ]
                        },
                        {
                            type: "Dialysis T/F",
                            questions: [
                                "Chronic kidney failure leads to acidosis due to accumulation of excess acids.",
                                "Potassium retention in kidney failure can cause bone diseases.",
                                "Peritoneal dialysis uses a catheter to introduce filtering fluid into the abdominal cavity.",
                                "Continuous mobile peritoneal dialysis requires a machine to change the solution.",
                                "Inflammation in peritoneal dialysis decreases the body’s need for protein.",
                                "Hemodialysis patients can read or talk during the procedure.",
                                "Fish oil supplementation for dialysis patients has no effect on red blood cell levels.",
                                "A dietitian must assess a dialysis patient’s eating habits and allergies.",
                                "High biological value proteins are discouraged for hemodialysis patients.",
                                "Potassium intake in dialysis patients should be controlled to protect the heart."
                            ]
                        },
                        {
                            type: "Renal diseases MCQs",
                            questions: [
                                { q: "What is a component of the urinary system?", options: ["a) Liver","b) Ureters","c) Pancreas","d) Spleen"] },
                                { q: "Where are the kidneys located?", options: ["a) Front abdomen","b) Back of the body, below lungs","c) Above heart","d) Pelvic cavity"] },
                                { q: "Which is a type of kidney disease?", options: ["a) Chronic inflammation of kidneys","b) Gallbladder infection","c) Lung fibrosis","d) Thyroid dysfunction"] },
                                { q: "What is the functional unit of the kidney called?", options: ["a) Alveolus","b) Nephron","c) Neuron","d) Hepatocyte"] },
                                { q: "What percentage of heart’s blood output goes to kidneys?", options: ["a) 5%","b) 20%","c) 50%","d) 75%"] },
                                { q: "Which substance is NOT reabsorbed by kidneys?", options: ["a) Glucose","b) Amino acids","c) Creatinine","d) Sodium"] },
                                { q: "What hormone secreted by kidneys regulates red blood cell production?", options: ["a) Insulin","b) Erythropoietin","c) Cortisol","d) Thyroxine"] },
                                { q: "What is a diagnostic method for kidney diseases?", options: ["a) ECG","b) Urine analysis","c) Blood glucose","d) Spirometry"] },
                                { q: "What defines acute renal failure (ARF)?", options: ["a) Gradual nephron destruction","b) Sudden decrease in GFR","c) Complete cessation of urine","d) Chronic bladder inflammation"] },
                                { q: "Which symptom is associated with acute renal failure?", options: ["a) Increased appetite","b) Severe back pain","c) Improved mood","d) Weight gain"] },
                                { q: "What is a cause of acute renal failure?", options: ["a) Normal circulation","b) Severe dehydration from diarrhea","c) Low BP","d) Excess vitamin D"] },
                                { q: "What complication of ARF increases heart failure risk?", options: ["a) Low potassium","b) High potassium","c) Increased calcium","d) Reduced urea"] },
                                { q: "Recommended protein intake for ARF with high urea?", options: ["a) 1.2–1.4 g/kg","b) 0.6–0.8 g/kg","c) 2.0–2.5 g/kg","d) No protein"] },
                                { q: "How much fluid should ARF patient consume daily?", options: ["a) Unlimited","b) Urine output + 500–700 ml","c) No fluids","d) 2000 ml always"] },
                                { q: "What is a cause of chronic renal failure?", options: ["a) Normal BP","b) Glomerulonephritis","c) Excessive water","d) Low sodium"] },
                                { q: "Which condition can lead to chronic renal failure by narrowing kidney arteries?", options: ["a) Asthma","b) Diabetes","c) Arthritis","d) Migraine"] },
                                { q: "Symptom of chronic renal failure due to vitamin D deficiency?", options: ["a) Bone softness","b) Increased appetite","c) Reduced BP","d) Enhanced muscle"] },
                                { q: "Goal of treating chronic renal failure?", options: ["a) Increase protein to 2 g/kg","b) Delay progression","c) Promote urea buildup","d) Ignore balance"] },
                                { q: "Potassium intake limit for chronic renal failure?", options: ["a) Unlimited","b) 1500–3000 mg/day","c) 5000 mg/day","d) No potassium"] },
                                { q: "Which vitamin supplement is recommended for chronic renal failure?", options: ["a) Vitamin A","b) Vitamin B complex","c) Vitamin E","d) Vitamin K"] }
                            ]
                        },
                        {
                            type: "Renal diseases T/F",
                            questions: [
                                "The kidneys are located in the front of the abdomen.",
                                "Nephrons filter and reabsorb materials to maintain fluid balance.",
                                "Creatinine is fully reabsorbed by the kidneys during filtration.",
                                "The kidneys secrete renin to regulate blood pressure.",
                                "Acute renal failure is caused by a gradual decline in kidney function over years.",
                                "Pulmonary edema can occur in acute renal failure due to fluid retention.",
                                "Chronic renal failure can result from excessive use of analgesics.",
                                "Boiling vegetables twice reduces their sodium content for renal patients.",
                                "Chronic renal failure patients should use tap water for drinking and cooking.",
                                "Vitamin C supplements are recommended for chronic renal failure patients."
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Diabetes Mellitus",
                    subtopics: [
                        {
                            type: "MCQs",
                            questions: [
                                { q: "At what age do 50% of diabetes cases typically appear?", options: ["a) 25 years","b) 55 years","c) 35 years","d) 65 years"] },
                                { q: "By 2030, how many people are projected to have diabetes according to the International Diabetes Federation?", options: ["a) 371 million","b) 552 million","c) 200 million","d) 700 million"] },
                                { q: "A lack of insulin secretion or defective insulin action causes which condition?", options: ["a) Hypothyroidism","b) Diabetes mellitus","c) Anemia","d) Hypertension"] },
                                { q: "Insulin facilitates glucose entry into cells through what mechanism?", options: ["a) Direct diffusion","b) Specific receptors on cell surfaces","c) Passive transport","d) Osmotic pressure"] },
                                { q: "Which cells rely on glucose entering directly from blood without insulin?", options: ["a) Muscle cells","b) Kidney cells","c) Liver cells","d) Pancreatic cells"] },
                                { q: "Destruction of beta-cells in the pancreas leads to which type of diabetes?", options: ["a) Type 2","b) Type 1","c) Gestational","d) None"] },
                                { q: "Approximately what percentage of diabetes cases are Type 2?", options: ["a) 50%","b) 90%","c) 30%","d) 70%"] },
                                { q: "Gestational diabetes most commonly occurs during which pregnancy stage?", options: ["a) First trimester","b) Second or third trimester","c) Postpartum","d) Preconception"] },
                                { q: "Frequent urination and excessive thirst are symptoms associated with what condition?", options: ["a) Heart failure","b) Diabetes","c) Kidney stones","d) Asthma"] },
                                { q: "Blurred vision and itching in the genital area are linked to which diabetes symptom?", options: ["a) Hypoglycemia","b) Hyperglycemia","c) Ketoacidosis","d) Anemia"] },
                                { q: "Fasting blood glucose above what level indicates diabetes?", options: ["a) 80–110 mg/100 ml","b) 90–130 mg/100 ml","c) 50–70 mg/100 ml","d) 140–160 mg/100 ml"] },
                                { q: "HbA1c measures the average blood glucose over how long?", options: ["a) 1 month","b) 3 months","c) 6 months","d) 1 year"] },
                                { q: "Screening for diabetes is recommended for individuals with which risk factor?", options: ["a) Normal BP","b) Obesity","c) High vitamin D","d) Low cholesterol"] },
                                { q: "Ketoacidosis results from the metabolism of what substance due to insulin deficiency?", options: ["a) Carbohydrates","b) Fatty acids","c) Proteins","d) Minerals"] },
                                { q: "A blood glucose level above 300 mg/100 ml may lead to what complication?", options: ["a) Hypoglycemia","b) Hyperglycemia","c) Bone loss","d) Hypotension"] },
                                { q: "Excessive exercise or insulin overdose can cause which condition?", options: ["a) Hyperglycemia","b) Hypoglycemia","c) Ketoacidosis","d) Edema"] },
                                { q: "Long-term diabetes complications include damage to which organ?", options: ["a) Pancreas","b) Retina","c) Thyroid","d) Spleen"] },
                                { q: "If both parents have diabetes, what is the child’s risk of developing it?", options: ["a) 3%","b) 10%","c) 30–50%","d) 100%"] },
                                { q: "Rapid-acting insulin peaks within how many hours after injection?", options: ["a) 8–14 hours","b) 2–3 hours","c) 4–10 hours","d) 18 hours"] },
                                { q: "For diabetic patients, what percentage of calories should come from carbohydrates?", options: ["a) 25%","b) 50–60%","c) 10–15%","d) 70%"] }
                            ]
                        },
                        {
                            type: "True/False",
                            questions: [
                                "Diabetes prevalence has increased with the progress of civilization.",
                                "Insulin is required for glucose to enter kidney cells.",
                                "The pancreas contains alpha cells that secrete insulin.",
                                "Hypoglycemia occurs when blood glucose falls below 70 mg/100 ml.",
                                "Type 1 diabetes is primarily treated with nutritional changes alone.",
                                "Type 2 diabetes accounts for about 90% of all diabetes cases.",
                                "Gestational diabetes affects 10% of pregnant women.",
                                "Diabetic patients are prone to frequent infections due to sugar aiding germ growth.",
                                "Ketoacidosis can lead to a diabetic coma if untreated.",
                                "Normal HbA1c levels range from 5.7 to 6.4.",
                                "Family history of diabetes increases the risk of developing the disease.",
                                "Artificial sweeteners are recommended for diabetic patients.",
                                "Chromium and magnesium enhance insulin action in the body.",
                                "Smoking is safe for diabetic patients and has no impact on complications.",
                                "Annual eye examinations are recommended for diabetic patients."
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Peptic Ulcer",
                    subtopics: [
                        {
                            type: "True/False",
                            questions: [
                                "Peptic ulcer is a localized erosion of the lining mucosa of the stomach, duodenum, or esophagus.",
                                "Gastric juice only contains hydrochloric acid and digestive enzymes without any protective substances.",
                                "Benign ulcers respond well to treatment, unlike malignant ulcers.",
                                "Ulcer pain typically appears immediately after eating small meals.",
                                "Black stool may indicate bleeding in advanced ulcer cases.",
                                "Nausea and burping can be symptoms of a peptic ulcer.",
                                "Endoscopy is not used in diagnosing peptic ulcers.",
                                "Helicobacter pylori can survive stomach acid by producing protective enzymes.",
                                "Smoking has no effect on the development of peptic ulcers.",
                                "Aspirin, especially on an empty stomach, can contribute to ulcer formation.",
                                "Alcoholic beverages do not affect the stomach lining.",
                                "Stress and emotional strain can contribute to ulcer formation.",
                                "Antacids are used to increase stomach acid production.",
                                "Ulcer recurrence is possible if antibiotics are stopped suddenly.",
                                "Surgery is an option when ulcers bleed, recur, or don’t heal with medication."
                            ]
                        },
                        {
                            type: "MCQs",
                            questions: [
                                { q: "What is a peptic ulcer?", options: ["A. Viral infection","B. Erosion of the stomach lining","C. Liver inflammation","D. Intestinal blockage"] },
                                { q: "Which substance in gastric juice protects the stomach lining?", options: ["A. Pepsin","B. Bile","C. Mucous fluid","D. Hydrochloric acid"] },
                                { q: "Malignant ulcers:", options: ["A. Always respond to antibiotics","B. Never require surgery","C. Are caused by smoking only","D. May require surgical treatment"] },
                                { q: "A typical symptom of a peptic ulcer is:", options: ["A. Sudden weight gain","B. Mid-abdominal pain","C. Joint pain","D. Chest rash"] },
                                { q: "Pain from a peptic ulcer often occurs:", options: ["A. Only in the morning","B. After a small meal","C. 2-3 hours after eating","D. During intense exercise"] },
                                { q: "Which bacteria is associated with peptic ulcers?", options: ["A. E. coli","B. H. pylori","C. Salmonella","D. Streptococcus"] },
                                { q: "Smoking affects ulcers by:", options: ["A. Reducing stomach acid","B. Increasing acid secretion","C. Healing the ulcer","D. None"] },
                                { q: "Which of the following drugs may cause ulcers?", options: ["A. Paracetamol","B. Aspirin","C. Penicillin","D. Insulin"] },
                                { q: "Anemia in ulcer patients may result from:", options: ["A. Vitamin D deficiency","B. Blood loss","C. Low iron diet","D. Overeating"] },
                                { q: "Treatment for ulcers includes:", options: ["A. Only surgery","B. Antibiotics and acid reducers","C. Chemotherapy","D. Laxatives"] },
                                { q: "Which of the following foods is recommended for ulcer patients?", options: ["A. Pickles","B. Spicy sausage","C. Boiled potatoes","D. Raw onions"] },
                                { q: "What should ulcer patients avoid?", options: ["A. Rest","B. Small frequent meals","C. Stress","D. Warm milk"] },
                                { q: "Which vitamin helps heal ulcers?", options: ["A. Vitamin K","B. Vitamin E","C. Vitamin D","D. Vitamin B12"] },
                                { q: "A complication of peptic ulcers may include:", options: ["A. Diabetes","B. High BP","C. Internal bleeding","D. Cataracts"] },
                                { q: "The best drink for ulcer patients is:", options: ["A. Soda","B. Alcohol","C. Whole milk","D. Black coffee"] }
                            ]
                        }
                    ]
                },
                {
                    topic: "🔹 Gallbladder Diseases",
                    subtopics: [
                        {
                            type: "True/False",
                            questions: [
                                "The gallbladder is located under the liver in the lower left part of the abdomen.",
                                "Bile is secreted by liver cells and stored in the gallbladder.",
                                "The gallbladder increases the concentration of bile from 600-800 ml to 40-70 ml per day.",
                                "Cholecystokinin is a hormone that triggers bile release when food enters the stomach.",
                                "Acute cholecystitis is always caused by a virus.",
                                "Pain from acute cholecystitis can radiate to the right shoulder.",
                                "Fever and vomiting are common symptoms of acute gallbladder inflammation.",
                                "Chronic cholecystitis symptoms worsen after eating fatty meals.",
                                "Obese individuals are less likely to suffer from chronic cholecystitis.",
                                "Gallstones are more common in men than women.",
                                "Lack of fluids can increase the risk of gallstone formation.",
                                "Gallstones can be made of cholesterol or bile salts.",
                                "Steatorrhea (fatty stool) can occur due to lack of bile secretion.",
                                "Gallbladder surgery is postponed in obese patients until weight loss.",
                                "One boiled egg per day is allowed for gallstone patients."
                            ]
                        },
                        {
                            type: "MCQs",
                            questions: [
                                { q: "Where is the gallbladder located?", options: ["A. Left lower abdomen","B. Upper right abdomen under the liver","C. Near the pancreas","D. In the chest cavity"] },
                                { q: "What is the main function of bile?", options: ["A. Break down proteins","B. Absorb water","C. Aid in fat digestion and vitamin absorption","D. Stimulate insulin"] },
                                { q: "What triggers the gallbladder to release bile?", options: ["A. Pepsin","B. Insulin","C. Cholecystokinin","D. Glucagon"] },
                                { q: "Which condition is defined as acute inflammation of the gallbladder?", options: ["A. Hepatitis","B. Cholecystitis","C. Gastritis","D. Ulcerative colitis"] },
                                { q: "Gallstones are more common in:", options: ["A. Men","B. Women","C. Children","D. Teenagers"] },
                                { q: "Which of the following may cause gallstones?", options: ["A. Low cholesterol","B. Regular exercise","C. Dehydration and high cholesterol","D. Lack of protein"] },
                                { q: "A symptom of acute cholecystitis is:", options: ["A. Left shoulder pain","B. Low back pain","C. Severe pain in upper right abdomen","D. Tingling fingers"] },
                                { q: "Chronic cholecystitis is commonly triggered by:", options: ["A. High fiber meals","B. Fatty foods","C. Sugary drinks","D. Protein supplements"] },
                                { q: "Which food should be avoided in gallbladder disease?", options: ["A. Boiled potatoes","B. Fried foods","C. Yogurt","D. Oatmeal"] },
                                { q: "Which of the following is a complication of gallstones?", options: ["A. Hypertension","B. Steatorrhea","C. Diabetes","D. Appendicitis"] },
                                { q: "Which bacteria is linked to gallstone formation?", options: ["A. Salmonella","B. Escherichia coli","C. Streptococcus","D. Helicobacter pylori"] },
                                { q: "Gallstones may form due to:", options: ["A. High bile fluidity","B. Low cholesterol","C. Insufficient lecithin","D. High vitamin C"] },
                                { q: "One dietary recommendation for patients is to:", options: ["A. Eat large meals","B. Consume one egg per meal","C. Eat small, frequent meals","D. Avoid carbohydrates"] },
                                { q: "A food allowed for gallbladder patients is:", options: ["A. Spicy pickles","B. Boiled vegetables","C. Roasted lamb","D. Fried eggs"] },
                                { q: "To prevent gallbladder contraction before surgery, fat intake should be:", options: ["A. Increased to 100 g","B. Reduced to 10 g","C. Started at 20 g and raised gradually","D. Completely eliminated"] }
                            ]
                        }
                    ]
                }
            ];

            // ---------- render accordion ----------
            const container = document.getElementById('topicsContainer');
            function render() {
                let htmlString = '';
                for (let t of examData) {
                    htmlString += `<div class="topic-card">`;
                    htmlString += `<div class="topic-title" onclick="toggleTopic(this)"><span class="arrow">▼</span> ${t.topic} <span class="note-count">${t.subtopics.reduce((acc, sub)=> acc + (sub.questions.length),0)} Q</span></div>`;
                    htmlString += `<div class="topic-questions hidden-section">`;

                    for (let sub of t.subtopics) {
                        htmlString += `<div class="question-block"><div class="q-subhead">${sub.type}</div>`;
                        if (sub.type.includes('MCQ') || sub.type === 'MCQs' || (sub.questions[0] && typeof sub.questions[0] === 'object' && 'options' in sub.questions[0])) {
                            // mcq
                            for (let qObj of sub.questions) {
                                htmlString += `<div class="mcq-item"><div class="mcq-question">${qObj.q}</div><div class="mcq-options">`;
                                for (let opt of qObj.options) {
                                    let radioName = `q_${Math.random().toString(36).substring(2,8)}`;
                                    htmlString += `<label><input type="radio" name="${radioName}" value="${opt}"> ${opt}</label>`;
                                }
                                htmlString += `</div></div>`;
                            }
                        } else {
                            // tf array of strings
                            for (let stmt of sub.questions) {
                                let radioName = `tf_${Math.random().toString(36).substring(2,8)}`;
                                htmlString += `<div class="tf-item"><div><strong>☑️</strong> ${stmt}</div><div class="tf-options"><label><input type="radio" name="${radioName}" value="True"> True</label><label><input type="radio" name="${radioName}" value="False"> False</label></div></div>`;
                            }
                        }
                        htmlString += `</div>`;
                    }
                    htmlString += `</div></div>`;
                }
                container.innerHTML = htmlString;
            }
            window.toggleTopic = function(el) {
                let content = el.closest('.topic-card').querySelector('.topic-questions');
                let arrow = el.querySelector('.arrow');
                if (content.classList.contains('hidden-section')) {
                    content.classList.remove('hidden-section');
                    arrow.textContent = '▲';
                } else {
                    content.classList.add('hidden-section');
                    arrow.textContent = '▼';
                }
            };
            render();

            // ---------- 3-hour timer ----------
            let totalSeconds = 3 * 3600; // 3 hours
            const timerEl = document.getElementById('timerDisplay');
            function updateTimerDisplay() {
                let hrs = Math.floor(totalSeconds / 3600);
                let mins = Math.floor((totalSeconds % 3600) / 60);
                let secs = totalSeconds % 60;
                timerEl.textContent = `${hrs.toString().padStart(2,'0')}:${mins.toString().padStart(2,'0')}:${secs.toString().padStart(2,'0')}`;
                if (totalSeconds <= 0) {
                    clearInterval(timerInterval);
                    autoSubmit();
                }
            }
            function autoSubmit() {
                alert('⏰ Time is up! The exam will now be submitted (simulated).');
                // actual submit logic would go here, we just warn.
            }
            window.autoSubmit = autoSubmit;
            const timerInterval = setInterval(() => {
                if (totalSeconds > 0) {
                    totalSeconds--;
                    updateTimerDisplay();
                } else {
                    clearInterval(timerInterval);
                }
            }, 1000);
            updateTimerDisplay();
            document.getElementById('forceSubmitBtn').onclick = (e) => {
                if(confirm('Submit exam? unfinished answers will be lost (simulated).')) autoSubmit();
            };
        })();
    </script>
</body>
</html>
