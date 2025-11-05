# 使用Formspree实现表单直接发送邮件功能

## 概述

本项目已集成Formspree服务，实现了表单数据直接发送到指定邮箱的功能，无需用户手动打开邮箱客户端。

## Formspree配置说明

### 当前配置

- **表单提交URL**: `https://formspree.io/f/mayglbzw`
- **接收邮件地址**: `moralparochialism@outlook.com` (已在Formspree后台配置)
- **邮件主题**: `社会心理学研究被试报名` (通过隐藏字段配置)
- **成功跳转**: 返回当前页面并显示成功弹窗 (通过隐藏字段配置)

### 隐藏字段说明

```html
<!-- 设置邮件主题 -->
<input type="hidden" name="_subject" value="社会心理学研究被试报名">

<!-- 设置成功后跳转页面 -->
<input type="hidden" name="_next" value="#success">

<!-- 防垃圾邮件机制 -->
<input type="hidden" name="_gotcha" style="display:none">
```

### 如何修改接收邮箱

1. **方法一：使用自己的Formspree账户**
   - 访问 [Formspree官网](https://formspree.io/) 注册免费账户
   - 创建新表单，获取表单ID
   - 修改HTML表单的`action`属性为 `https://formspree.io/f/你的表单ID`
   - 在Formspree后台配置接收邮件地址为 `moralparochialism@outlook.com`

2. **方法二：使用现有配置**
   - 当前配置已指向 `moralparochialism@outlook.com`
   - 如需修改，需要访问Formspree账户后台进行配置变更

### 免费版限制

Formspree免费版有以下限制：
- 每月最多接收1000条表单提交
- 不支持自定义域名
- 不支持高级功能如文件上传、自定义邮件模板等

### 验证邮箱所有权

首次使用Formspree时，需要验证接收邮箱的所有权：
1. 访问网站并提交一次表单
2. 查看接收邮箱，会收到Formspree的验证邮件
3. 点击邮件中的验证链接完成验证

### 查看表单提交记录

登录Formspree账户后，可以在后台查看所有表单提交记录，包括：
- 提交时间
- 提交者信息
- 表单内容
- IP地址等

### 常见问题解决

1. **表单提交后没有收到邮件**
   - 检查邮箱是否已验证
   - 检查垃圾邮件文件夹
   - 确认Formspree账户是否有提交记录

2. **表单提交后显示错误**
   - 检查表单字段是否正确配置
   - 确认Formspree账户是否有剩余提交额度

3. **成功跳转不生效**
   - 检查`_next`字段是否正确配置
   - 确保URL格式正确

### 进阶功能

如需更多功能，可以考虑升级到Formspree付费版，或使用其他类似服务：
- **Formspark**: https://submit-form.com/
- **EmailJS**: https://www.emailjs.com/
- **FormtoEmail**: https://www.form-to-email.com/

这些服务提供更多高级功能，如自定义邮件模板、文件上传、验证码等。
