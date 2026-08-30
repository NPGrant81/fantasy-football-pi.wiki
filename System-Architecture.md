# System Architecture

This page defines the core architectural structure of the Fantasy Football Pi platform.  
All contributors must understand these rules before writing code.

---

## 🏗️ High-Level Overview

### Backend (FastAPI)
- Modular routers (`/owners`, `/players`, `/draft`, `/matchups`)
- Service layer for business logic
- Repository layer for DB access
- Pydantic models for validation
- No raw SQL in route handlers
- Strict separation of concerns

### Frontend (React + Tailwind)
- Component-driven UI
- Pages mapped to backend routes
- API client abstraction (`apiClient`)
- No direct fetch calls inside components
- Global state only where justified

### Cross-Layer Rules
- Backend defines the contract; frontend consumes it
- All data models documented in the wiki
- No novel patterns without justification
- Naming conventions enforced across layers

---

## 📦 Directory Structure (Simplified)

/backend
/routers
/services
/models
/repositories
/tests

/frontend
/src
/components
/pages
/api
/hooks