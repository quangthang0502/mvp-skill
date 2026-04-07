# MVP Skill

Bộ Claude Code skills để tạo tài liệu MVP theo quy trình chuẩn, tách biệt trách nhiệm giữa **PO/BA** và **Dev**.

## Tổng quan

```
Product Brief ──→ [mvp-product-spec] ──→ Product Spec (S1-S2)
                                              │
                                              ▼
                                    [mvp-technical-spec] ──→ Technical Spec (S3-S9)
```

| Skill | Người dùng | Input | Output |
|-------|-----------|-------|--------|
| `mvp-product-spec` | PO/BA | Product Brief | Problem & Scope + User Flow |
| `mvp-technical-spec` | Dev | Product Spec (hoặc paste tương đương) | Architecture → Dev Plan |

Mỗi skill có **review loop tự động** (Analyze → Critique → Questions → Improve → Checklist) để đảm bảo tài liệu rõ ràng, nhất quán trước khi chuyển sang giai đoạn tiếp theo.

## Cài đặt

### Cách 1: Clone về local

```bash
git clone https://github.com/quangthang0502/mvp-skill.git
```

Sau đó thêm đường dẫn skill vào project `.claude/settings.json`:

```json
{
  "skills": [
    "/path/to/mvp-skill/mvp-product-spec",
    "/path/to/mvp-skill/mvp-technical-spec"
  ]
}
```

### Cách 2: Dùng trực tiếp trong Claude Code

Copy folder `mvp-product-spec/` và `mvp-technical-spec/` vào thư mục skills của project:

```bash
cp -r mvp-product-spec/ /your-project/.claude/skills/mvp-product-spec/
cp -r mvp-technical-spec/ /your-project/.claude/skills/mvp-technical-spec/
```

## Sử dụng

### Bước 1: Tạo Product Spec (PO/BA)

Trong Claude Code, gọi skill `mvp-product-spec` và cung cấp Product Brief:

```
/mvp-product-spec

Product Brief:
- App quản lý chi tiêu cá nhân
- Target: sinh viên, người đi làm 20-30 tuổi
- Features: ghi chi tiêu, phân loại, xem báo cáo tháng
```

**Claude sẽ:**
1. Hỏi thêm nếu brief chưa đủ (từng câu một)
2. Generate draft Product Spec (S1: Problem & Scope + S2: User Flow)
3. Chạy review loop (A-E) — tóm tắt, soi lỗi, hỏi clarification
4. Sau khi bạn trả lời → viết lại bản improved + checklist
5. Lặp lại cho đến khi tài liệu clean

**Output:** `docs/product-spec.md`

### Bước 2: Tạo Technical Spec (Dev)

Sau khi có Product Spec, gọi skill `mvp-technical-spec`:

```
/mvp-technical-spec

Input: docs/product-spec.md
```

Hoặc paste nội dung trực tiếp nếu PO/BA viết spec ở Notion/Google Docs:

```
/mvp-technical-spec

[paste nội dung Product Spec tại đây]
```

**Claude sẽ:**
1. Validate input có đủ S1 + S2 không
2. Generate draft Technical Spec (S3-S9) theo dependency chain
3. Chạy review loop (A-E) — cross-check UC→API→Entity, tìm inconsistency
4. Hỏi clarification (scale, security, deployment...)
5. Viết lại sections có issue + checklist
6. Lặp lại cho đến khi tài liệu clean

**Output:** `docs/technical-spec.md`

## Pipeline tài liệu

### Sections

| Section | Skill | Nội dung |
|---------|-------|----------|
| S1. Problem & Scope | `mvp-product-spec` | Problem, Target Users, Use Cases, MVP Scope, Success Metrics |
| S2. User Flow | `mvp-product-spec` | Main Flows, Decision Points, Edge Cases (UX) |
| S3. System Architecture | `mvp-technical-spec` | Components, Data Flow, Mermaid Diagram |
| S4. Data Design | `mvp-technical-spec` | Entities, Schema, Relationships |
| S5. API Specification | `mvp-technical-spec` | Endpoints, Request/Response, Validation, Error Codes, Auth |
| S6. Core Business Logic | `mvp-technical-spec` | Backend Flows, Business Validation, Processing Steps, State Changes |
| S7. Edge Cases & Error Handling | `mvp-technical-spec` | Failure Scenarios, Retry, Timeout, Idempotency, Race Conditions |
| S8. Dev Plan | `mvp-technical-spec` | Tasks, Milestones, Dependencies |
| S9. Tools | `mvp-technical-spec` | Documentation, Diagram, API Testing, AI |

### Dependency chain (Technical Spec)

```
S1 + S2 (input) ──→ S3 Architecture
                      ├──→ S4 Data Design
                      │     └──→ S5 API Spec
                      │           └──→ S6 Business Logic
                      │                 │
                      ├─────────────────┘
                      └──→ S7 Error Handling
                            └──→ S8 Dev Plan
                                  └──→ S9 Tools
```

## Review Loop

Cả 2 skills đều có review loop chạy tự động sau khi generate draft:

```
Generate draft
     │
     ▼
A. SUMMARY ──→ B. CRITIQUE ──→ C. QUESTIONS ──→ [PAUSE chờ user trả lời]
                                                        │
                                                        ▼
                                               D. IMPROVED VERSION ──→ E. CHECKLIST
                                                                            │
                                                                   Còn High issue / ❌?
                                                                     │           │
                                                                    yes          no
                                                                     │           │
                                                                     ▼           ▼
                                                              Chạy lại A-E   "Spec clean!"
```

### Khi nào dừng loop?

- **Tiếp tục** nếu còn issue High priority hoặc checklist có ❌
- **Dừng** khi không còn High issue và checklist tất cả ✅ (hoặc chỉ còn Low mà bạn chấp nhận)

Bạn luôn là người quyết định có chạy thêm vòng hay không.

## Cấu trúc thư mục

```
mvp-skill/
├── README.md
├── mvp-product-spec/                    ← Skill 1: PO/BA
│   ├── SKILL.md                         # Logic + review loop
│   ├── templates/
│   │   └── product-spec-template.md     # Template trống
│   └── examples/
│       └── fitness-app-product-spec.md  # Worked example
└── mvp-technical-spec/                  ← Skill 2: Dev
    ├── SKILL.md                         # Logic + review loop
    ├── templates/
    │   └── technical-spec-template.md   # Template trống
    └── examples/
        └── fitness-app-technical-spec.md # Worked example
```

## Ví dụ

Xem folder `examples/` trong mỗi skill để thấy output mẫu hoàn chỉnh cho app **FitTrack** (fitness tracking):

- [Product Spec example](mvp-product-spec/examples/fitness-app-product-spec.md) — S1 + S2
- [Technical Spec example](mvp-technical-spec/examples/fitness-app-technical-spec.md) — S3-S9

## Nguyên tắc thiết kế

1. **Tách biệt trách nhiệm**: PO/BA viết product spec (business language), Dev viết technical spec (technical language)
2. **Flexible input**: Technical spec nhận file hoặc paste — không bắt buộc phải dùng skill 1 trước
3. **Review loop bắt buộc**: Không ship draft — mọi spec phải qua ít nhất 1 vòng A-E
4. **Scope guard**: Out-of-scope list là hàng rào cứng — không feature nào vượt qua được
5. **MVP-first**: Monolith > microservices, core entities only, 0.5-2 days/task

## License

MIT
