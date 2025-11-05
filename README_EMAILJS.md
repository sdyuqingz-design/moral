# EmailJS 配置指南

## 概述
本项目使用EmailJS服务实现表单数据直接发送到指定邮箱的功能。EmailJS是一个允许直接从前端发送电子邮件的服务，无需后端服务器。

## 配置步骤

### 1. 注册EmailJS账户
1. 访问 [EmailJS官网](https://www.emailjs.com/)
2. 使用Google账户或邮箱注册一个免费账户
3. 登录到EmailJS控制台

### 2. 创建邮件服务
1. 在EmailJS控制台左侧菜单中，点击"Email Services"
2. 点击"Add New Service"按钮
3. 选择一个支持的邮件服务提供商（推荐使用Gmail）
4. 按照提示授权EmailJS访问您的邮箱账户
   - 注意：授权时必须勾选"Send email on your behalf"权限
5. 成功添加后，您将获得一个**Service ID**，记录下来备用

### 3. 创建邮件模板
1. 在EmailJS控制台左侧菜单中，点击"Email Templates"
2. 点击"Create New Template"按钮
3. 设置模板名称（例如："社会心理学研究被试报名"）
4. 配置邮件内容：
   - **收件人邮箱**：填写 `moralparochialism@outlook.com`
   - **主题**：可以使用 `来自{{name}}的社会心理学研究被试报名`
   - **内容**：使用以下模板：
     ```html
     <h2>新的研究被试报名</h2>
     <p><strong>姓名：</strong> {{name}}</p>
     <p><strong>学号：</strong> {{student-id}}</p>
     <p><strong>电子邮箱：</strong> {{email}}</p>
     <p><strong>手机号码：</strong> {{phone}}</p>
     <p><strong>修读课程：</strong> {{course}}</p>
     <p><strong>可参与时间：</strong> {{availability}}</p>
     ```
5. 保存模板后，您将获得一个**Template ID**，记录下来备用

### 4. 获取公钥
1. 在EmailJS控制台左侧菜单中，点击"Account"
2. 在"API Keys"部分找到**Public Key**
3. 复制此公钥备用

### 5. 更新网站代码
1. 打开 `index.html` 文件
2. 找到EmailJS初始化代码部分：
   ```javascript
   emailjs.init({
       publicKey: "YOUR_PUBLIC_KEY",
   });
   ```
3. 将 `YOUR_PUBLIC_KEY` 替换为您的公钥
4. 找到表单提交处理函数中的EmailJS发送代码：
   ```javascript
   emailjs.sendForm('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', signupForm)
   ```
5. 将 `YOUR_SERVICE_ID` 替换为您的服务ID
6. 将 `YOUR_TEMPLATE_ID` 替换为您的模板ID

### 6. 测试表单提交
1. 保存修改后的 `index.html` 文件
2. 打开网站并填写表单
3. 点击"提交报名"按钮
4. 检查您的邮箱（moralparochialism@outlook.com）是否收到邮件

## 注意事项

### 免费账户限制
- 每月最多发送200封邮件
- 最多支持保存5个模板
- 邮件底部会有EmailJS的标识

### 常见问题解决

#### 1. 邮件发送失败
- 检查Service ID、Template ID和Public Key是否正确
- 确保邮箱服务授权时勾选了所有必要权限
- 检查邮箱账户是否正常工作

#### 2. 表单数据未正确显示在邮件中
- 确保表单字段的`name`属性与邮件模板中的变量名一致
- 检查模板中的变量是否使用了正确的格式：`{{variable_name}}`

#### 3. 跨域问题
- EmailJS已经处理了跨域问题，无需额外配置

### 微信兼容性
- EmailJS在微信内置浏览器中可以正常工作
- 确保用户允许微信访问网络

## 替代方案

如果EmailJS无法满足您的需求，可以考虑以下替代方案：

1. **SendGrid**：提供更强大的邮件发送功能，免费计划每天可发送100封邮件
2. **Mailgun**：提供更多高级功能，免费计划每月可发送10,000封邮件
3. **搭建自己的后端API**：使用Node.js、Python等语言创建邮件发送API

详细的后端API实现方案请参考 `README_API.md` 文件。
