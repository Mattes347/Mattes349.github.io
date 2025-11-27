# 直播间网络配置与直播操作系统

这是一个模拟直播间网络配置与直播操作的前端应用，支持设备连接、网络设置、直播启动、观众互动等功能。

## 功能特性

- **设备选择与连接**：支持连接手机、电脑、路由器、摄像头和服务器
- **网络设置**：配置IP地址、WiFi名称和密码
- **网络测试**：支持ping、ipconfig、help等命令
- **直播功能**：开启/关闭直播，支持上传直播背景（图片或视频）
- **服务器配置**：设置服务器参数并生成可直接访问的直播链接
- **观众互动**：支持观众连接直播和实时聊天
- **多视角切换**：支持主播视角和观众视角切换

## 技术栈

- React 18+
- TypeScript
- Tailwind CSS
- Framer Motion (动画效果)
- Lucide React (图标)
- Sonner (消息提示)

## 快速开始

### 前提条件

- Node.js 18+
- pnpm (推荐) 或 npm/yarn

### 安装依赖

```bash
pnpm install
# 或
npm install
# 或
yarn install
```

### 本地开发

```bash
pnpm dev
# 或
npm run dev
# 或
yarn dev
```

应用将在 http://localhost:3000 启动。

## 打包部署

### 构建项目

```bash
pnpm build
# 或
npm run build
# 或
yarn build
```

构建后的文件将生成在 `dist/static` 目录中。

### 部署选项

#### 1. 使用静态网站托管服务

您可以将 `dist/static` 目录中的文件部署到任何静态网站托管服务，例如：

- **Vercel**：https://vercel.com/
- **Netlify**：https://www.netlify.com/
- **GitHub Pages**：https://pages.github.com/
- **Cloudflare Pages**：https://pages.cloudflare.com/

这些服务通常提供简单的拖放界面或CLI工具来部署静态网站，并会为您的项目提供一个可访问的URL。

#### 2. 部署到自己的服务器

1. 将 `dist/static` 目录中的所有文件上传到您的Web服务器
2. 确保您的服务器正确配置了静态文件服务
3. 通过服务器的域名或IP地址访问您的应用

#### 3. 使用Docker部署

您可以使用Nginx容器来部署静态网站：

```dockerfile
# 创建Dockerfile
FROM nginx:alpine
COPY dist/static /usr/share/nginx/html
EXPOSE 80
```

然后构建和运行容器：

```bash
docker build -t live-stream-config .
docker run -p 80:80 live-stream-config
```

## 如何获取可直接访问的链接

1. 按照上面的步骤构建项目
2. 将构建好的文件部署到静态网站托管服务或您自己的服务器
3. 部署完成后，服务提供商会为您提供一个可直接访问的URL
4. 用户可以通过这个URL访问您的直播间网络配置系统

## 使用说明

1. 连接设备（手机、电脑、路由器、服务器和摄像头）
2. 配置网络参数
3. 连接服务器并设置服务器参数
4. 开启摄像头并设置直播背景（可选）
5. 点击"开始直播"按钮
6. 系统会自动生成直播链接
7. 观众可以通过链接直接访问直播
8. 使用聊天功能进行互动

## 注意事项

- 本应用是前端模拟应用，实际的直播功能需要后端服务支持
- 摄像头功能使用浏览器的MediaDevices API，需要用户授权
- 文件上传功能仅在前端处理，实际应用中应上传到服务器

## License

MIT