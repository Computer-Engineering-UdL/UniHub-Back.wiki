# Pydantic Schemas Standards

This page defines the standard way to write Pydantic schemas for API validation and serialization.

## Table of Contents
1. [File Structure](#file-structure)
2. [Using `__init__.py` for clean Imports](#using-__init__py-for-clean-imports)
3. [Schema Template](#schema-template)
4. [Schema Types](#schema-types)
5. [Field Validation](#field-validation)
6. [Configuration](#configuration)
7. [Example](#example)

---

## File Structure

All Pydantic schemas belong in `app/schemas/` directory, mirroring the models structure:

```
app/
├── models/
│   ├── __init__.py
│   ├── user.py
│   └── channel.py
├── schemas/
│   ├── __init__.py
│   ├── user.py
│   └── channel.py
```

**One schema file per model** with multiple schema classes inside.

---

##  Using `__init__.py` for clean Imports
Why should we add our files to the `__init__.py` file?
-   **Centralized**: All exports defined in one place
-   **Clean imports**: Routes import from top-level package
-   **Circular imports solved**: `__init__.py` runs first, breaking circular dependencies
-   **Forward references**: Can use string references in type hints without `TYPE_CHECKING`
-   **Refactoring**: Move models between files without breaking imports


## Schema Template

```python
# app/schemas/your_model.py
import uuid
from datetime import datetime
from typing import List
from pydantic import BaseModel, ConfigDict, Field, field_validator

# ==========================================
# Base Schema (Shared Fields)
# ==========================================
class YourModelBase(BaseModel):
    """Base schema with common fields for Create/Update schemas."""
    name: str = Field(min_length=1, max_length=100)
    description: str | None = Field(None, max_length=500)
    status: str = "active"


# ==========================================
# Create Schema (For POST)
# ==========================================
class YourModelCreate(YourModelBase):
    """Schema for creating a new record via POST request."""
    pass


# ==========================================
# Update Schema (For PATCH)
# ==========================================
class YourModelUpdate(BaseModel):
    """Schema for updating a record via PATCH request. All fields optional."""
    name: str | None = Field(None, min_length=1, max_length=100)
    description: str | None = Field(None, max_length=500)
    status: str | None = None
    
    model_config = ConfigDict(from_attributes=True)


# ==========================================
# Read Schema (For GET)
# ==========================================
class YourModelRead(YourModelBase):
    """Schema for API responses. Includes ID and timestamps."""
    id: uuid.UUID
    created_at: datetime
    updated_at: datetime
    
    model_config = ConfigDict(from_attributes=True)


# ==========================================
# List Schema (For LIST/Pagination)
# ==========================================
class YourModelList(BaseModel):
    """Lightweight schema for list endpoints. Only essential fields."""
    id: uuid.UUID
    name: str
    status: str
    created_at: datetime
    
    model_config = ConfigDict(from_attributes=True)


# ==========================================
# Detail Schema (For GET with relationships)
# ==========================================
class YourModelDetail(YourModelRead):
    """Full schema with related data for single-item GET endpoints."""
    from app.schemas.related_model import RelatedModelRead
    
    related_items: List[RelatedModelRead] = []
    related_count: int = 0
```

---

## Schema Types

### 1. Base Schema
- **Purpose:** Shared fields for Create/Update
- **When to use:** Always create one
- **Includes:** Common validated fields

```python
class UserBase(BaseModel):
    username: str = Field(min_length=1, max_length=50)
    email: str
```

### 2. Create Schema
- **Purpose:** Validates POST request body
- **When to use:** Every POST endpoint needs one
- **Parent:** Extends Base
- **Excludes:** ID, timestamps, computed fields

```python
class UserCreate(UserBase):
    password: str = Field(min_length=8)
```

### 3. Update Schema
- **Purpose:** Validates PATCH request body
- **When to use:** Every PATCH endpoint needs one
- **Parent:** Separate (not Base)
- **Key:** All fields Optional

```python
class UserUpdate(BaseModel):
    username: str | None = Field(None, min_length=1, max_length=50)
    email: str | None = None
```

### 4. Read Schema
- **Purpose:** Serializes ORM model to response
- **When to use:** Every GET endpoint needs one
- **Parent:** Extends Base
- **Includes:** ID, timestamps
- **Excludes:** passwords, internal fields

```python
class UserRead(UserBase):
    id: uuid.UUID
    created_at: datetime
    is_verified: bool
    
    model_config = ConfigDict(from_attributes=True)
```

### 5. List Schema
- **Purpose:** Lightweight responses for paginated lists
- **When to use:** GET endpoints returning multiple items
- **Parent:** Minimal fields only
- **Goal:** Reduce response size

```python
class UserList(BaseModel):
    id: uuid.UUID
    username: str
    created_at: datetime
    
    model_config = ConfigDict(from_attributes=True)
```

### 6. Detail Schema
- **Purpose:** Full response with relationships
- **When to use:** GET `/users/{id}` single item
- **Parent:** Extends Read
- **Includes:** All relationships

```python
class UserDetail(UserRead):
    posts: List[PostList] = []
    channels: List[ChannelList] = []
    post_count: int = 0
```

---

## Field Validation

### Common Validators

Use `Type | None` instead of `Optional[Type]` for consistency with SQLAlchemy 2.0 syntax.

```python
# String validation
username: str = Field(min_length=1, max_length=50)

# Number validation
age: int = Field(ge=0, le=150)
price: float = Field(gt=0)

# Optional fields
name: str
nickname: str | None = None
bio: str | None = Field(None, max_length=500)

# With descriptions
is_active: bool = Field(default=True, description="Whether user is active")
```

### Custom Validators vs Regex

**Use `Literal` for fixed sets of values** (fastest, type-safe):
```python
from typing import Literal

status: Literal["active", "inactive", "pending"]
```

**Use regex for simple patterns** (fast, concise):
```python
from pydantic import Field

username: str = Field(pattern=r"^[a-zA-Z0-9_]+$", min_length=1, max_length=50)
```

**Use custom validators for complex logic** (readable, flexible):
```python
from pydantic import field_validator

class UserCreate(BaseModel):
    username: str = Field(min_length=1, max_length=50)
    
    @field_validator('username')
    @classmethod
    def validate_username(cls, v: str) -> str:
        """Username must start with letter, contain alphanumeric + underscore."""
        if not v[0].isalpha():
            raise ValueError('username must start with a letter')
        if not all(c.isalnum() or c == '_' for c in v):
            raise ValueError('username can only contain letters, numbers, and underscores')
        return v.lower()
```

**Use third-party libraries for complex domains** (accurate, maintained):
```python
from pydantic import field_validator
from email_validator import validate_email as validate_email_lib

class UserCreate(BaseModel):
    email: str
    
    @field_validator('email')
    @classmethod
    def validate_email(cls, v: str) -> str:
        try:
            return validate_email_lib(v).email
        except Exception as e:
            raise ValueError(f'invalid email: {str(e)}')
```

**Performance guideline:** For high-traffic endpoints with simple patterns, regex is faster. For complex validation or when clarity matters more, use custom validators.

---

## Configuration

### Standard Config

Every Read schema should have this:

```python
model_config = ConfigDict(from_attributes=True)
```

This allows converting SQLAlchemy models to Pydantic schemas:

```python
db_user: User = db.query(User).first()
user_schema: UserRead = UserRead.model_validate(db_user)
```

### Other Useful Configs

```python
model_config = ConfigDict(
    from_attributes=True,      # ORM model conversion
    str_strip_whitespace=True, # Auto-strip input whitespace
    validate_assignment=True,  # Validate on field assignment (use sparingly for performance)
)
```

---

## Example

### Usage in Routes

```python
from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from app.schemas.user import UserCreate, UserUpdate, UserRead, UserDetail
from app.crud.user import UserCRUD

router = APIRouter()

@router.post("/", response_model=UserRead, status_code=201)
def create_user(user_in: UserCreate, db: Session = Depends(get_db)):
    return UserCRUD.create(db, user_in)

@router.get("/{user_id}", response_model=UserDetail)
def get_user(user_id: uuid.UUID, db: Session = Depends(get_db)):
    return UserCRUD.get_by_id(db, user_id)

@router.get("/", response_model=list[UserList])
def list_users(db: Session = Depends(get_db)):
    return UserCRUD.get_all(db)

@router.patch("/{user_id}", response_model=UserRead)
def update_user(user_id: uuid.UUID, user_in: UserUpdate, db: Session = Depends(get_db)):
    return UserCRUD.update(db, user_id, user_in)
```

---

## Checklist

Before committing new schemas:

- [ ] File placed in `app/schemas/`
- [ ] Has Base schema with common fields
- [ ] Has Create schema (for POST)
- [ ] Has Update schema (for PATCH)
- [ ] Has Read schema (for GET single)
- [ ] Has List schema (for list endpoints)
- [ ] Has Detail schema (if has relationships)
- [ ] All fields have proper type hints
- [ ] All fields have validation constraints
- [ ] String fields have `min_length`/`max_length`
- [ ] Complex validation uses `@field_validator` with clear logic
- [ ] Passwords excluded from Read schemas
- [ ] ID and timestamps only in Read schemas
- [ ] No circular imports
- [ ] Clear docstrings on each schema and validator
- [ ] Error messages are user-friendly

---


## Resources

- [Pydantic Docs](https://docs.pydantic.dev/latest/)
- [Field Validators](https://docs.pydantic.dev/latest/concepts/validators/)
- [ConfigDict Reference](https://docs.pydantic.dev/latest/api/config/)
- [email-validator Library](https://github.com/JoshData/python-email-validator)