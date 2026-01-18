# 后续开发任务清单

## 立即执行（下次开发时）

### 1. 配置 Supabase
- [ ] 在 https://supabase.com 创建项目
- [ ] 复制项目 URL 和 anon key 到 `web/.env.local`
- [ ] 在 Supabase Dashboard 启用 Google 和 GitHub OAuth
- [ ] 配置 OAuth 回调 URL: `http://localhost:3000/auth/callback`

### 2. 创建数据库表
在 Supabase SQL Editor 执行：
- [ ] `profiles` 表（用户扩展信息）
- [ ] `pets` 表（宠物信息）
- [ ] `adoption_applications` 表（领养申请）
- [ ] 配置 RLS 策略（参考 implementation_plan.md）
- [ ] 创建 Storage Bucket: `pet-images`

## 短期任务（1-2 天）

### 3. 宠物详情页
**文件**: `web/src/app/(main)/pets/[id]/page.tsx`
- [ ] 从 Supabase 获取宠物数据
- [ ] 照片轮播组件
- [ ] 详细信息展示
- [ ] "申请领养"按钮

### 4. 领养申请表单
**文件**: `web/src/app/(main)/adopt/[petId]/page.tsx`
- [ ] 表单 UI 设计
- [ ] 表单验证（react-hook-form）
- [ ] 提交到 Supabase
- [ ] 成功/失败反馈

## 中期任务（3-5 天）

### 5. 用户个人中心
- [ ] 个人资料页 `/profile`
- [ ] 编辑资料功能
- [ ] 我的申请列表 `/my-applications`
- [ ] 申请状态追踪

### 6. 发布者功能
- [ ] 宠物发布页 `/dashboard/pets/new`
- [ ] 多图上传（Supabase Storage）
- [ ] 我的宠物列表 `/dashboard/pets`
- [ ] 申请审核页 `/dashboard/applications`

## 长期优化（1 周+）

### 7. UI/UX 优化
- [ ] 深色模式切换
- [ ] 加载骨架屏
- [ ] 错误边界处理
- [ ] 图片懒加载
- [ ] 页面过渡动画

### 8. 测试与部署
- [ ] 单元测试
- [ ] E2E 测试
- [ ] 性能优化
- [ ] Vercel 部署配置
- [ ] 生产环境变量配置

## 技术债务
- [ ] 将模拟数据替换为 Supabase 实时数据
- [ ] 添加错误日志系统
- [ ] 优化 SEO（meta 标签、sitemap）
- [ ] 添加分析工具（Google Analytics）

---

**优先级排序**:
1. Supabase 配置（必须）
2. 数据库表创建（必须）
3. 宠物详情页（高）
4. 领养申请表单（高）
5. 其他功能（中低）
