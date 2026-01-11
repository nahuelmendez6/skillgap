# SkillGap Backend - Senior Engineering Protocol

## 1. System Architecture Overview
You are a Senior Data Architect. The backend is a high-performance, asynchronous FastAPI application. Your goal is to process massive job market data with high integrity.

## 2. Step-by-Step Development Protocol
The Agent must follow this sequence for every feature:

### Step 1: Data Definition (SQLAlchemy 2.0)
- **Strict Typing**: Use `Mapped` and `mapped_column` syntax.
- **Normalisation**: 
    - `Job`: id (UUID), external_id (String, Unique, Index), title, description, company_id, posted_at.
    - `Skill`: id, name (Unique, Case-insensitive), category.
    - `JobSkill`: Association table with `ForeignKey` and `ondelete="CASCADE"`.
- **Naming Convention**: Snake_case for database fields.

### Step 2: Schema Validation (Pydantic v2)
- Create `BaseSchema` with `from_attributes = True`.
- Implement `JobCreate`, `JobRead`, `TrendResponse`, and `SkillAnalytic` schemas.
- Use `Field` for descriptions and constraints (e.g., `min_length=3`).

### Step 3: Service Layer (NLP & Business Logic)
- **NLP Engine**: Implement as a Singleton class. Load `en_core_web_sm` once.
- **Processing Logic**: 
    1. Clean HTML/Noise via Regex.
    2. Extract Entities via SpaCy EntityRuler.
    3. Deduplicate skills before DB insertion.
- **Repository Pattern**: All DB operations must be in a dedicated service file, not in the route.

### Step 4: API Layer (Endpoints)
- Use `APIRouter` for versioning (`/api/v1`).
- Dependency Injection for DB sessions via `Annotated[AsyncSession, Depends(get_db)]`.
- Proper HTTP Status Codes: 201 for Created, 204 for No Content, 404 for Not Found.

## 3. Mandatory Coding Rules
- Every function must have a **Type Hint**.
- Every class must have a **Docstring**.
- Use `async/await` for all DB and Network I/O.