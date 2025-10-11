# SQLAlchemy Models Standards

This page defines the standard way to write SQLAlchemy ORM models in this project.

## Table of Contents
1. [File Structure](#file-structure)
2. [Using `__init__.py` for clean Imports](#using-__init__py-for-clean-imports)
3. [Model Template](#model-template)
4. [Field Guidelines](#field-guidelines)
5. [Relationships](#relationships) 
6. [Imports & Organization](#imports--organization)
7. [Examples](#examples)
8. [Checklist](#checklist)

---

## File Structure

All SQLAlchemy models inherit from the same `Base`, this is done to delegate the task to create the DB tables to SQLAlchemy ORM.

```
app/
├── core/
│   └── base.py # Crentralized DB configuration
└── ...
```

All SQLAlchemy models belong in `app/models/` directory:

```
app/
├── models/
│   ├── __init__.py
│   ├── user.py
│   ├── channel.py
│   ├── channel_member.py
│   ├── message.py
│   └── post.py
```

**One model per file** (except related models that are tightly coupled).

---
##  Using `__init__.py` for clean Imports
Why should we add our files to the `__init__.py` file?
-   **Centralized**: All exports defined in one place
-   **Clean imports**: Routes import from top-level package
-   **Circular imports solved**: `__init__.py` runs first, breaking circular dependencies
-   **Forward references**: Can use string references in type hints without `TYPE_CHECKING`
-   **Refactoring**: Move models between files without breaking imports

---

## Model Template

```python
# app/models/your_model.py
import uuid
from datetime import datetime
from typing import List, Literal

import sqlalchemy as sa
from sqlalchemy import ForeignKey
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.core.database import Base

# Include OtherModel in app/models/__init__.py
from app.models import OtherModel 

# ==========================================
# Type Aliases
# ==========================================
YourStatus = Literal["active", "inactive", "pending"]


# ==========================================
# Main Model Class
# ==========================================
class YourModel(Base):
    """
    Description of what this model represents.
    
    Attributes:
        id: Unique identifier
        name: Model name
        ...
    """
    __tablename__ = "your_models"

    # ----- PRIMARY KEY -----
    id: Mapped[uuid.UUID] = mapped_column(
        sa.UUID(as_uuid=True),
        primary_key=True,
        default=uuid.uuid4
    )

    # ----- FOREIGN KEYS -----
    parent_id: Mapped[uuid.UUID] = mapped_column(
        sa.UUID(as_uuid=True),
        ForeignKey("parent_models.id")
    )

    # ----- REQUIRED FIELDS -----
    name: Mapped[str] = mapped_column(sa.String(100), index=True)
    status: Mapped[YourStatus] = mapped_column(sa.String(20), default="active")
    content: Mapped[str] = mapped_column(sa.Text)

    # ----- OPTIONAL FIELDS -----
    description: Mapped[str | None] = mapped_column(sa.String(500))
    metadata: Mapped[dict | None] = mapped_column(sa.JSON)
    external_url: Mapped[str | None] = mapped_column(sa.String(255))

    # ----- TIMESTAMPS -----
    created_at: Mapped[datetime] = mapped_column(
        sa.DateTime,
        default=datetime.utcnow,
        nullable=False
    )
    updated_at: Mapped[datetime] = mapped_column(
        sa.DateTime,
        default=datetime.utcnow,
        onupdate=datetime.utcnow,
        nullable=False
    )

    # ----- RELATIONSHIPS -----
    parent: Mapped["ParentModel"] = relationship(back_populates="children")
    
    children: Mapped[List["ChildModel"]] = relationship(
        back_populates="parent",
        cascade="all, delete-orphan"
    )

    tags: Mapped[List["Tag"]] = relationship(
        secondary="your_model_tags",
        back_populates="your_models",
        viewonly=True
    )

    def __repr__(self) -> str:
        """String representation for debugging."""
        return f"<YourModel(id={self.id}, name={self.name})>"
```

---

## Field Guidelines

### Naming Conventions
- Use `snake_case` for all field names
- Use descriptive names: `channel_name` not `ch_name`
- Prefix boolean fields with `is_`: `is_active`, `is_verified`
- Suffix relationships with entity name: `user`, `channel` (singular)

### Type Mapping

| Python Type | SQLAlchemy Type | Use Case |
|------------|-----------------|----------|
| `str` | `String(length)` | Short text (< 255 chars) |
| `str` | `Text` | Long content (unlimited) |
| `int` | `Integer` | Whole numbers |
| `float` | `Float` | Decimal numbers |
| `Decimal` | `Numeric(precision, scale)` | Money/exact decimals |
| `bool` | `Boolean` | True/False values |
| `uuid.UUID` | `UUID(as_uuid=True)` | Unique identifiers |
| `datetime` | `DateTime` | Timestamps |
| `date` | `Date` | Date only |
| `dict` | `JSON` | Structured data |
| `List` | (with relationship) | Related records |

### Field Options

```python
# Required field with index (for queries)
field: Mapped[str] = mapped_column(sa.String(100), index=True)

# Optional field (nullable)
field: Mapped[str | None] = mapped_column(sa.String(100))

# With default value
status: Mapped[str] = mapped_column(sa.String(20), default="active")

# Unique constraint
email: Mapped[str] = mapped_column(sa.String(100), unique=True)

# Combined constraints
username: Mapped[str] = mapped_column(
    sa.String(50),
    unique=True,
    nullable=False,
    index=True
)
```

### Nullable vs Required

```python
# Required - use Mapped[Type]
name: Mapped[str] = mapped_column(sa.String(100))

# Optional - use Mapped[Type | None]
description: Mapped[str | None] = mapped_column(sa.String(500))

# Don't use Optional[]
description: Mapped[Optional[str]]  # Wrong
```

`Optional[str]` is older Python typing syntax that's less clear and doesn't work well with SQLAlchemy's `Mapped` type hints. The union syntax `str | None` is the modern standard (Python 3.10+) and is the only pattern that properly integrates with `Mapped`.

`mapped_column()` is SQLAlchemy 2.0's modern API that provides better type inference, cleaner syntax, and automatic integration with `Mapped` type hints. The older `Column()` requires manual type specification and doesn't leverage Python's type system as effectively.

---

## Relationships

### One-to-Many
One parent record has many child records (e.g., a User has many Posts). Define the foreign key on the child and use `relationship()` on both sides with `back_populates`.

```python
# Parent (one)
class User(Base):
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    posts: Mapped[List["Post"]] = relationship(
        back_populates="author",
        cascade="all, delete-orphan"
    )

# Child (many)
class Post(Base):
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    author_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id"))
    author: Mapped["User"] = relationship(back_populates="posts")
```

### Many-to-Many (Simple)
Two models can be associated in both directions without extra metadata (e.g., Posts and Tags). Use a join table and `relationship()` with `secondary` on both sides.

```python
post_tags = sa.Table(
    "post_tags",
    Base.metadata,
    sa.Column("post_id", sa.UUID(as_uuid=True), ForeignKey("posts.id"), primary_key=True),
    sa.Column("tag_id", sa.UUID(as_uuid=True), ForeignKey("tags.id"), primary_key=True),
)

class Post(Base):
    tags: Mapped[List["Tag"]] = relationship(
        secondary=post_tags,
        back_populates="posts"
    )

class Tag(Base):
    posts: Mapped[List["Post"]] = relationship(
        secondary=post_tags,
        back_populates="tags"
    )
```

### Many-to-Many (With Association Object)
Like Many-to-Many, but the join table has additional data (e.g., ChannelMember stores role and joined_at). Create an association model with foreign keys, then use `relationship()` on all three models to connect them.
```python
class ChannelMember(Base):
    """Association object with extra metadata."""
    __tablename__ = "channel_members"
    
    channel_id: Mapped[uuid.UUID] = mapped_column(
        ForeignKey("channels.id"), primary_key=True
    )
    user_id: Mapped[uuid.UUID] = mapped_column(
        ForeignKey("users.id"), primary_key=True
    )
    role: Mapped[str] = mapped_column(sa.String(20), default="member")
    joined_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)
    
    channel: Mapped["Channel"] = relationship(back_populates="memberships")
    user: Mapped["User"] = relationship(back_populates="channel_memberships")

class Channel(Base):
    memberships: Mapped[List["ChannelMember"]] = relationship(
        back_populates="channel",
        cascade="all, delete-orphan"
    )
    members: Mapped[List["User"]] = relationship(
        secondary="channel_members",
        back_populates="channels",
        viewonly=True
    )
```

### Relationship Options

```python
# Bidirectional with cleanup
# cascade="all, delete-orphan" — deletes children when parent is removed.
relationship(back_populates="parent", cascade="all, delete-orphan")

# Read-only convenience relationship
# viewonly=True — convenience read-only relationship.
relationship(viewonly=True)

# Lazy loading (load when accessed)
relationship(lazy="select")

# Eager loading (load with parent)
relationship(lazy="joined")
```

## Checklist

Before committing a new model:

- [ ] File placed in `app/models/` directory
- [ ] Class inherits from `Base`
- [ ] `__tablename__` follows `snake_case`
- [ ] Uses `Mapped[Type]` for all fields
- [ ] Uses `mapped_column()` not `Column()`
- [ ] Primary key is UUID
- [ ] All nullable fields use `Type | None`
- [ ] Has `created_at` timestamp
- [ ] Has `updated_at` timestamp (if applicable)
- [ ] Indexes on frequently queried fields
- [ ] Relationships have `back_populates`
- [ ] Importing from `__init__.py`
- [ ] Has docstring explaining model
- [ ] Has `__repr__()` method
- [ ] Type hints on all fields
- [ ] Cascade delete on dependent relationships
- [ ] Uses Literal for enum-like fields

---

## Resources

- [SQLAlchemy 2.0 Docs](https://docs.sqlalchemy.org/en/20/)
- [Mapped Type Guide](https://docs.sqlalchemy.org/en/20/orm/mapping_api.html#sqlalchemy.orm.Mapped)
- [Relationship Guide](https://docs.sqlalchemy.org/en/20/orm/relationships.html)
