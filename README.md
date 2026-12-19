# -
可以查询考试成绩
[index.html](https://github.com/user-attachments/files/36587351/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>考试成绩查询系统</title>
    <style>
        :root {
            --primary-color: #4a90e2;
            --bg-color: #f4f7f6;
            --card-bg: #ffffff;
            --text-color: #333;
            --error-color: #e74c3c;
            --success-color: #2ecc71;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            color: var(--text-color);
        }

        .container {
            width: 100%;
            max-width: 450px;
            padding: 20px;
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
            padding: 30px;
            text-align: center;
            transition: transform 0.3s ease;
        }

        h1 {
            font-size: 24px;
            margin-bottom: 10px;
            color: var(--primary-color);
        }

        p.subtitle {
            color: #666;
            font-size: 14px;
            margin-bottom: 25px;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            font-size: 14px;
        }

        input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 16px;
            box-sizing: border-box; /* 确保padding不撑大宽度 */
            transition: border-color 0.3s;
        }

        input:focus {
            border-color: var(--primary-color);
            outline: none;
        }

        button {
            width: 100%;
            padding: 12px;
            background-color: var(--primary-color);
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
            font-weight: 600;
            transition: background-color 0.3s;
        }

        button:hover {
            background-color: #357abd;
        }

        .result-area {
            display: none; /* 默认隐藏 */
            margin-top: 20px;
            border-top: 1px solid #eee;
            padding-top: 20px;
            animation: fadeIn 0.5s;
        }

        .score-display {
            font-size: 48px;
            font-weight: bold;
            color: var(--primary-color);
            margin: 10px 0;
        }

        .info-row {
            display: flex;
            justify-content: space-between;
            margin: 10px 0;
            font-size: 14px;
            color: #555;
            border-bottom: 1px dashed #eee;
            padding-bottom: 5px;
        }

        .error-msg {
            color: var(--error-color);
            margin-top: 10px;
            font-size: 14px;
            display: none;
        }

        .back-btn {
            background-color: #999;
            margin-top: 15px;
        }
        
        .back-btn:hover {
            background-color: #777;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* 简单的加载动画 */
        .loader {
            border: 3px solid #f3f3f3;
            border-radius: 50%;
            border-top: 3px solid var(--primary-color);
            width: 20px;
            height: 20px;
            -webkit-animation: spin 1s linear infinite; /* Safari */
            animation: spin 1s linear infinite;
            display: none;
            margin: 10px auto;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body>

<div class="container">
    <!-- 查询表单区域 -->
    <div class="card" id="queryCard">
        <h1>成绩查询系统</h1>
        <p class="subtitle">请输入您的姓名和准考证号进行查询</p>
        
        <div class="form-group">
            <label for="studentName">姓名</label>
            <input type="text" id="studentName" placeholder="例如：张三" autocomplete="off">
        </div>

        <div class="form-group">
            <label for="examId">准考证号</label>
            <input type="text" id="examId" placeholder="例如：2023001" autocomplete="off">
        </div>

        <button onclick="checkScore()">立即查询</button>
        <div class="loader" id="loader"></div>
        <div class="error-msg" id="errorMsg">查询失败：姓名与准考证号不匹配，或该考生不存在。</div>
    </div>

    <!-- 结果显示区域 -->
    <div class="card" id="resultCard" style="display: none;">
        <h1>查询结果</h1>
        <div class="result-area" style="display: block;">
            <div class="info-row">
                <span>姓名：</span>
                <span id="resName" style="font-weight: bold;"></span>
            </div>
            <div class="info-row">
                <span>准考证号：</span>
                <span id="resId"></span>
            </div>
            
            <div style="margin: 20px 0;">
                <span style="font-size: 14px; color: #666;">总分</span>
                <div class="score-display" id="resScore">0</div>
            </div>

            <div class="info-row">
                <span>语文：</span>
                <span id="scoreChinese"></span>
            </div>
            <div class="info-row">
                <span>数学：</span>
                <span id="scoreMath"></span>
            </div>
            <div class="info-row">
                <span>英语：</span>
                <span id="scoreEnglish"></span>
            </div>
            
            <button class="back-btn" onclick="resetQuery()">返回重新查询</button>
        </div>
    </div>
</div>

<script>
    // --- 在这里配置你的学生数据 ---
    // 格式：{ name: "姓名", id: "准考证号", total: 总分, chinese: 语文, math: 数学, english: 英语 }
    // 请确保准考证号是字符串类型，以防前导零丢失
    const studentData = [
        { name: "张三", id: "1001", total: 580, chinese: 110, math: 120, english: 115 },
        { name: "李四", id: "1002", total: 620, chinese: 125, math: 130, english: 120 },
        { name: "王五", id: "1003", total: 540, chinese: 100, math: 110, english: 105 },
        // ... 你可以在这里继续添加直到120人
        // 示例占位数据，实际使用时请删除或替换
        { name: "测试用户", id: "123456", total: 666, chinese: 120, math: 120, english: 120 } 
    ];

    function checkScore() {
        const nameInput = document.getElementById('studentName').value.trim();
        const idInput = document.getElementById('examId').value.trim();
        const errorMsg = document.getElementById('errorMsg');
        const loader = document.getElementById('loader');
        
        // 重置错误信息
        errorMsg.style.display = 'none';

        if (!nameInput || !idInput) {
            errorMsg.innerText = "请输入完整的姓名和准考证号";
            errorMsg.style.display = 'block';
            return;
        }

        // 模拟网络请求延迟，增加真实感
        loader.style.display = 'block';
        
        setTimeout(() => {
            loader.style.display = 'none';
            
            // 核心查询逻辑：同时匹配姓名和ID
            const student = studentData.find(s => s.name === nameInput && s.id === idInput);

            if (student) {
                showResult(student);
            } else {
                errorMsg.innerText = "查询失败：未找到匹配的考生信息，请检查姓名和准考证号是否正确。";
                errorMsg.style.display = 'block';
            }
        }, 600); // 600毫秒延迟
    }

    function showResult(student) {
        document.getElementById('queryCard').style.display = 'none';
        document.getElementById('resultCard').style.display = 'block';

        document.getElementById('resName').innerText = student.name;
        document.getElementById('resId').innerText = student.id;
        document.getElementById('resScore').innerText = student.total;
        
        // 如果数据中有单科成绩则显示，否则显示暂无
        document.getElementById('scoreChinese').innerText = student.chinese !== undefined ? student.chinese : '--';
        document.getElementById('scoreMath').innerText = student.math !== undefined ? student.math : '--';
        document.getElementById('scoreEnglish').innerText = student.english !== undefined ? student.english : '--';
    }

    function resetQuery() {
        document.getElementById('studentName').value = '';
        document.getElementById('examId').value = '';
        document.getElementById('resultCard').style.display = 'none';
        document.getElementById('queryCard').style.display = 'block';
        document.getElementById('errorMsg').style.display = 'none';
    }

    // 支持回车键提交
    document.addEventListener('keypress', function (e) {
        if (e.key === 'Enter') {
            // 只有在查询卡片显示时才触发
            if(document.getElementById('queryCard').style.display !== 'none') {
                checkScore();
            }
        }
    });
</script>

</body>
</html>
