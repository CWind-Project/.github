<div align="center">

# CWind-Project

<img src="https://raw.githubusercontent.com/CWind-Project/.github/refs/heads/main/assets/image/windmill.png" width="120" alt="CWind Logo">

**CWind Programming Language Official**  
*Seeing the wind coming*

[![GitHub org](https://img.shields.io/badge/GitHub-CWind--Project-blue?logo=github)](https://github.com/CWind-Project)
[![Email](https://img.shields.io/badge/Email-cwind%40mail.starwindv.top-green?logo=mail.ru)](mailto:cwind@mail.starwindv.top)
[![X](https://img.shields.io/badge/X-@starwindv9-black?logo=x)](https://x.com/starwindv9)

</div>

---

## 关于 CWind

**CWind** 是一门正在积极开发中的现代编程语言.   
我们希望它保持清晰、可预测的语法的同时, 具备足够的表达力, 能在性能与上手难度之间找到平衡. 

当前重点方向: 

- 静态类型与清晰的类型系统
- 在精化类型做出一些尝试
- 对编译期工作的进一步探索

> 语言原型仓库目前位于 [CWind-Lang](https://github.com/StarWindv/CWind-Lang)

---

## 组织仓库

| 项目 | 说明                                       | 语言 |
|------|--------------------------------------------|------|
| **[CWind-Highlight](https://github.com/CWind-Project/CWind-Highlight)** | CWind 的 VS Code 语法高亮扩展              | JavaScript |
| **[CWind-STL](https://github.com/CWind-Project/CWind-STL)** | 高性能纯 C 头文件库 (header-only)          | C |
| **[CWind-Regex](https://github.com/CWind-Project/CWind-Regex)** | 高性能纯 C 头正则库 (header-only)          | C |
| **[Breeze](https://github.com/CWind-Project/Breeze)** | CWind-Lang 的简单的包管理器                | Python |
| **[ariadne-py](https://github.com/CWind-Project/ariadne-py)** | Rust Ariadne 的 Python 重写 (错误报告相关) | Python |

---

## 快速体验

### 语法高亮

安装 [CWind-Highlight](https://github.com/CWind-Project/CWind-Highlight) 后, 打开 `.wind` 或 `.wd` 文件即可获得基础语法高亮. 

或者您也可以尝试我们的[`实验性 LSP `](https://github.com/cwind-project/cwind-lsp)以获得更全面的支持

### CWind-STL (C 头文件库) 

```c
#include "ess/cwind_fix_size_queue.h"
// header-only, 只需 -Iinclude, 无需额外链接

#include <stdio.h>

typedef struct { int id; double score; } Item;

void init_item(void *mem, va_list ap) {
    Item *it = (Item *)mem;
    it->id    = va_arg(ap, int);
    it->score = va_arg(ap, double);
}

int main(void) {
    CWFSQueue_t *q = cwfixq_create(sizeof(Item));

    cwfixq_emplace_back(q, init_item, 1, 99.5);

    Item out;
    if (cwfixq_pop_copy(q, &out))
        printf("id=%d score=%.1f\n", out.id, out.score);

    cwfixq_destroy(q);
    return 0;
}
```

更多用法请查看各仓库 README. 

---

<div align="center">

**CWind** · Seeing the wind coming

</div>
