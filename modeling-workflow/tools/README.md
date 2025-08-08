# 架构建模工具集

这个目录包含各种提升架构建模效率的自动化工具、脚本和实用程序，帮助团队实现 diagrams-as-code 和架构即代码的最佳实践。

## 工具分类

### 🔧 代码生成工具

#### 1. C4 模型代码生成器
从业务需求自动生成 C4 模型的各层级图表。

```bash
# 安装依赖
npm install -g c4-generator

# 使用方式
c4-generator --input requirements.yaml --output diagrams/
```

**配置文件示例** (`requirements.yaml`):
```yaml
system:
  name: "电商平台"
  description: "在线购物和订单管理系统"

actors:
  - name: "顾客"
    type: "person"
    description: "使用平台购物的用户"
  - name: "管理员"
    type: "person" 
    description: "管理商品和订单的后台用户"

containers:
  - name: "Web应用"
    technology: "React"
    description: "用户界面"
  - name: "API服务"
    technology: "Node.js"
    description: "业务逻辑处理"
  - name: "数据库"
    technology: "PostgreSQL"
    description: "数据存储"

relationships:
  - from: "顾客"
    to: "Web应用"
    description: "使用"
  - from: "Web应用"
    to: "API服务"
    description: "调用"
  - from: "API服务"
    to: "数据库"
    description: "读写"
```

#### 2. PlantUML 模板生成器
```bash
#!/bin/bash
# plantuml-template-generator.sh

generate_class_diagram() {
    local domain=$1
    cat > "${domain}-class-diagram.puml" << EOF
@startuml ${domain} Class Diagram
!theme amiga

package "${domain} Domain" {
    class ${domain}Entity {
        -id: ${domain}Id
        -createdAt: DateTime
        -updatedAt: DateTime
        +getId(): ${domain}Id
        +getCreatedAt(): DateTime
    }
    
    class ${domain}Service {
        +create(data: ${domain}Data): ${domain}Entity
        +findById(id: ${domain}Id): ${domain}Entity
        +update(id: ${domain}Id, data: ${domain}Data): ${domain}Entity
        +delete(id: ${domain}Id): void
    }
    
    class ${domain}Repository {
        +save(entity: ${domain}Entity): void
        +findById(id: ${domain}Id): ${domain}Entity
        +findAll(): List<${domain}Entity>
        +delete(id: ${domain}Id): void
    }
    
    ${domain}Service --> ${domain}Repository
    ${domain}Service --> ${domain}Entity
}

@enduml
EOF
    echo "Generated ${domain}-class-diagram.puml"
}

# 使用示例
generate_class_diagram "User"
generate_class_diagram "Order"
generate_class_diagram "Product"
```

### 📊 图表验证工具

#### 1. Mermaid 语法检查器
```javascript
// mermaid-validator.js
const mermaid = require('mermaid');
const fs = require('fs');
const path = require('path');

class MermaidValidator {
    constructor() {
        mermaid.initialize({ startOnLoad: false });
    }

    validateFile(filePath) {
        const content = fs.readFileSync(filePath, 'utf8');
        const mermaidBlocks = this.extractMermaidBlocks(content);
        
        const results = mermaidBlocks.map((block, index) => {
            try {
                mermaid.parse(block.code);
                return {
                    blockIndex: index,
                    line: block.line,
                    valid: true,
                    error: null
                };
            } catch (error) {
                return {
                    blockIndex: index,
                    line: block.line,
                    valid: false,
                    error: error.message
                };
            }
        });

        return results;
    }

    extractMermaidBlocks(content) {
        const lines = content.split('\n');
        const blocks = [];
        let inBlock = false;
        let currentBlock = '';
        let startLine = 0;

        lines.forEach((line, index) => {
            if (line.trim().startsWith('```mermaid')) {
                inBlock = true;
                startLine = index + 1;
                currentBlock = '';
            } else if (line.trim() === '```' && inBlock) {
                inBlock = false;
                blocks.push({
                    code: currentBlock,
                    line: startLine
                });
            } else if (inBlock) {
                currentBlock += line + '\n';
            }
        });

        return blocks;
    }

    validateDirectory(dirPath) {
        const mdFiles = this.findMarkdownFiles(dirPath);
        const allResults = {};

        mdFiles.forEach(file => {
            const results = this.validateFile(file);
            if (results.length > 0) {
                allResults[file] = results;
            }
        });

        return allResults;
    }

    findMarkdownFiles(dirPath) {
        const files = [];
        
        function walkDir(dir) {
            const items = fs.readdirSync(dir);
            items.forEach(item => {
                const fullPath = path.join(dir, item);
                const stat = fs.statSync(fullPath);
                
                if (stat.isDirectory()) {
                    walkDir(fullPath);
                } else if (item.endsWith('.md')) {
                    files.push(fullPath);
                }
            });
        }

        walkDir(dirPath);
        return files;
    }

    generateReport(results) {
        let report = '# Mermaid 验证报告\n\n';
        
        Object.keys(results).forEach(file => {
            report += `## ${file}\n\n`;
            
            results[file].forEach(result => {
                if (result.valid) {
                    report += `✅ 块 ${result.blockIndex + 1} (行 ${result.line}): 语法正确\n`;
                } else {
                    report += `❌ 块 ${result.blockIndex + 1} (行 ${result.line}): ${result.error}\n`;
                }
            });
            
            report += '\n';
        });

        return report;
    }
}

// 使用示例
const validator = new MermaidValidator();
const results = validator.validateDirectory('./docs');
const report = validator.generateReport(results);
console.log(report);
```

#### 2. 架构一致性检查器
```python
#!/usr/bin/env python3
# architecture-consistency-checker.py

import yaml
import json
import re
from pathlib import Path
from typing import Dict, List, Set

class ArchitectureConsistencyChecker:
    def __init__(self, config_path: str):
        with open(config_path, 'r', encoding='utf-8') as f:
            self.config = yaml.safe_load(f)
        
        self.components = set()
        self.relationships = []
        self.violations = []

    def check_directory(self, docs_path: str):
        """检查整个文档目录的一致性"""
        docs_dir = Path(docs_path)
        
        # 收集所有组件和关系
        for md_file in docs_dir.rglob('*.md'):
            self.parse_markdown_file(md_file)
        
        # 执行一致性检查
        self.check_naming_conventions()
        self.check_relationship_consistency()
        self.check_component_coverage()
        
        return self.generate_report()

    def parse_markdown_file(self, file_path: Path):
        """解析Markdown文件中的架构元素"""
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # 提取Mermaid图表中的组件
        mermaid_blocks = re.findall(r'```mermaid\n(.*?)\n```', content, re.DOTALL)
        
        for block in mermaid_blocks:
            self.extract_components_from_mermaid(block)

    def extract_components_from_mermaid(self, mermaid_code: str):
        """从Mermaid代码中提取组件和关系"""
        lines = mermaid_code.strip().split('\n')
        
        for line in lines:
            line = line.strip()
            
            # 提取组件定义
            component_match = re.match(r'(\w+)\[(.*?)\]', line)
            if component_match:
                component_id = component_match.group(1)
                component_name = component_match.group(2)
                self.components.add((component_id, component_name))
            
            # 提取关系
            relationship_match = re.match(r'(\w+)\s*-->\s*(\w+)', line)
            if relationship_match:
                from_comp = relationship_match.group(1)
                to_comp = relationship_match.group(2)
                self.relationships.append((from_comp, to_comp))

    def check_naming_conventions(self):
        """检查命名规范"""
        naming_rules = self.config.get('naming_conventions', {})
        
        for component_id, component_name in self.components:
            # 检查组件ID命名规范
            if 'component_id_pattern' in naming_rules:
                pattern = naming_rules['component_id_pattern']
                if not re.match(pattern, component_id):
                    self.violations.append({
                        'type': 'naming_convention',
                        'message': f'组件ID "{component_id}" 不符合命名规范 "{pattern}"'
                    })
            
            # 检查组件名称规范
            if 'component_name_pattern' in naming_rules:
                pattern = naming_rules['component_name_pattern']
                if not re.match(pattern, component_name):
                    self.violations.append({
                        'type': 'naming_convention',
                        'message': f'组件名称 "{component_name}" 不符合命名规范 "{pattern}"'
                    })

    def check_relationship_consistency(self):
        """检查关系一致性"""
        defined_components = {comp_id for comp_id, _ in self.components}
        
        for from_comp, to_comp in self.relationships:
            if from_comp not in defined_components:
                self.violations.append({
                    'type': 'undefined_component',
                    'message': f'关系中引用了未定义的组件: "{from_comp}"'
                })
            
            if to_comp not in defined_components:
                self.violations.append({
                    'type': 'undefined_component',
                    'message': f'关系中引用了未定义的组件: "{to_comp}"'
                })

    def check_component_coverage(self):
        """检查组件覆盖率"""
        required_components = set(self.config.get('required_components', []))
        defined_component_names = {comp_name for _, comp_name in self.components}
        
        missing_components = required_components - defined_component_names
        
        for missing in missing_components:
            self.violations.append({
                'type': 'missing_component',
                'message': f'缺少必需的组件: "{missing}"'
            })

    def generate_report(self) -> str:
        """生成检查报告"""
        report = "# 架构一致性检查报告\n\n"
        
        if not self.violations:
            report += "✅ 所有检查项都通过了！\n"
        else:
            report += f"❌ 发现 {len(self.violations)} 个问题：\n\n"
            
            # 按类型分组显示违规项
            violation_types = {}
            for violation in self.violations:
                vtype = violation['type']
                if vtype not in violation_types:
                    violation_types[vtype] = []
                violation_types[vtype].append(violation['message'])
            
            for vtype, messages in violation_types.items():
                report += f"## {vtype}\n\n"
                for message in messages:
                    report += f"- {message}\n"
                report += "\n"
        
        # 添加统计信息
        report += "## 统计信息\n\n"
        report += f"- 组件总数: {len(self.components)}\n"
        report += f"- 关系总数: {len(self.relationships)}\n"
        report += f"- 违规项总数: {len(self.violations)}\n"
        
        return report

# 配置文件示例 (consistency-config.yaml)
config_example = """
naming_conventions:
  component_id_pattern: "^[A-Z][a-zA-Z0-9]*$"
  component_name_pattern: "^[\\u4e00-\\u9fa5a-zA-Z0-9\\s]+$"

required_components:
  - "用户管理"
  - "订单处理"
  - "支付服务"
  - "数据库"

forbidden_relationships:
  - from: "前端"
    to: "数据库"
    reason: "前端不应直接访问数据库"
"""

if __name__ == "__main__":
    # 使用示例
    checker = ArchitectureConsistencyChecker('consistency-config.yaml')
    report = checker.check_directory('./docs')
    print(report)
```

### 🔄 文档同步工具

#### 1. 图表自动更新脚本
```bash
#!/bin/bash
# diagram-auto-update.sh

set -e

DOCS_DIR="./docs"
DIAGRAMS_DIR="./diagrams/generated"

echo "🔄 开始更新架构图表..."

# 创建输出目录
mkdir -p "$DIAGRAMS_DIR"

# 查找所有包含Mermaid图表的Markdown文件
find "$DOCS_DIR" -name "*.md" -type f | while read -r file; do
    echo "📄 处理文件: $file"
    
    # 提取文件中的Mermaid图表
    awk '
    /^```mermaid/ {
        in_mermaid = 1
        diagram_count++
        filename = FILENAME
        gsub(/.*\//, "", filename)
        gsub(/\.md$/, "", filename)
        output_file = "'$DIAGRAMS_DIR'/" filename "_" diagram_count ".mmd"
        print "graph TB" > output_file
        next
    }
    /^```$/ && in_mermaid {
        in_mermaid = 0
        close(output_file)
        
        # 生成PNG图片
        png_file = output_file
        gsub(/\.mmd$/, ".png", png_file)
        system("mmdc -i " output_file " -o " png_file " -b white -s 2")
        
        # 生成SVG图片  
        svg_file = output_file
        gsub(/\.mmd$/, ".svg", svg_file)
        system("mmdc -i " output_file " -o " svg_file " -b white")
        
        print "✅ 生成图表: " png_file
        next
    }
    in_mermaid {
        print >> output_file
    }
    ' "$file"
done

echo "✅ 图表更新完成！"

# 生成图表索引
echo "📊 生成图表索引..."
cat > "$DIAGRAMS_DIR/README.md" << EOF
# 生成的架构图表

本目录包含从文档中自动生成的架构图表。

## 图表列表

EOF

find "$DIAGRAMS_DIR" -name "*.png" -type f | sort | while read -r png_file; do
    basename_file=$(basename "$png_file" .png)
    echo "- [$basename_file](./$basename_file.png)" >> "$DIAGRAMS_DIR/README.md"
done

echo "✅ 图表索引生成完成！"
```

#### 2. 文档链接检查器
```python
#!/usr/bin/env python3
# link-checker.py

import re
import os
from pathlib import Path
from urllib.parse import urlparse
import requests

class DocumentLinkChecker:
    def __init__(self, docs_dir: str):
        self.docs_dir = Path(docs_dir)
        self.broken_links = []
        self.missing_files = []
        
    def check_all_documents(self):
        """检查所有文档的链接"""
        for md_file in self.docs_dir.rglob('*.md'):
            self.check_document(md_file)
        
        return self.generate_report()
    
    def check_document(self, file_path: Path):
        """检查单个文档的链接"""
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # 查找所有Markdown链接
        links = re.findall(r'\[([^\]]+)\]\(([^)]+)\)', content)
        
        for link_text, link_url in links:
            self.check_link(file_path, link_text, link_url)
    
    def check_link(self, source_file: Path, link_text: str, link_url: str):
        """检查单个链接"""
        if link_url.startswith('http'):
            # 外部链接
            self.check_external_link(source_file, link_text, link_url)
        else:
            # 内部链接
            self.check_internal_link(source_file, link_text, link_url)
    
    def check_external_link(self, source_file: Path, link_text: str, link_url: str):
        """检查外部链接"""
        try:
            response = requests.head(link_url, timeout=10, allow_redirects=True)
            if response.status_code >= 400:
                self.broken_links.append({
                    'file': str(source_file),
                    'text': link_text,
                    'url': link_url,
                    'error': f'HTTP {response.status_code}'
                })
        except requests.RequestException as e:
            self.broken_links.append({
                'file': str(source_file),
                'text': link_text,
                'url': link_url,
                'error': str(e)
            })
    
    def check_internal_link(self, source_file: Path, link_text: str, link_url: str):
        """检查内部链接"""
        # 移除锚点
        url_without_anchor = link_url.split('#')[0]
        
        if not url_without_anchor:
            # 只是锚点链接，跳过
            return
        
        # 计算目标文件路径
        if url_without_anchor.startswith('/'):
            # 绝对路径
            target_path = self.docs_dir / url_without_anchor.lstrip('/')
        else:
            # 相对路径
            target_path = source_file.parent / url_without_anchor
        
        # 规范化路径
        target_path = target_path.resolve()
        
        if not target_path.exists():
            self.missing_files.append({
                'file': str(source_file),
                'text': link_text,
                'url': link_url,
                'target': str(target_path)
            })
    
    def generate_report(self) -> str:
        """生成检查报告"""
        report = "# 文档链接检查报告\n\n"
        
        if not self.broken_links and not self.missing_files:
            report += "✅ 所有链接都是有效的！\n"
        else:
            if self.broken_links:
                report += f"## 失效的外部链接 ({len(self.broken_links)})\n\n"
                for link in self.broken_links:
                    report += f"- **{link['file']}**\n"
                    report += f"  - 链接文本: {link['text']}\n"
                    report += f"  - URL: {link['url']}\n"
                    report += f"  - 错误: {link['error']}\n\n"
            
            if self.missing_files:
                report += f"## 缺失的内部文件 ({len(self.missing_files)})\n\n"
                for link in self.missing_files:
                    report += f"- **{link['file']}**\n"
                    report += f"  - 链接文本: {link['text']}\n"
                    report += f"  - URL: {link['url']}\n"
                    report += f"  - 目标文件: {link['target']}\n\n"
        
        return report

if __name__ == "__main__":
    checker = DocumentLinkChecker('./docs')
    report = checker.check_all_documents()
    print(report)
```

### 📈 度量和分析工具

#### 1. 架构复杂度分析器
```python
#!/usr/bin/env python3
# architecture-complexity-analyzer.py

import re
import json
from pathlib import Path
from collections import defaultdict
import networkx as nx

class ArchitectureComplexityAnalyzer:
    def __init__(self):
        self.components = set()
        self.relationships = []
        self.graph = nx.DiGraph()
    
    def analyze_directory(self, docs_path: str):
        """分析整个文档目录的架构复杂度"""
        docs_dir = Path(docs_path)
        
        # 解析所有文档
        for md_file in docs_dir.rglob('*.md'):
            self.parse_document(md_file)
        
        # 构建图
        self.build_graph()
        
        # 计算复杂度指标
        metrics = self.calculate_metrics()
        
        return self.generate_report(metrics)
    
    def parse_document(self, file_path: Path):
        """解析文档中的架构元素"""
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
        
        # 提取Mermaid图表
        mermaid_blocks = re.findall(r'```mermaid\n(.*?)\n```', content, re.DOTALL)
        
        for block in mermaid_blocks:
            self.extract_elements_from_mermaid(block)
    
    def extract_elements_from_mermaid(self, mermaid_code: str):
        """从Mermaid代码中提取元素"""
        lines = mermaid_code.strip().split('\n')
        
        for line in lines:
            line = line.strip()
            
            # 提取组件
            component_match = re.match(r'(\w+)\[(.*?)\]', line)
            if component_match:
                component_id = component_match.group(1)
                self.components.add(component_id)
            
            # 提取关系
            relationship_match = re.match(r'(\w+)\s*--[>-]+\s*(\w+)', line)
            if relationship_match:
                from_comp = relationship_match.group(1)
                to_comp = relationship_match.group(2)
                self.relationships.append((from_comp, to_comp))
                self.components.add(from_comp)
                self.components.add(to_comp)
    
    def build_graph(self):
        """构建架构图"""
        self.graph.add_nodes_from(self.components)
        self.graph.add_edges_from(self.relationships)
    
    def calculate_metrics(self) -> dict:
        """计算复杂度指标"""
        metrics = {}
        
        # 基本指标
        metrics['component_count'] = len(self.components)
        metrics['relationship_count'] = len(self.relationships)
        
        # 连接性指标
        if self.graph.number_of_nodes() > 0:
            # 平均度数
            degrees = [d for n, d in self.graph.degree()]
            metrics['average_degree'] = sum(degrees) / len(degrees) if degrees else 0
            
            # 最大度数
            metrics['max_degree'] = max(degrees) if degrees else 0
            
            # 密度
            metrics['density'] = nx.density(self.graph)
            
            # 强连通分量数量
            metrics['strongly_connected_components'] = nx.number_strongly_connected_components(self.graph)
            
            # 弱连通分量数量
            metrics['weakly_connected_components'] = nx.number_weakly_connected_components(self.graph)
        
        # 复杂度评级
        metrics['complexity_rating'] = self.calculate_complexity_rating(metrics)
        
        # 识别关键组件
        metrics['critical_components'] = self.identify_critical_components()
        
        return metrics
    
    def calculate_complexity_rating(self, metrics: dict) -> str:
        """计算复杂度评级"""
        score = 0
        
        # 基于组件数量评分
        if metrics['component_count'] > 50:
            score += 3
        elif metrics['component_count'] > 20:
            score += 2
        elif metrics['component_count'] > 10:
            score += 1
        
        # 基于平均度数评分
        if metrics.get('average_degree', 0) > 4:
            score += 3
        elif metrics.get('average_degree', 0) > 2:
            score += 2
        elif metrics.get('average_degree', 0) > 1:
            score += 1
        
        # 基于密度评分
        if metrics.get('density', 0) > 0.3:
            score += 3
        elif metrics.get('density', 0) > 0.1:
            score += 2
        elif metrics.get('density', 0) > 0.05:
            score += 1
        
        # 评级映射
        if score >= 7:
            return "高复杂度"
        elif score >= 4:
            return "中等复杂度"
        else:
            return "低复杂度"
    
    def identify_critical_components(self) -> list:
        """识别关键组件"""
        if not self.graph.nodes():
            return []
        
        # 基于度中心性识别关键组件
        centrality = nx.degree_centrality(self.graph)
        
        # 选择中心性最高的前5个组件
        sorted_components = sorted(centrality.items(), key=lambda x: x[1], reverse=True)
        return [comp for comp, score in sorted_components[:5]]
    
    def generate_report(self, metrics: dict) -> str:
        """生成分析报告"""
        report = "# 架构复杂度分析报告\n\n"
        
        # 概览
        report += "## 概览\n\n"
        report += f"- **复杂度评级**: {metrics['complexity_rating']}\n"
        report += f"- **组件总数**: {metrics['component_count']}\n"
        report += f"- **关系总数**: {metrics['relationship_count']}\n\n"
        
        # 连接性指标
        if 'average_degree' in metrics:
            report += "## 连接性分析\n\n"
            report += f"- **平均度数**: {metrics['average_degree']:.2f}\n"
            report += f"- **最大度数**: {metrics['max_degree']}\n"
            report += f"- **图密度**: {metrics['density']:.4f}\n"
            report += f"- **强连通分量**: {metrics['strongly_connected_components']}\n"
            report += f"- **弱连通分量**: {metrics['weakly_connected_components']}\n\n"
        
        # 关键组件
        if metrics['critical_components']:
            report += "## 关键组件\n\n"
            report += "以下组件在架构中具有重要地位（基于度中心性）：\n\n"
            for i, comp in enumerate(metrics['critical_components'], 1):
                report += f"{i}. {comp}\n"
            report += "\n"
        
        # 建议
        report += "## 优化建议\n\n"
        
        if metrics['complexity_rating'] == "高复杂度":
            report += "⚠️ **高复杂度系统**，建议：\n"
            report += "- 考虑模块化拆分\n"
            report += "- 减少组件间的直接依赖\n"
            report += "- 引入中介层或事件驱动架构\n"
            report += "- 定期进行架构重构\n\n"
        elif metrics['complexity_rating'] == "中等复杂度":
            report += "✅ **中等复杂度系统**，建议：\n"
            report += "- 监控关键组件的变化\n"
            report += "- 保持良好的文档化\n"
            report += "- 定期评估架构健康度\n\n"
        else:
            report += "✅ **低复杂度系统**，当前架构较为简洁。\n\n"
        
        return report

if __name__ == "__main__":
    analyzer = ArchitectureComplexityAnalyzer()
    report = analyzer.analyze_directory('./docs')
    print(report)
```

## 自动化工作流

### GitHub Actions 集成

```yaml
# .github/workflows/architecture-validation.yml
name: Architecture Documentation Validation

on:
  push:
    paths:
      - 'docs/**'
      - 'architecture/**'
  pull_request:
    paths:
      - 'docs/**'
      - 'architecture/**'

jobs:
  validate-diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: |
          npm install -g @mermaid-js/mermaid-cli
          pip install -r tools/requirements.txt
          
      - name: Validate Mermaid diagrams
        run: |
          node tools/mermaid-validator.js docs/
          
      - name: Check architecture consistency
        run: |
          python tools/architecture-consistency-checker.py
          
      - name: Check document links
        run: |
          python tools/link-checker.py
          
      - name: Generate complexity report
        run: |
          python tools/architecture-complexity-analyzer.py > complexity-report.md
          
      - name: Upload reports
        uses: actions/upload-artifact@v3
        with:
          name: architecture-reports
          path: |
            complexity-report.md
            validation-report.md

  generate-diagrams:
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install Mermaid CLI
        run: npm install -g @mermaid-js/mermaid-cli
        
      - name: Generate diagram images
        run: |
          chmod +x tools/diagram-auto-update.sh
          ./tools/diagram-auto-update.sh
          
      - name: Commit generated diagrams
        run: |
          git config --local user.email "action@github.com"
          git config --local user.name "GitHub Action"
          git add diagrams/generated/
          git diff --staged --quiet || git commit -m "Auto-update generated diagrams"
          git push
```

### 实用脚本集合

#### 快速项目初始化
```bash
#!/bin/bash
# init-architecture-project.sh

PROJECT_NAME=$1
if [ -z "$PROJECT_NAME" ]; then
    echo "使用方法: $0 <项目名称>"
    exit 1
fi

echo "🚀 初始化架构项目: $PROJECT_NAME"

# 创建目录结构
mkdir -p "$PROJECT_NAME"/{docs,diagrams,tools,templates}
mkdir -p "$PROJECT_NAME"/docs/{architecture,business,technical}
mkdir -p "$PROJECT_NAME"/diagrams/{source,generated}

# 创建基础文件
cat > "$PROJECT_NAME/README.md" << EOF
# $PROJECT_NAME 架构文档

## 项目概述

TODO: 添加项目描述

## 文档结构

- \`docs/\` - 架构文档
- \`diagrams/\` - 架构图表
- \`tools/\` - 自动化工具
- \`templates/\` - 文档模板

## 快速开始

1. 查看 [架构概览](docs/architecture/overview.md)
2. 了解 [业务架构](docs/business/business-architecture.md)
3. 深入 [技术架构](docs/technical/technical-architecture.md)

EOF

# 创建架构概览模板
cat > "$PROJECT_NAME/docs/architecture/overview.md" << EOF
# 架构概览

## 系统上下文

\`\`\`mermaid
graph TB
    User[用户] --> System[$PROJECT_NAME]
    System --> Database[(数据库)]
    System --> ExternalAPI[外部API]
\`\`\`

## 核心组件

TODO: 描述系统的核心组件

## 架构原则

1. **可扩展性** - 系统应支持水平和垂直扩展
2. **可维护性** - 代码结构清晰，易于维护
3. **安全性** - 实施多层安全防护
4. **性能** - 满足性能要求

## 技术栈

- **前端**: TODO
- **后端**: TODO  
- **数据库**: TODO
- **部署**: TODO

EOF

echo "✅ 项目初始化完成: $PROJECT_NAME"
echo "📁 项目目录: $(pwd)/$PROJECT_NAME"
```

---

📍 **使用说明**: 这些工具可以大大提升架构建模的效率和质量。建议根据团队实际需求选择合适的工具，并逐步集成到开发工作流中。