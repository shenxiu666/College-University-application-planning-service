# College/University Application Planning Service

> 专为江西省高考考生设计的志愿填报辅助工具。输入高考分数与选科，系统根据一分一段表自动换算近三年等效分，展示可报考的大学和专业，并支持收藏、历史记录与大学详情查阅。

## ✨ 特性
- 📊 **智能分数转换**：基于官方一分一段表，将当年分数转换为近三年等效分。
- 🎯 **灵活筛选**：可按年份独立筛选，或综合查看哪些年份可上/不能上。
- 🏫 **大学详情**：提供官网、断电限电情况、宿舍条件以及来自“大学生活质量指北”的社区评价。
- 🔐 **用户系统**：邮箱注册登录，保存个人搜索历史、访问足迹与收藏列表。
- 🔄 **数据与代码分离**：所有录取数据、一分一段表、大学信息均为外部文件，轻松替换为2026年新数据。

## 🚀 快速开始（Docker）
```bash
git clone https://github.com/your-username/college-planning-service.git
cd college-planning-service
docker-compose up -d
