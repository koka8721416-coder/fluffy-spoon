<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>امتحان تقنيات التعليم - تصحيح فوري</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 950px;
            margin: auto;
            background: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }
        h1, h2 {
            text-align: center;
            color: #2c3e50;
        }
        .header-info {
            text-align: center;
            background: #e8f4f8;
            padding: 15px;
            border-radius: 5px;
            margin-bottom: 25px;
            font-weight: bold;
            font-size: 1em;
            border: 1px solid #bce8f1;
        }
        .section-title {
            background-color: #34495e;
            color: white;
            padding: 12px;
            border-radius: 5px;
            margin-top: 35px;
            margin-bottom: 20px;
            font-size: 1.2em;
            text-align: center;
        }
        .question {
            margin-bottom: 15px;
            padding: 15px;
            border-bottom: 1px solid #eee;
            background-color: #fafafa;
            border-radius: 8px;
        }
        .question-text {
            font-weight: bold;
            font-size: 1.05em;
            margin-bottom: 10px;
        }
        .options {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }
        .options label {
            cursor: pointer;
            padding: 8px 15px;
            border-radius: 6px;
            border: 1px solid #ddd;
            background-color: #fff;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            flex: 1 1 45%;
        }
        .options label:hover {
            background-color: #f0f0f0;
        }
        input[type="radio"] {
            margin-left: 10px;
            transform: scale(1.2);
        }
        .feedback {
            margin-top: 10px;
            font-weight: bold;
            display: none;
            padding: 10px;
            border-radius: 4px;
            font-size: 0.95em;
        }
        .correct-text { color: #155724; background-color: #d4edda; border: 1px solid #c3e6cb; }
        .incorrect-text { color: #721c24; background-color: #f8d7da; border: 1px solid #f5c6cb; }
        
        .option-correct { background-color: #d4edda !important; border-color: #27ae60 !important; color: #155724; }
        .option-wrong { background-color: #f8d7da !important; border-color: #c0392b !important; color: #721c24; }
        
        .score-box {
            position: fixed;
            bottom: 20px;
            left: 20px;
            background: #2980b9;
            color: white;
            padding: 15px 25px;
            border-radius: 50px;
            font-size: 1.2em;
            font-weight: bold;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            z-index: 1000;
        }

        @media (max-width: 600px) {
            .options label { flex: 1 1 100%; }
        }
    </style>
</head>
<body>

<div class="score-box">الدرجة: <span id="live-score">0</span> / 55</div>

<div class="container">
    <h1>امتحان مادة تقنيات التعليم (علم النفس التربوي)</h1>
    <div class="header-info">
        جامعة سوهاج - كلية التربية - الفرقة الثالثة<br>
        قسم علم النفس التربوي (تكنولوجيا التعليم) | الزمن: ساعتان
    </div>

    <!-- الأسئلة من الصورة 3 (تبدأ بالأسئلة رقم 1 وتنتهي رقم 10) -->
    <div class="section-title">السؤال الأول: اختر الإجابة الصحيحة (1 - 10)</div>
    <div id="mcq-section-1"></div>

    <!-- الأسئلة من الصورة 2 (تبدأ من 11 وتنتهي 15) -->
    <div class="section-title">السؤال الأول (تكملة): اختر الإجابة الصحيحة (11 - 15)</div>
    <div id="mcq-section-2"></div>

    <!-- الأسئلة من الصورة 2 و 1 (صح وخطأ من 1 إلى 40) -->
    <div class="section-title">السؤال الثاني: ضع علامة (✓) أمام العبارة الصحيحة و (✗) أمام العبارة الخاطئة</div>
    <div id="tf-section"></div>

</div>

<script>
    // --- بيانات أسئلة الاختيار من متعدد ---
    const mcqs = [
        // الصورة الثالثة (1-10)
        { q: "1- يقدم التقويم التربوي:", options: ["أ- تشخيصاً", "ب- تغذية راجعة", "ج- علاجاً", "د- كل ما سبق"], answer: 3 },
        { q: "2- يعد مجال التقويم التربوي من مجالات القياس، وهو يضم مقاييس:", options: ["أ- القدرات", "ب- الاستعدادات", "ج- المهارات الكمية", "د- الشخصية"], answer: 3 },
        { q: "3- أهم العوامل المؤثرة في ثبات الاختبار:", options: ["أ- طول الاختبار", "ب- عدد الأسئلة", "ج- حالة الفرد", "د- كل ما سبق"], answer: 3 },
        { q: "4- كل ما يلي من خصائص القياس العقلي، ما عدا:", options: ["أ- غير مباشر", "ب- نسبي وليس مطلق", "ج- ليس به أخطاء", "د- كمي"], answer: 2 },
        { q: "5- عندما يتداخل التقويم مع عملية التعلم نفسها، يسبقها، ثم أثناءها، ثم في نهايتها، فإن ذلك يعبر عن:", options: ["أ- الاستمرارية", "ب- التكامل", "ج- التنظيم", "د- النوع"], answer: 0 },
        { q: "6- من مجالات القياس مجال:", options: ["أ- التنظيم المعرفي", "ب- التنظيم الانفعالي", "ج- النظام المهاري", "د- جميع ما سبق"], answer: 3 },
        { q: "7- من أساليب التقويم التكويني:", options: ["أ- الامتحانات الشهرية", "ب- البطاقات التراكمية", "ج- الامتحانات النهائية", "د- لا شيء مما سبق"], answer: 0 },
        { q: "8- بطاقات التلميذ التراكمية من أدوات التقويم:", options: ["أ- الذاتي", "ب- المبدئي", "ج- التكويني", "د- التجميعي"], answer: 3 },
        { q: "9- أسئلة استدعاء الاستجابة هي:", options: ["أ- التكملة", "ب- المزاوجة", "ج- الاختيار من متعدد", "د- الصواب والخطأ"], answer: 0 },
        { q: "10- عندما يقوم الطالب بالاحتفاظ ببيانات من عمله لمقارنتها بعضها ببعض، أو بأداء أقرانه، فإنه يستمد تقويم:", options: ["أ- ذاتي", "ب- تجميعي", "ج- تكويني", "د- مبدئي"], answer: 2 }, // بناءً على علامة (✓) على ج

        // الصورة الثانية (11-15)
        { q: "11- إعطاء تقدير كمي لصفات مجهولة باستعمال وحدات رقمية متفق عليها، هذا تعريف:", options: ["أ- التقويم", "ب- القياس", "ج- التقييم", "د- الامتحان"], answer: 1 },
        { q: "12- ميزان لتحديد صدق الاختبار:", options: ["أ- الدافعية", "ب- الصدق", "ج- المعايير", "د- الذات"], answer: 2 }, // الإجابة ج (المعايير) بناءً على توصيل السهم في الصورة
        { q: "13- المقياس الذي يصلح لقياس القدرة الميكانيكية لا يصلح لقياس القدرة الرياضية، هذا يشير إلى:", options: ["أ- صدق الاختبار", "ب- ثبات الاختبار", "ج- موضوعية الاختبار", "د- لا شيء مما سبق"], answer: 0 },
        { q: "14- يفيد التقويم ......... في تحديد أي ضعف في الخطة التعليمية:", options: ["أ- التجميعي", "ب- المبدئي", "ج- التكويني", "د- النهائي"], answer: 2 }, // علامة (✓) على التكويني
        { q: "15- دقة الاختبار في القياس وعدم تأثره بمن نفسه:", options: ["أ- الثبات", "ب- الصدق", "ج- الموضوعية", "د- القياس"], answer: 0 } // علامة (✓) على الثبات
    ];

    // --- بيانات أسئلة الصح والخطأ ---
    const tfs = [
        // الصورة 2 (1-15)
        { q: "1- الامتحان عملية تعاونية شاملة.", answer: true },
        { q: "2- لا توجد أخطاء في القياس العقلي.", answer: false },
        { q: "3- لا يعتمد القياس العقلي على معايير.", answer: false },
        { q: "4- القياس تقريبي بينما العد دقيق ومضبوط.", answer: true },
        { q: "5- الأسئلة الغامضة تقلل من ثبات الاختبار.", answer: true },
        { q: "6- يقصد بالمسح حصر الامكانيات النفسية.", answer: true },
        { q: "7- اجراء التقويم بكثرة يقلل نسبيا من أهميته.", answer: true },
        { q: "8- المقياس الترتيبي يصنف ويرتب ويبين الفروق.", answer: true },
        { q: "9- التوجيه التعليمي من صور التقويم التجميعي.", answer: true },
        { q: "10- يتراوح معامل الصدق نظريا ما بين (0، 1).", answer: false }, // التصحيح: (1، 1-) نظرياً
        { q: "11- من خصائص صدق الاختبار أنه نسبي ونوعي.", answer: true },
        { q: "12- يعد التقييم مفهومه الحديث غاية وليس وسيلة.", answer: false },
        { q: "13- يعد الاختبار أقل ثباتاً وموضوعية من الملاحظة.", answer: false },
        { q: "14- القياس العقلي دقيق مثل قياس الظواهر الطبيعية.", answer: false },
        { q: "15- الصفر في القياس العقلي حقيقياً وليس افتراضياً.", answer: false },

        // الصورة 1 (16-40)
        { q: "16- ينبغي أن يستخدم في التقويم وسائل كثيرة ومتنوعة.", answer: true },
        { q: "17- ثبات الاختبار من العوامل المؤثرة في صدق الاختبار.", answer: true },
        { q: "18- يعد مستوى المقاييس النسبية أدق مستويات القياس.", answer: false },
        { q: "19- تنتمي مقاييس التقدير والاتجاهات إلى مقاييس الرتبة.", answer: true },
        { q: "20- تجمع المقاييس النسبية بين خصائص المقاييس الأخرى.", answer: true }, // التصحيح: النسبية (Ratio) وليس الفئوية (Interval)
        { q: "21- تصلح طريقة الصور المتكافئة للاختبارات غير الموقوتة.", answer: true },
        { q: "22- يقصد بصدق المحتوى مدى قياس الاختبار لمفهوم معين.", answer: true },
        { q: "23- أهداف التقويم التجميعي تكون من النوع الضيق الدقيق.", answer: false },
        { q: "24- ينبغي ألا نعتمد كل الاعتماد على تقويم التلاميذ لمعلميه.", answer: true },
        { q: "25- التقويم عملية قياسية بينما الامتحان عملية قياسية علاجية.", answer: true },
        { q: "26- طريقة اعادة الاختبار غير دقيقة ومعرضة لكثير من الأخطاء.", answer: false },
        { q: "27- الأسئلة الغامضة والخادعة والطويلة تقلل من ثبات الاختبار.", answer: true },
        { q: "28- في مقاييس الرتبة القيمة الكمية للصفة ثابتة بينما الترتيب نسبي.", answer: true },
        { q: "29- دور المعلم في عملية التقويم الإشراف على جميع الخبرات التعليمية.", answer: true },
        { q: "30- تعتبر نتائج التقويم التجميعي نوع من التقويم المبدئي للتعلم الجديد.", answer: false },
        { q: "31- نسبة الذكاء لطفل عمره العقلي 10 سنوات وعمره الزمني 8 هي 80%.", answer: false }, // التصحيح: 125%
        { q: "32- التقويم عملية مستمرة تنتهي بانتهاء الامتحانات وتقرير نجاح التلميذ أو رسوبه.", answer: false },
        { q: "33- تحديد الصفة أو الخاصية المطلوب قياسها يحدد نوع المقياس الذي يصلح لقياسها.", answer: true },
        { q: "34- تعتبر عمليات التقييم التربوي مدخلاً فعالاً لتطوير جميع عناصر المنظومة التعليمية.", answer: true },
        { q: "35- عند استخدام طريقة التجزئة النصفية حصل على معامل ثبات نصف الاختبار فقط.", answer: true },
        { q: "36- يراعى في أسئلة الصواب والخطأ أن تكون الأسئلة موزعة بالتساوي بين الصواب والخطأ.", answer: true },
        { q: "37- السؤال الذي لا يجيب عليه أحد لا قيمة له، والسؤال الذي يجيب عليه الجميع لا قيمة له.", answer: true },
        { q: "38- إذا كان معامل ثبات نصف الاختبار يساوي 0.8 فإن معامل ثبات الاختبار كامل يساوي تقريبا 0.73.", answer: false }, // التصحيح باستخدام سبيرمان براون يكون 0.89
        { q: "39- بدون عمليات القياس لا يمكن أن تتم عمليات التشخيص والعلاج وإصدار الحكم على مستوى الأداء.", answer: true },
        { q: "40- لا يكون للدرجة التي يحصل عليها الفرد في الاختبار معنى في ذاته، بل لابد من مقارنتها بمعيار يكتسبها معنى.", answer: true }
    ];

    let score = 0;
    const scoreElement = document.getElementById('live-score');

    function renderQuestions() {
        const mcq1Container = document.getElementById('mcq-section-1');
        const mcq2Container = document.getElementById('mcq-section-2');
        const tfContainer = document.getElementById('tf-section');

        // عرض MCQ
        mcqs.forEach((item, index) => {
            let optionsHtml = '';
            item.options.forEach((opt, i) => {
                optionsHtml += `
                    <label id="label_mcq_${index}_${i}" onclick="checkMCQ(${index}, ${i}, ${item.answer}, '${item.options[item.answer]}')">
                        <input type="radio" name="mcq_${index}" value="${i}">
                        ${opt}
                    </label>
                `;
            });

            const html = `
                <div class="question">
                    <div class="question-text">${item.q}</div>
                    <div class="options">${optionsHtml}</div>
                    <div class="feedback" id="feedback_mcq_${index}"></div>
                </div>
            `;

            if (index < 10) {
                mcq1Container.innerHTML += html;
            } else {
                mcq2Container.innerHTML += html;
            }
        });

        // عرض TF
        tfs.forEach((item, index) => {
            tfContainer.innerHTML += `
                <div class="question">
                    <div class="question-text">${item.q}</div>
                    <div class="options">
                        <label id="label_tf_${index}_true" onclick="checkTF(${index}, true, ${item.answer})">
                            <input type="radio" name="tf_${index}" value="true"> ✓ صح
                        </label>
                        <label id="label_tf_${index}_false" onclick="checkTF(${index}, false, ${item.answer})">
                            <input type="radio" name="tf_${index}" value="false"> ✗ خطأ
                        </label>
                    </div>
                    <div class="feedback" id="feedback_tf_${index}"></div>
                </div>
            `;
        });
    }

    // دوال التصحيح الفوري
    function checkMCQ(index, selectedValue, correctValue, correctText) {
        const radios = document.getElementsByName(`mcq_${index}`);
        for (let r of radios) r.disabled = true;

        const feedbackEl = document.getElementById(`feedback_mcq_${index}`);
        const selectedLabel = document.getElementById(`label_mcq_${index}_${selectedValue}`);
        const correctLabel = document.getElementById(`label_mcq_${index}_${correctValue}`);
        
        feedbackEl.style.display = 'block';

        if (selectedValue === correctValue) {
            score++;
            selectedLabel.classList.add('option-correct');
            feedbackEl.innerHTML = `✅ إجابة صحيحة!`;
            feedbackEl.className = "feedback correct-text";
        } else {
            selectedLabel.classList.add('option-wrong');
            correctLabel.classList.add('option-correct');
            feedbackEl.innerHTML = `❌ إجابة خاطئة. الإجابة الصحيحة: ${correctText}`;
            feedbackEl.className = "feedback incorrect-text";
        }
        scoreElement.innerText = score;
    }

    function checkTF(index, selectedValue, correctValue) {
        const radios = document.getElementsByName(`tf_${index}`);
        for (let r of radios) r.disabled = true;

        const feedbackEl = document.getElementById(`feedback_tf_${index}`);
        const selectedLabel = document.getElementById(`label_tf_${index}_${selectedValue}`);
        const correctLabel = document.getElementById(`label_tf_${index}_${correctValue}`);
        
        feedbackEl.style.display = 'block';

        if (selectedValue === correctValue) {
            score++;
            selectedLabel.classList.add('option-correct');
            feedbackEl.innerHTML = `✅ إجابة صحيحة!`;
            feedbackEl.className = "feedback correct-text";
        } else {
            selectedLabel.classList.add('option-wrong');
            correctLabel.classList.add('option-correct');
            feedbackEl.innerHTML = `❌ إجابة خاطئة. الإجابة الصحيحة هي: ${correctValue ? 'صح ✓' : 'خطأ ✗'}`;
            feedbackEl.className = "feedback incorrect-text";
        }
        scoreElement.innerText = score;
    }

    window.onload = renderQuestions;
</script>

</body>
</html>
