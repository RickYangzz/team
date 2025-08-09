# 测试工程师产出物标准 - 1-10 搭建期

> **在产品搭建期，测试工程师的核心任务是建立完整的测试体系，构建自动化测试框架，支撑团队的快速迭代和质量保障。**

---

## 🎯 核心目标与挑战

### 主要目标
- 建立完整的测试管理体系和流程
- 构建可复用的自动化测试框架
- 建立性能测试基线和监控体系
- 实现测试与CI/CD流程的深度集成

### 典型挑战
- 平衡测试覆盖度与开发效率
- 选择合适的测试工具和框架
- 建立测试数据管理策略
- 培养团队的质量意识

---

## 📋 阶段核心产出物详解

### 1. 测试框架搭建 (Must Have)

**目标：** 构建统一的自动化测试框架

#### 📄 测试框架架构设计：

```markdown
# 自动化测试框架架构

## 1. 测试框架分层设计
```
业务测试层 (Business Test Layer)
├── 页面对象模型 (Page Object Model)
├── 业务场景测试 (Business Scenario Tests)  
└── 端到端测试 (E2E Tests)
                    ↑
服务测试层 (Service Test Layer)
├── API测试 (API Tests)
├── 契约测试 (Contract Tests)
└── 集成测试 (Integration Tests)
                    ↑
单元测试层 (Unit Test Layer)
├── 单元测试 (Unit Tests)
├── 组件测试 (Component Tests)
└── Mock测试 (Mock Tests)
                    ↑
基础设施层 (Infrastructure Layer)
├── 测试工具集成 (Test Tools)
├── 测试数据管理 (Test Data)
├── 测试环境管理 (Test Environment)
└── 测试报告系统 (Test Reporting)
```

## 2. 前端自动化测试框架
### Playwright + TypeScript框架
```typescript
// tests/base/BasePage.ts
export class BasePage {
    protected page: Page;
    protected baseUrl: string;

    constructor(page: Page) {
        this.page = page;
        this.baseUrl = process.env.BASE_URL || 'http://localhost:3000';
    }

    async goto(path: string = '') {
        await this.page.goto(`${this.baseUrl}${path}`);
    }

    async waitForPageLoad() {
        await this.page.waitForLoadState('networkidle');
    }

    async takeScreenshot(name: string) {
        await this.page.screenshot({ 
            path: `screenshots/${name}.png`,
            fullPage: true 
        });
    }
}

// tests/pages/LoginPage.ts
export class LoginPage extends BasePage {
    private readonly phoneInput = '[data-testid="phone-input"]';
    private readonly passwordInput = '[data-testid="password-input"]';
    private readonly loginButton = '[data-testid="login-button"]';
    private readonly errorMessage = '[data-testid="error-message"]';

    async login(phone: string, password: string) {
        await this.page.fill(this.phoneInput, phone);
        await this.page.fill(this.passwordInput, password);
        await this.page.click(this.loginButton);
    }

    async getErrorMessage(): Promise<string> {
        return await this.page.textContent(this.errorMessage) || '';
    }

    async isLoginSuccessful(): Promise<boolean> {
        return await this.page.waitForURL(/\/dashboard/, { timeout: 5000 })
            .then(() => true)
            .catch(() => false);
    }
}

// tests/fixtures/userFixture.ts
export const userFixture = {
    validUser: {
        phone: '13800138000',
        password: 'Test123456',
        userName: '测试用户'
    },
    
    invalidUser: {
        phone: '13800138001',
        password: 'WrongPassword'
    }
};

// tests/specs/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { userFixture } from '../fixtures/userFixture';

test.describe('用户登录功能', () => {
    let loginPage: LoginPage;

    test.beforeEach(async ({ page }) => {
        loginPage = new LoginPage(page);
        await loginPage.goto('/login');
    });

    test('正常登录流程', async () => {
        await loginPage.login(
            userFixture.validUser.phone, 
            userFixture.validUser.password
        );
        
        const isSuccess = await loginPage.isLoginSuccessful();
        expect(isSuccess).toBe(true);
    });

    test('密码错误登录失败', async () => {
        await loginPage.login(
            userFixture.validUser.phone,
            userFixture.invalidUser.password
        );
        
        const errorMessage = await loginPage.getErrorMessage();
        expect(errorMessage).toContain('密码错误');
    });
});
```

### 配置文件管理
```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
    testDir: './tests',
    fullyParallel: true,
    forbidOnly: !!process.env.CI,
    retries: process.env.CI ? 2 : 0,
    workers: process.env.CI ? 1 : undefined,
    reporter: [
        ['html', { outputFolder: 'test-results/html-report' }],
        ['junit', { outputFile: 'test-results/junit-report.xml' }],
        ['allure-playwright', { outputFolder: 'test-results/allure-results' }]
    ],
    use: {
        baseURL: process.env.BASE_URL || 'http://localhost:3000',
        trace: 'on-first-retry',
        screenshot: 'only-on-failure',
        video: 'retain-on-failure'
    },
    projects: [
        {
            name: 'chromium',
            use: { ...devices['Desktop Chrome'] },
        },
        {
            name: 'firefox',
            use: { ...devices['Desktop Firefox'] },
        },
        {
            name: 'webkit',
            use: { ...devices['Desktop Safari'] },
        },
        {
            name: 'mobile-chrome',
            use: { ...devices['Pixel 5'] },
        }
    ],
    webServer: {
        command: 'npm run start:test',
        url: 'http://localhost:3000',
        reuseExistingServer: !process.env.CI,
    }
});
```

## 3. 后端API测试框架
### Jest + SuperTest框架
```javascript
// tests/utils/apiClient.js
const request = require('supertest');
const app = require('../../src/app');

class ApiClient {
    constructor() {
        this.client = request(app);
        this.authToken = null;
    }

    setAuthToken(token) {
        this.authToken = token;
        return this;
    }

    async get(endpoint) {
        const req = this.client.get(endpoint);
        if (this.authToken) {
            req.set('Authorization', `Bearer ${this.authToken}`);
        }
        return req;
    }

    async post(endpoint, data) {
        const req = this.client.post(endpoint).send(data);
        if (this.authToken) {
            req.set('Authorization', `Bearer ${this.authToken}`);
        }
        return req;
    }

    async login(phone, password) {
        const response = await this.post('/api/v1/auth/login', {
            phone,
            password
        });
        
        if (response.status === 200 && response.body.data.token) {
            this.setAuthToken(response.body.data.token);
        }
        
        return response;
    }
}

module.exports = ApiClient;

// tests/api/auth.test.js
const ApiClient = require('../utils/apiClient');
const { setupTestDb, teardownTestDb } = require('../utils/testDb');

describe('认证API测试', () => {
    let apiClient;

    beforeAll(async () => {
        await setupTestDb();
        apiClient = new ApiClient();
    });

    afterAll(async () => {
        await teardownTestDb();
    });

    describe('POST /api/v1/auth/register', () => {
        test('正常注册成功', async () => {
            const userData = {
                phone: '13900139000',
                code: '123456',
                password: 'Test123456'
            };

            const response = await apiClient.post('/api/v1/auth/register', userData);

            expect(response.status).toBe(200);
            expect(response.body).toMatchObject({
                code: 0,
                message: '注册成功',
                data: {
                    userId: expect.any(Number),
                    token: expect.any(String)
                }
            });
        });

        test('手机号已注册', async () => {
            const userData = {
                phone: '13800138000', // 已存在的手机号
                code: '123456',
                password: 'Test123456'
            };

            const response = await apiClient.post('/api/v1/auth/register', userData);

            expect(response.status).toBe(400);
            expect(response.body).toMatchObject({
                code: 1001,
                message: '手机号已注册'
            });
        });
    });

    describe('POST /api/v1/auth/login', () => {
        test('正常登录成功', async () => {
            const response = await apiClient.login('13800138000', 'Test123456');

            expect(response.status).toBe(200);
            expect(response.body.data).toHaveProperty('token');
            expect(response.body.data).toHaveProperty('userInfo');
        });
    });
});
```
```

---

### 2. 测试用例库建设 (Must Have)

**目标：** 建立完整的测试用例管理体系

#### 📄 测试用例库架构：

```markdown
# 测试用例库管理体系

## 1. 测试用例分类体系
### 按功能模块分类
```
测试用例库
├── 用户管理模块
│   ├── 用户注册
│   ├── 用户登录
│   ├── 用户资料管理
│   └── 密码管理
├── 商品管理模块
│   ├── 商品列表
│   ├── 商品详情
│   ├── 商品搜索
│   └── 商品分类
├── 订单管理模块
│   ├── 下单流程
│   ├── 订单支付
│   ├── 订单状态
│   └── 退款处理
└── 系统管理模块
    ├── 权限管理
    ├── 系统配置
    └── 数据备份
```

### 按测试类型分类
- **功能测试用例**：正常流程、异常流程、边界测试
- **性能测试用例**：负载测试、压力测试、稳定性测试
- **安全测试用例**：认证授权、数据安全、接口安全
- **兼容性测试用例**：浏览器、设备、操作系统

## 2. 测试用例设计规范
### 用例编写模板
```
用例编号: TC_USER_LOGIN_001
用例标题: 用户使用正确用户名密码登录
所属模块: 用户管理-用户登录
用例类型: 功能测试
优先级: P0
设计人员: 张测试
设计日期: 2025-08-09

前置条件:
1. 用户已注册账号
2. 账号状态为正常
3. 浏览器已清空缓存

测试步骤:
步骤1: 打开登录页面
步骤2: 输入用户名 "testuser"
步骤3: 输入密码 "Test123456"
步骤4: 点击登录按钮

预期结果:
1. 系统验证用户名密码正确
2. 跳转到用户首页
3. 显示用户欢迎信息
4. 登录状态保持有效

测试数据:
- 用户名: testuser
- 密码: Test123456

关联需求: REQ-USER-001
关联缺陷: 无
自动化状态: 已自动化
```

## 3. 测试用例管理工具
### TestLink集成配置
```php
// testlink_config.php
<?php
define('DB_TYPE', 'mysql');
define('DB_USER', 'testlink_user');
define('DB_PASS', 'password');
define('DB_HOST', 'localhost');
define('DB_NAME', 'testlink');

// 项目配置
$tlCfg->default_language = 'zh_CN';
$tlCfg->log_level = 'INFO';
$tlCfg->exec_cfg->enable_test_automation = TRUE;

// API配置
$tlCfg->api->enabled = TRUE;
$tlCfg->api->token_access->enabled = TRUE;
?>
```

### 用例导入导出脚本
```python
# testcase_manager.py
import json
import mysql.connector
from typing import List, Dict

class TestCaseManager:
    def __init__(self, db_config: Dict):
        self.db = mysql.connector.connect(**db_config)
        
    def export_testcases(self, project_id: int) -> List[Dict]:
        """导出测试用例"""
        cursor = self.db.cursor(dictionary=True)
        query = """
        SELECT 
            tc.id,
            tc.name,
            tc.summary,
            tc.preconditions,
            tc.importance,
            ts.step_number,
            ts.actions,
            ts.expected_results
        FROM tcversions tc
        JOIN tcsteps ts ON tc.id = ts.tcversion_id
        WHERE tc.testcase_id IN (
            SELECT id FROM nodes_hierarchy 
            WHERE parent_id = %s
        )
        ORDER BY tc.id, ts.step_number
        """
        
        cursor.execute(query, (project_id,))
        results = cursor.fetchall()
        
        # 组织数据结构
        testcases = {}
        for row in results:
            tc_id = row['id']
            if tc_id not in testcases:
                testcases[tc_id] = {
                    'id': tc_id,
                    'name': row['name'],
                    'summary': row['summary'],
                    'preconditions': row['preconditions'],
                    'importance': row['importance'],
                    'steps': []
                }
            
            testcases[tc_id]['steps'].append({
                'step_number': row['step_number'],
                'actions': row['actions'],
                'expected_results': row['expected_results']
            })
        
        return list(testcases.values())
    
    def import_testcases_from_excel(self, file_path: str, project_id: int):
        """从Excel导入测试用例"""
        import pandas as pd
        
        df = pd.read_excel(file_path)
        cursor = self.db.cursor()
        
        for index, row in df.iterrows():
            # 插入测试用例
            insert_query = """
            INSERT INTO tcversions (
                testcase_id, name, summary, preconditions, 
                importance, author_id, creation_ts
            ) VALUES (%s, %s, %s, %s, %s, %s, NOW())
            """
            
            cursor.execute(insert_query, (
                row['testcase_id'],
                row['name'],
                row['summary'],
                row['preconditions'],
                row['importance'],
                1  # author_id
            ))
            
            tcversion_id = cursor.lastrowid
            
            # 插入测试步骤
            steps = json.loads(row['steps'])
            for step in steps:
                step_query = """
                INSERT INTO tcsteps (
                    tcversion_id, step_number, actions, expected_results
                ) VALUES (%s, %s, %s, %s)
                """
                
                cursor.execute(step_query, (
                    tcversion_id,
                    step['step_number'],
                    step['actions'],
                    step['expected_results']
                ))
        
        self.db.commit()
        cursor.close()
```

## 4. 用例评审流程
### 评审检查清单
```markdown
## 测试用例评审检查清单

### 基本信息检查
- [ ] 用例编号唯一且符合命名规范
- [ ] 用例标题简洁明确
- [ ] 所属模块分类正确
- [ ] 优先级设置合理
- [ ] 设计人员和日期完整

### 内容质量检查
- [ ] 前置条件明确且可执行
- [ ] 测试步骤清晰且可操作
- [ ] 预期结果具体且可验证
- [ ] 测试数据准备充分
- [ ] 异常场景考虑完整

### 可执行性检查
- [ ] 步骤执行时间合理(<5分钟)
- [ ] 测试环境要求明确
- [ ] 测试数据获取便捷
- [ ] 结果判断标准客观

### 覆盖性检查
- [ ] 需求覆盖完整
- [ ] 业务场景覆盖充分
- [ ] 边界条件覆盖全面
- [ ] 异常情况覆盖合理
```
```

---

### 3. 持续集成测试 (Must Have)

**目标：** 实现测试与CI/CD流程的深度集成

#### 📄 CI/CD测试集成方案：

```yaml
# .github/workflows/ci.yml
name: 持续集成测试流水线

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  # 代码质量检查
  code-quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: ESLint检查
        run: npm run lint
      
      - name: TypeScript类型检查
        run: npm run type-check
      
      - name: 代码覆盖率检查
        run: npm run test:coverage
        
      - name: SonarQube代码扫描
        uses: sonarqube-quality-gate-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  # 单元测试
  unit-tests:
    runs-on: ubuntu-latest
    needs: code-quality
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: 运行单元测试
        run: npm run test:unit
        
      - name: 上传测试报告
        uses: actions/upload-artifact@v3
        with:
          name: unit-test-results
          path: test-results/unit/

  # 集成测试
  integration-tests:
    runs-on: ubuntu-latest
    needs: unit-tests
    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: test123
          MYSQL_DATABASE: testdb
        options: >-
          --health-cmd="mysqladmin ping"
          --health-interval=10s
          --health-timeout=5s
          --health-retries=3
      
      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 3
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: 数据库初始化
        run: npm run db:migrate
        env:
          DB_HOST: localhost
          DB_PORT: 3306
          DB_USERNAME: root
          DB_PASSWORD: test123
          DB_NAME: testdb
      
      - name: 运行集成测试
        run: npm run test:integration
        env:
          DB_HOST: localhost
          REDIS_HOST: localhost
      
      - name: 上传测试报告
        uses: actions/upload-artifact@v3
        with:
          name: integration-test-results
          path: test-results/integration/

  # E2E测试
  e2e-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Install Playwright Browsers
        run: npx playwright install --with-deps
      
      - name: 启动应用服务
        run: |
          npm run build
          npm run start:test &
          npx wait-on http://localhost:3000
      
      - name: 运行E2E测试
        run: npx playwright test
        env:
          BASE_URL: http://localhost:3000
      
      - name: 上传测试报告
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: test-results/
          retention-days: 30

  # 性能测试
  performance-tests:
    runs-on: ubuntu-latest
    needs: integration-tests
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
      
      - name: 运行性能测试
        run: |
          docker run --rm -v $(pwd):/workspace \
            loadimpact/k6 run /workspace/tests/performance/load-test.js
      
      - name: 性能报告分析
        run: npm run perf:analyze

  # 安全测试
  security-tests:
    runs-on: ubuntu-latest
    needs: code-quality
    steps:
      - uses: actions/checkout@v3
      
      - name: OWASP依赖检查
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'test-project'
          path: '.'
          format: 'HTML'
      
      - name: 安全漏洞扫描
        run: npm audit --audit-level high
      
      - name: 上传安全报告
        uses: actions/upload-artifact@v3
        with:
          name: security-report
          path: reports/

  # 测试结果汇总
  test-summary:
    runs-on: ubuntu-latest
    needs: [unit-tests, integration-tests, e2e-tests]
    if: always()
    steps:
      - name: 下载测试报告
        uses: actions/download-artifact@v3
      
      - name: 生成测试汇总报告
        run: |
          python scripts/generate-test-summary.py \
            --unit-results unit-test-results/ \
            --integration-results integration-test-results/ \
            --e2e-results playwright-report/
      
      - name: 发送测试通知
        uses: 8398a7/action-slack@v3
        with:
          status: ${{ job.status }}
          channel: '#qa-team'
          webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

#### 🔧 测试环境管理：

```bash
#!/bin/bash
# scripts/setup-test-env.sh

set -e

echo "🚀 开始设置测试环境..."

# 1. 创建测试数据库
echo "📊 创建测试数据库..."
mysql -h $DB_HOST -u $DB_USER -p$DB_PASSWORD -e "
  DROP DATABASE IF EXISTS ${DB_NAME}_test;
  CREATE DATABASE ${DB_NAME}_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
"

# 2. 导入测试数据
echo "📥 导入测试数据..."
mysql -h $DB_HOST -u $DB_USER -p$DB_PASSWORD ${DB_NAME}_test < tests/fixtures/test-data.sql

# 3. 启动Redis测试实例
echo "🔴 启动Redis测试实例..."
redis-server --port 6380 --daemonize yes --loglevel notice

# 4. 清理缓存
echo "🧹 清理测试缓存..."
redis-cli -p 6380 FLUSHALL

# 5. 设置环境变量
echo "⚙️  设置测试环境变量..."
export NODE_ENV=test
export DB_NAME=${DB_NAME}_test
export REDIS_PORT=6380
export LOG_LEVEL=error

echo "✅ 测试环境设置完成!"

# 6. 健康检查
echo "🏥 执行健康检查..."
curl -f http://localhost:3000/health || exit 1
echo "✅ 应用服务健康检查通过!"
```

#### 📊 测试报告集成：

```python
# scripts/generate-test-summary.py
import json
import xml.etree.ElementTree as ET
from datetime import datetime
import argparse

class TestSummaryGenerator:
    def __init__(self):
        self.summary = {
            'timestamp': datetime.now().isoformat(),
            'total_tests': 0,
            'passed_tests': 0,
            'failed_tests': 0,
            'skipped_tests': 0,
            'test_suites': {}
        }
    
    def parse_junit_report(self, file_path: str, suite_name: str):
        """解析JUnit格式测试报告"""
        tree = ET.parse(file_path)
        root = tree.getroot()
        
        suite_info = {
            'total': int(root.get('tests', 0)),
            'failures': int(root.get('failures', 0)),
            'errors': int(root.get('errors', 0)),
            'skipped': int(root.get('skipped', 0)),
            'time': float(root.get('time', 0))
        }
        
        suite_info['passed'] = suite_info['total'] - suite_info['failures'] - suite_info['errors'] - suite_info['skipped']
        
        self.summary['test_suites'][suite_name] = suite_info
        self.summary['total_tests'] += suite_info['total']
        self.summary['passed_tests'] += suite_info['passed']
        self.summary['failed_tests'] += suite_info['failures'] + suite_info['errors']
        self.summary['skipped_tests'] += suite_info['skipped']
    
    def parse_playwright_report(self, file_path: str):
        """解析Playwright测试报告"""
        with open(file_path, 'r') as f:
            data = json.load(f)
        
        suite_info = {
            'total': len(data['tests']),
            'passed': len([t for t in data['tests'] if t['outcome'] == 'expected']),
            'failed': len([t for t in data['tests'] if t['outcome'] == 'unexpected']),
            'skipped': len([t for t in data['tests'] if t['outcome'] == 'skipped']),
            'time': data['stats']['duration']
        }
        
        self.summary['test_suites']['e2e'] = suite_info
        self.summary['total_tests'] += suite_info['total']
        self.summary['passed_tests'] += suite_info['passed']
        self.summary['failed_tests'] += suite_info['failed']
        self.summary['skipped_tests'] += suite_info['skipped']
    
    def generate_html_report(self, output_path: str):
        """生成HTML格式测试报告"""
        html_template = """
        <!DOCTYPE html>
        <html>
        <head>
            <title>测试汇总报告</title>
            <style>
                body { font-family: Arial, sans-serif; margin: 20px; }
                .summary { background: #f5f5f5; padding: 20px; border-radius: 5px; }
                .passed { color: #28a745; }
                .failed { color: #dc3545; }
                .skipped { color: #ffc107; }
                table { width: 100%; border-collapse: collapse; margin-top: 20px; }
                th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
                th { background-color: #f2f2f2; }
            </style>
        </head>
        <body>
            <h1>测试汇总报告</h1>
            <div class="summary">
                <h2>总体概况</h2>
                <p>执行时间: {timestamp}</p>
                <p>总测试数: {total_tests}</p>
                <p class="passed">✅ 通过: {passed_tests}</p>
                <p class="failed">❌ 失败: {failed_tests}</p>
                <p class="skipped">⏭️ 跳过: {skipped_tests}</p>
                <p>通过率: {pass_rate:.1%}</p>
            </div>
            
            <h2>测试套件详情</h2>
            <table>
                <tr>
                    <th>测试套件</th>
                    <th>总数</th>
                    <th>通过</th>
                    <th>失败</th>
                    <th>跳过</th>
                    <th>耗时(秒)</th>
                    <th>通过率</th>
                </tr>
                {suite_rows}
            </table>
        </body>
        </html>
        """
        
        suite_rows = ""
        for suite_name, suite_info in self.summary['test_suites'].items():
            pass_rate = suite_info['passed'] / suite_info['total'] if suite_info['total'] > 0 else 0
            suite_rows += f"""
                <tr>
                    <td>{suite_name}</td>
                    <td>{suite_info['total']}</td>
                    <td class="passed">{suite_info['passed']}</td>
                    <td class="failed">{suite_info['failed']}</td>
                    <td class="skipped">{suite_info.get('skipped', 0)}</td>
                    <td>{suite_info.get('time', 0):.2f}</td>
                    <td>{pass_rate:.1%}</td>
                </tr>
            """
        
        pass_rate = self.summary['passed_tests'] / self.summary['total_tests'] if self.summary['total_tests'] > 0 else 0
        
        html_content = html_template.format(
            timestamp=self.summary['timestamp'],
            total_tests=self.summary['total_tests'],
            passed_tests=self.summary['passed_tests'],
            failed_tests=self.summary['failed_tests'],
            skipped_tests=self.summary['skipped_tests'],
            pass_rate=pass_rate,
            suite_rows=suite_rows
        )
        
        with open(output_path, 'w', encoding='utf-8') as f:
            f.write(html_content)

if __name__ == '__main__':
    parser = argparse.ArgumentParser(description='生成测试汇总报告')
    parser.add_argument('--unit-results', required=True, help='单元测试结果目录')
    parser.add_argument('--integration-results', required=True, help='集成测试结果目录')
    parser.add_argument('--e2e-results', required=True, help='E2E测试结果目录')
    
    args = parser.parse_args()
    
    generator = TestSummaryGenerator()
    
    # 解析各类测试报告
    generator.parse_junit_report(f"{args.unit_results}/junit.xml", "单元测试")
    generator.parse_junit_report(f"{args.integration_results}/junit.xml", "集成测试")
    generator.parse_playwright_report(f"{args.e2e_results}/results.json")
    
    # 生成汇总报告
    generator.generate_html_report("test-summary.html")
    
    print("✅ 测试汇总报告生成完成: test-summary.html")
```
```

现在由于篇幅限制，我先完成QA工程师的1-10阶段文档。接下来我会继续创建其他阶段和其他角色的详细文档。您希望我继续完成QA工程师的剩余阶段，还是开始下一个角色？