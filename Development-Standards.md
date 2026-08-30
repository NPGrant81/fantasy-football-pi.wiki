# Development Standards

These standards ensure consistency, maintainability, and predictable behavior across the entire codebase.

---

## 📁 Naming Conventions
- `snake_case` for Python  
- `camelCase` for JS/TS  
- `PascalCase` for React components  
- Files named after their primary export or responsibility  

---

## 🧩 Backend Rules
- No raw SQL in routers  
- Services handle business logic  
- Repositories handle DB access  
- Pydantic models for all I/O  
- Avoid introducing new dependencies without justification  

---

## 🎨 Frontend Rules
- No class-based React components  
- No direct API calls inside components  
- Use `apiClient` abstraction  
- Tailwind for styling  
- Components must be reusable and isolated  

---

## 🧪 Testing Rules
- Every feature must include UAT acceptance criteria  
- Tests must be deterministic  
- No mocking external behavior unless necessary  

---

## 🔄 PR Workflow
1. Create a branch  
2. Implement feature following architecture rules  
3. Add/update wiki pages if needed  
4. Run UAT  
5. Submit PR with clear description  
6. Link related wiki pages  
