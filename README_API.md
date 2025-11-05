# 表单提交表单提交数据提交解决方案

## 当前实现

目前表单提交功能使用的是模拟实现，当用户点击"提交报名"按钮时：

1. 进行表单验证，确保所有必填字段都已填写
2. 显示加载状态，防止重复提交
3. 模拟API请求延迟（1.5秒）
4. 显示成功弹窗并重置表单
5. 更新招募进度条

这个实现主要用于演示演示目的，实际部署时需要替换为真实的后端API集成。

## 替换为实际后端API

要将当前的模拟实现替换为实际的后端API，请按照以下步骤操作：

### 步骤1：准备后端API

首先，你需要有一个可以接收表单数据的后端API端点。这个API应该：

- 接受POST请求
- 支持跨域请求（CORS）
- 能够处理表单数据并发送邮件到指定邮箱 `moralparochialism@outlook.com`
- 返回适当的JSON响应

### 步骤2：修改JavaScript代码

将以下模拟代码替换为实际的API调用：

```javascript
// 模拟表单提交
setTimeout(function() {
    // 在实际应用中，这里应该发送数据到服务器
    // 例如使用fetch或axios发送POST请求
    console.log('表单数据:', formData);
    
    // 模拟API响应
    const apiResponse = {
        success: true,
        message: '表单提交成功'
    };
    
    if (apiResponse.success) {
        // 显示成功弹窗
        successModal.classList.remove('hidden');
        signupForm.reset();
        
        // 更新招募进度
        updateRecruitmentProgress();
    } else {
        alert('提交失败败，请稍后再试');
    }
    
    // 恢复按钮状态
    submitButton.disabled = false;
    submitButton.innerHTML = '<i class="fa fa-paper-plane-plane mr-2"></i>提交报名';
    
}, 1500);
```

替换为：

```javascript
// 实际API调用
fetch('https://your-api-endpoint.com/submit-form', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
    },
    body: JSON.stringify(formData),
})
.then(response => response.json())
.then(data => {
    if (data.success) {
        // 显示成功弹窗
        successModal.classList.remove('hidden');
        signupForm.reset();
        
        // 更新招募进度
        updateRecruitmentProgress();
    } else {
        alert(data.message || '提交失败，请稍后再试');
    }
})
.catch(error => {
    console.error('Error:', error);
    alert('服务器错误，请稍后再试');
})
.finally(() => {
    // 恢复按钮状态
    submitButton.disabled = false;
    submitButton.innerHTML = '<i class="fa fa-paper-plane mr-2"></i>提交报名';
});
```

### 步骤3：后端API实现示例

以下是几种常见的后端API实现方式：

#### 选项1：使用Node.js和Express

```javascript
const express = require('express');
const nodemailer = require('nodemailer');
const cors = require('cors');
const app = express();

app.use(cors());
app.use(express.json());

// 配置邮件发送器
const transporter = nodemailer.createTransport({
    service: 'Outlook',
    auth: {
        user: 'your-email@outlook.com',
        pass: 'your-password'
    }
});

app.post('/submit-form', (req, res) => {
    const { name, studentId, email, phone, course, availability, subject } = req.body;
    
    const mailOptions = {
        from: 'your-email@outlook.com',
        to: 'moralparochialism@outlook.com',
        subject: subject || '社会心理学研究被试报名',
        text: `
            姓名：${name}
            学号：${studentId}
            电子邮箱：${email}
            手机号码：${phone}
            正在修读课程：${course}
            可参与时间：${availability}
        `
    };
    
    transporter.sendMail(mailOptions, (error, info) => {
        if (error) {
            console.error('Error sending email:', error);
            res.json({ success: false, message: '邮件发送失败' });
        } else {
            console.log('Email sent:', info.response);
            res.json({ success: true, message: '表单提交成功' });
        }
    });
});

app.listen(3000, () => {
    console.log('Server is running on port 3000');
});
```

#### 选项2：使用Python和Flask

```python
from flask import import Flask, request, jsonify
from flask_cors import CORS
import smtplib
from email.mime.text import MIMEText

app = Flask(__name__)
CORS(app)

@app.route('/submit-form', methods=['POST'])
def submit_form():
    data = request.get_json()
    
    name = data.get('name')
    studentId = data.get('studentId')
    email = data.get('email')
    phone = data.get('phone')
    course = data.get('course')
    availability = data.get('availability')
    subject = data.get('subject', '社会心理学研究被试报名')
    
    # 邮件内容
    body = f"""
    姓名：{name}
    学号：{studentId}
    电子邮箱：{email}
    手机号码：{phone}
    正在修读课程：{course}
    可参与时间：{availability}
    """
    
    try:
        # 配置邮件服务器
        msg = MIMEText(body)
        msg['Subject'] = subject
        msg['From'] = 'your-email@outlook.com'
        msg['To'] = 'moralparochialism@outlook.com'
        
        # 发送邮件
        server = smtplib.SMTP('smtp-mail.outlook.com', 587)
        server.starttls()
        server.login('your-email@outlook.com', 'your-password')
        server.send_message(msg)
        server.quit()
        
        return jsonify({'success': True, 'message': '表单提交成功'})
    except Exception as e:
        print(f'Error sending email: {e}')
        return jsonify({'success': False, 'message': '邮件发送失败'})

if __name__ == '__main__':
    app.run(debug=True)
```

### 步骤4：部署后端API

将后端端API部署到服务器，例如：
- Heroku
- AWS
- Google Cloud
- 阿里云服务器

### 步骤5：测试表单提交

完成以上述步骤后，测试表单提交功能，确保：
1. 表单数据能够正确正确发送到指定邮箱
2. 成功后显示弹窗
3. 错误时显示适当的错误信息

## 替代方案：使用第三方服务

如果不想搭建自己的后端，也可以使用以下第三方服务：

1. **EmailJS**: https://www.emailjs.com/
   - 允许直接从前端发送邮件
   - 需要注册账户并配置邮件模板

2. **Formspark**: https://submit-form.com/
   - 类似Formspree的表单处理服务
   - 提供免费和付费计划

3. **Mailchimp**: https://mailchimp.com/
   - 主要用于邮件营销，但也可以处理表单提交

这些服务通常提供简单的集成方式，只需几行代码即可实现表单提交功能。

## 安全考虑

在实现表单提交功能时，请考虑以下安全因素：

1. **防止垃圾邮件**：添加验证码或其他验证机制
2. **数据验证**：在后端再次验证表单数据
3. **敏感信息保护**：不要存储或传输不必要的敏感信息
4. **API密钥安全**：不要在前端代码中暴露API密钥或密码
5. **HTTPS**：使用HTTPS确保数据传输安全

通过以上步骤，你可以将当前的模拟表单提交功能替换为实际的后端API集成，实现表单数据直接发送到指定邮箱的功能。
