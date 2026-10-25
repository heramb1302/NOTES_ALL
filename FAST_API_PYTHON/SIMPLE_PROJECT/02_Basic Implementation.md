```python
main.py:

import uvicorn

if __name__ == "__main__":

    uvicorn.run("app.app:app", host="127.0.0.1", port=8000, reload=True)
```

```python
app.py:

from app import database
from fastapi import FastAPI
from app.schemas import Posts
from app.database import SessionLocal, engine
from sqlalchemy.orm import Session

database.Base.metadata.create_all(bind=database.engine)


def get_db():
  db = database.SessionLocal()  # <--- Change from database.Session() to database.SessionLocal()
  try:
    yield db
  finally:
    db.close()

app = FastAPI()
```

```python

database.py:

from sqlalchemy.orm import sessionmaker
from sqlalchemy import create_engine
from app.schemas import Base

db_url = "postgresql://postgres:heramb1302@localhost:5432/FAST_API_PROJECT_1"

engine = create_engine(db_url)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
```

```python
schemas.py:

from sqlalchemy.ext.declarative import declarative_base
import uuid
from datetime import datetime, timezone
#import datetime
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy import Column, Integer, String, Float, DateTime, ForeignKey, Boolean
from sqlalchemy.orm import relationship

  

Base = declarative_base()
  
class Posts(Base):

    __tablename__ = "posts"

  

    id = Column(Integer, primary_key=True, index=True)

    caption = Column(String, nullable=False)

    url = Column(String, nullable=False)

    file_type = Column(String, nullable=False)

    file_name = Column(String, nullable=False)

    created_at = Column(DateTime, default=datetime.now(timezone.utc))
```

Here is a comprehensive set of notes explaining how your FastAPI project is structured, how all the components connect, and how data flows through it:

### 1. Project Architecture & File Layout

Your project is organized as a modular FastAPI web application using **SQLAlchemy** for Object-Relational Mapping (ORM) and **PostgreSQL** as the database backend.

- **`main.py` (Root Level):** Acts as the primary entry point. It imports and runs Uvicorn to host your application.
    
- **`app/app.py`:** The heart of your FastAPI application. It initializes the FastAPI app, sets up database tables, handles database session dependencies (`get_db`), and defines your API endpoints (routes).
    
- **`app/database.py`:** Handles the connection to your PostgreSQL database using SQLAlchemy's synchronous engine and session maker.
    
- **`app/schemas.py` (Models):** Defines your database table structure and columns using SQLAlchemy Declarative Base (in your case, the `Posts` table).
    

### 2. Component Breakdown

#### A. Database Connection (`app/database.py`)

- **URL Connection:** Connects to your local PostgreSQL database (`FAST_API_PROJECT_1`) using credentials and the psycopg driver.
    
- **Engine & Session:**
    
    - `create_engine(db_url)` establishes the communication bridge with PostgreSQL.
        
    - `sessionmaker` creates local database session factories (`SessionLocal`), ensuring that every request gets its own dedicated database session.
        

#### B. Data Models / Database Tables (`app/schemas.py`)

- Inherits from `declarative_base()` to map Python classes directly to SQL database tables.
    
- The `Posts` class represents your `posts` table with fields like `id`, `caption`, `url`, `file_type`, `file_name`, and a timezone-aware `created_at` timestamp.
    

#### C. FastAPI Application & Lifecycles (`app/app.py`)

- **Table Creation:** `database.Base.metadata.create_all(bind=database.engine)` runs automatically on startup to create your database tables in PostgreSQL if they don't already exist.
    
- **Dependency Injection (`get_db`):**
    
    - Opens a database session (`db = database.SessionLocal()`) right before an API endpoint runs.
        
    - Yields the session to the path operation function.
        
    - Automatically closes the database connection (`db.close()`) in the `finally` block once the request is finished, preventing memory leaks or hanging connections.
        

### 3. How Data Flows End-to-End

1. **Server Startup:** When you run your application (`python .\main.py`), Uvicorn loads `app/app.py`. SQLAlchemy reads your models from `schemas.py` and initializes the tables in your PostgreSQL database.
    
2. **Client Request:** A user or frontend application sends an HTTP request to your server (e.g., fetching or posting data).
    
3. **Session Hand-off:** FastAPI uses the `get_db` dependency to spin up a fresh database session for that specific request.
    
4. **Database Interaction:** Your endpoint queries or updates the PostgreSQL database using SQLAlchemy models (like `Posts`), executes the operation, and returns the response as JSON back to the client.