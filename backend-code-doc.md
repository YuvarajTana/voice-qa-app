# Voice Q&A Application - Backend Implementation Code

## Project Structure
```
voice-qa-app/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── schemas.py
│   │   │   └── database.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── voice_service.py
│   │   │   ├── llm_service.py
│   │   │   ├── question_detector.py
│   │   │   └── session_manager.py
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── routes/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── voice.py
│   │   │   │   ├── question.py
│   │   │   │   ├── answer.py
│   │   │   │   └── session.py
│   │   │   └── dependencies.py
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── exceptions.py
│   │   │   ├── security.py
│   │   │   └── logging.py
│   │   └── utils/
│   │       ├── __init__.py
│   │       ├── audio_processor.py
│   │       └── validators.py
│   ├── tests/
│   │   ├── __init__.py
│   │   └── test_main.py
│   ├── .env.example
│   ├── .gitignore
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── README.md
```

## 1. Dependencies and Configuration Files

### requirements.txt
```txt
# Core Framework
fastapi==0.115.0
uvicorn[standard]==0.32.0
python-multipart==0.0.9

# API Clients
openai==1.54.0
anthropic==0.34.0
assemblyai==0.33.0

# Data Validation & Serialization
pydantic==2.9.2
pydantic-settings==2.6.0

# Async Support
aiohttp==3.10.10
aiofiles==24.1.0
httpx==0.27.2

# WebSocket Support
websockets==13.1
python-socketio==5.11.4

# Database (Optional)
sqlalchemy==2.0.35
alembic==1.13.3
asyncpg==0.29.0

# Utilities
python-dotenv==1.0.1
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-dateutil==2.9.0

# Audio Processing
pydub==0.25.1
numpy==1.26.4

# Monitoring & Logging
loguru==0.7.2
prometheus-client==0.21.0

# CORS Support
fastapi-cors==0.0.6

# Redis for caching (optional)
redis==5.2.0
```

### requirements-dev.txt
```txt
-r requirements.txt
pytest==8.3.3
pytest-asyncio==0.24.0
pytest-cov==5.0.0
black==24.10.0
flake8==7.1.1
mypy==1.11.2
pre-commit==3.8.0
```

### .env.example
```env
# Application Settings
APP_NAME=Voice Q&A Application
APP_VERSION=1.0.0
DEBUG=True
PORT=8000
HOST=0.0.0.0

# Security
SECRET_KEY=your-secret-key-here-change-this-in-production
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# API Keys
ASSEMBLYAI_API_KEY=your-assemblyai-api-key
OPENAI_API_KEY=your-openai-api-key
ANTHROPIC_API_KEY=your-anthropic-api-key

# LLM Settings
LLM_PROVIDER=openai  # or 'anthropic'
LLM_MODEL=gpt-4-turbo-preview  # or 'claude-3-opus-20240229'
MAX_TOKENS=2000
TEMPERATURE=0.7

# Database (Optional)
DATABASE_URL=postgresql+asyncpg://user:password@localhost/voiceqa
REDIS_URL=redis://localhost:6379/0

# CORS Settings
CORS_ORIGINS=http://localhost:3000,http://localhost:3001
CORS_ALLOW_CREDENTIALS=True
CORS_ALLOW_METHODS=*
CORS_ALLOW_HEADERS=*

# File Upload Settings
MAX_FILE_SIZE=10485760  # 10MB in bytes
ALLOWED_AUDIO_FORMATS=wav,mp3,m4a,webm,ogg

# Logging
LOG_LEVEL=INFO
LOG_FILE=logs/app.log
```

### .gitignore
```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# Environment
.env
.env.local
.env.*.local

# Logs
logs/
*.log

# Testing
.coverage
.pytest_cache/
htmlcov/

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Docker
docker-compose.override.yml

# Temporary files
*.tmp
temp/
tmp/

# Audio files (for testing)
*.wav
*.mp3
*.m4a
*.webm
*.ogg
```

## 2. Core Application Files

### app/__init__.py
```python
"""Voice Q&A Application Backend Package"""
__version__ = "1.0.0"
```

### app/config.py
```python
from pydantic_settings import BaseSettings
from pydantic import Field, validator
from typing import List, Optional
from functools import lru_cache
import os
from pathlib import Path

class Settings(BaseSettings):
    # Application Settings
    app_name: str = Field(default="Voice Q&A Application")
    app_version: str = Field(default="1.0.0")
    debug: bool = Field(default=False)
    port: int = Field(default=8000)
    host: str = Field(default="0.0.0.0")
    
    # Security
    secret_key: str = Field(..., min_length=32)
    algorithm: str = Field(default="HS256")
    access_token_expire_minutes: int = Field(default=30)
    
    # API Keys
    assemblyai_api_key: str = Field(...)
    openai_api_key: Optional[str] = Field(default=None)
    anthropic_api_key: Optional[str] = Field(default=None)
    
    # LLM Settings
    llm_provider: str = Field(default="openai")
    llm_model: str = Field(default="gpt-4-turbo-preview")
    max_tokens: int = Field(default=2000)
    temperature: float = Field(default=0.7)
    
    # Database
    database_url: Optional[str] = Field(default=None)
    redis_url: Optional[str] = Field(default=None)
    
    # CORS Settings
    cors_origins: List[str] = Field(default=["http://localhost:3000"])
    cors_allow_credentials: bool = Field(default=True)
    cors_allow_methods: List[str] = Field(default=["*"])
    cors_allow_headers: List[str] = Field(default=["*"])
    
    # File Upload Settings
    max_file_size: int = Field(default=10485760)  # 10MB
    allowed_audio_formats: List[str] = Field(
        default=["wav", "mp3", "m4a", "webm", "ogg"]
    )
    
    # Logging
    log_level: str = Field(default="INFO")
    log_file: Optional[str] = Field(default="logs/app.log")
    
    @validator("cors_origins", pre=True)
    def parse_cors_origins(cls, v):
        if isinstance(v, str):
            return [origin.strip() for origin in v.split(",")]
        return v
    
    @validator("allowed_audio_formats", pre=True)
    def parse_audio_formats(cls, v):
        if isinstance(v, str):
            return [fmt.strip() for fmt in v.split(",")]
        return v
    
    @validator("llm_provider")
    def validate_llm_provider(cls, v, values):
        if v == "openai" and not values.get("openai_api_key"):
            raise ValueError("OpenAI API key required when using OpenAI provider")
        if v == "anthropic" and not values.get("anthropic_api_key"):
            raise ValueError("Anthropic API key required when using Anthropic provider")
        return v
    
    class Config:
        env_file = ".env"
        case_sensitive = False
        extra = "ignore"

@lru_cache()
def get_settings() -> Settings:
    """Get cached settings instance"""
    return Settings()

# Create logs directory if it doesn't exist
log_dir = Path("logs")
log_dir.mkdir(exist_ok=True)
```

### app/main.py
```python
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from contextlib import asynccontextmanager
import logging
from loguru import logger
import sys

from app.config import get_settings
from app.api.routes import voice, question, answer, session
from app.core.exceptions import CustomException
from app.core.logging import setup_logging

settings = get_settings()

@asynccontextmanager
async def lifespan(app: FastAPI):
    """
    Manage application lifecycle
    """
    # Startup
    logger.info("Starting Voice Q&A Application...")
    setup_logging(settings.log_level, settings.log_file)
    
    # Initialize services here if needed
    # await initialize_database()
    # await initialize_cache()
    
    yield
    
    # Shutdown
    logger.info("Shutting down Voice Q&A Application...")
    # await close_database()
    # await close_cache()

# Create FastAPI instance
app = FastAPI(
    title=settings.app_name,
    version=settings.app_version,
    debug=settings.debug,
    lifespan=lifespan,
    docs_url="/api/docs",
    redoc_url="/api/redoc",
    openapi_url="/api/openapi.json"
)

# Configure CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=settings.cors_allow_credentials,
    allow_methods=settings.cors_allow_methods,
    allow_headers=settings.cors_allow_headers,
)

# Custom exception handler
@app.exception_handler(CustomException)
async def custom_exception_handler(request: Request, exc: CustomException):
    return JSONResponse(
        status_code=exc.status_code,
        content={"detail": exc.detail, "error_code": exc.error_code}
    )

# Global exception handler
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    logger.error(f"Unhandled exception: {str(exc)}", exc_info=True)
    return JSONResponse(
        status_code=500,
        content={"detail": "Internal server error", "error_code": "INTERNAL_ERROR"}
    )

# Include routers
app.include_router(voice.router, prefix="/api/voice", tags=["Voice"])
app.include_router(question.router, prefix="/api/question", tags=["Question"])
app.include_router(answer.router, prefix="/api/answer", tags=["Answer"])
app.include_router(session.router, prefix="/api/session", tags=["Session"])

# Health check endpoint
@app.get("/health")
async def health_check():
    return {
        "status": "healthy",
        "app_name": settings.app_name,
        "version": settings.app_version
    }

# Root endpoint
@app.get("/")
async def root():
    return {
        "message": "Welcome to Voice Q&A Application API",
        "docs": "/api/docs",
        "health": "/health"
    }

# WebSocket endpoint for real-time updates
from fastapi import WebSocket, WebSocketDisconnect
from app.services.session_manager import SessionManager

session_manager = SessionManager()

@app.websocket("/ws/session/{session_id}")
async def websocket_endpoint(websocket: WebSocket, session_id: str):
    await session_manager.connect(websocket, session_id)
    try:
        while True:
            data = await websocket.receive_text()
            await session_manager.process_message(session_id, data)
    except WebSocketDisconnect:
        session_manager.disconnect(session_id)
```

## 3. Models and Schemas

### app/models/schemas.py
```python
from pydantic import BaseModel, Field, validator
from typing import Optional, List, Dict, Any
from datetime import datetime
from enum import Enum
import uuid

class AudioFormat(str, Enum):
    WAV = "wav"
    MP3 = "mp3"
    M4A = "m4a"
    WEBM = "webm"
    OGG = "ogg"

class LLMProvider(str, Enum):
    OPENAI = "openai"
    ANTHROPIC = "anthropic"

class ProcessingStatus(str, Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"

# Request Models
class AudioUploadRequest(BaseModel):
    audio_data: str = Field(..., description="Base64 encoded audio data")
    format: AudioFormat = Field(default=AudioFormat.WAV)
    session_id: Optional[str] = Field(default_factory=lambda: str(uuid.uuid4()))
    
    @validator("audio_data")
    def validate_audio_data(cls, v):
        if not v:
            raise ValueError("Audio data cannot be empty")
        return v

class TranscriptionRequest(BaseModel):
    audio_url: Optional[str] = None
    audio_file: Optional[bytes] = None
    language: Optional[str] = Field(default="en")
    
    @validator("audio_url", "audio_file")
    def validate_audio_source(cls, v, values):
        if not v and not values.get("audio_file") and not values.get("audio_url"):
            raise ValueError("Either audio_url or audio_file must be provided")
        return v

class QuestionDetectionRequest(BaseModel):
    text: str = Field(..., min_length=1)
    context: Optional[str] = None
    threshold: float = Field(default=0.7, ge=0, le=1)

class AnswerGenerationRequest(BaseModel):
    question: str = Field(..., min_length=1)
    context: Optional[str] = None
    session_id: Optional[str] = None
    provider: Optional[LLMProvider] = None
    max_tokens: Optional[int] = Field(default=500, ge=50, le=4000)
    temperature: Optional[float] = Field(default=0.7, ge=0, le=1)

# Response Models
class TranscriptionResponse(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    text: str
    confidence: Optional[float] = None
    duration: Optional[float] = None
    words: Optional[List[Dict[str, Any]]] = None
    status: ProcessingStatus
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    error: Optional[str] = None

class QuestionDetectionResponse(BaseModel):
    is_question: bool
    confidence: float
    question_type: Optional[str] = None
    extracted_question: Optional[str] = None

class AnswerResponse(BaseModel):
    id: str = Field(default_factory=lambda: str(uuid.uuid4()))
    question_id: Optional[str] = None
    answer: str
    provider: LLMProvider
    model: str
    tokens_used: Optional[int] = None
    processing_time: Optional[float] = None
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class SessionResponse(BaseModel):
    session_id: str
    created_at: datetime
    updated_at: datetime
    questions: List[Dict[str, Any]]
    answers: List[Dict[str, Any]]
    total_interactions: int

# WebSocket Messages
class WSMessage(BaseModel):
    type: str
    session_id: str
    data: Dict[str, Any]
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class WSTranscriptionUpdate(BaseModel):
    partial_text: str
    is_final: bool
    confidence: Optional[float] = None

# Error Models
class ErrorResponse(BaseModel):
    detail: str
    error_code: str
    timestamp: datetime = Field(default_factory=datetime.utcnow)
    request_id: Optional[str] = None
```

## 4. Core Utilities

### app/core/exceptions.py
```python
from typing import Optional

class CustomException(Exception):
    def __init__(
        self,
        detail: str,
        status_code: int = 400,
        error_code: Optional[str] = None
    ):
        self.detail = detail
        self.status_code = status_code
        self.error_code = error_code or "CUSTOM_ERROR"
        super().__init__(self.detail)

class AudioProcessingError(CustomException):
    def __init__(self, detail: str):
        super().__init__(detail, 422, "AUDIO_PROCESSING_ERROR")

class TranscriptionError(CustomException):
    def __init__(self, detail: str):
        super().__init__(detail, 500, "TRANSCRIPTION_ERROR")

class LLMError(CustomException):
    def __init__(self, detail: str):
        super().__init__(detail, 500, "LLM_ERROR")

class ValidationError(CustomException):
    def __init__(self, detail: str):
        super().__init__(detail, 400, "VALIDATION_ERROR")

class AuthenticationError(CustomException):
    def __init__(self, detail: str):
        super().__init__(detail, 401, "AUTHENTICATION_ERROR")

class RateLimitError(CustomException):
    def __init__(self, detail: str):
        super().__init__(detail, 429, "RATE_LIMIT_ERROR")
```

### app/core/logging.py
```python
import logging
import sys
from pathlib import Path
from loguru import logger
from typing import Optional

def setup_logging(log_level: str = "INFO", log_file: Optional[str] = None):
    """
    Configure application logging using loguru
    """
    # Remove default logger
    logger.remove()
    
    # Console logging with color
    logger.add(
        sys.stdout,
        format="<green>{time:YYYY-MM-DD HH:mm:ss}</green> | <level>{level: <8}</level> | <cyan>{name}</cyan>:<cyan>{function}</cyan>:<cyan>{line}</cyan> - <level>{message}</level>",
        level=log_level,
        colorize=True
    )
    
    # File logging if specified
    if log_file:
        log_path = Path(log_file)
        log_path.parent.mkdir(parents=True, exist_ok=True)
        
        logger.add(
            log_file,
            format="{time:YYYY-MM-DD HH:mm:ss} | {level: <8} | {name}:{function}:{line} - {message}",
            level=log_level,
            rotation="10 MB",
            retention="7 days",
            compression="zip"
        )
    
    # Intercept standard logging
    class InterceptHandler(logging.Handler):
        def emit(self, record):
            logger_opt = logger.opt(depth=6, exception=record.exc_info)
            logger_opt.log(record.levelname, record.getMessage())
    
    logging.basicConfig(handlers=[InterceptHandler()], level=0)
```

## 5. Services Implementation

### app/services/voice_service.py
```python
import assemblyai as aai
from typing import Optional, Dict, Any
import base64
import tempfile
import os
from pathlib import Path
from loguru import logger

from app.config import get_settings
from app.core.exceptions import AudioProcessingError, TranscriptionError
from app.models.schemas import TranscriptionResponse, ProcessingStatus

settings = get_settings()

class VoiceService:
    def __init__(self):
        """Initialize AssemblyAI client"""
        aai.settings.api_key = settings.assemblyai_api_key
        self.transcriber = aai.Transcriber()
    
    async def transcribe_audio(
        self,
        audio_data: Optional[str] = None,
        audio_file: Optional[bytes] = None,
        audio_url: Optional[str] = None,
        language: str = "en"
    ) -> TranscriptionResponse:
        """
        Transcribe audio using AssemblyAI
        """
        try:
            # Prepare audio source
            if audio_data:
                # Decode base64 audio
                audio_bytes = base64.b64decode(audio_data)
                
                # Save to temporary file
                with tempfile.NamedTemporaryFile(suffix=".wav", delete=False) as tmp_file:
                    tmp_file.write(audio_bytes)
                    tmp_file_path = tmp_file.name
                
                # Transcribe from file
                config = aai.TranscriptionConfig(language_code=language)
                transcript = self.transcriber.transcribe(tmp_file_path, config=config)
                
                # Clean up temp file
                os.unlink(tmp_file_path)
                
            elif audio_file:
                # Save bytes to temporary file
                with tempfile.NamedTemporaryFile(suffix=".wav", delete=False) as tmp_file:
                    tmp_file.write(audio_file)
                    tmp_file_path = tmp_file.name
                
                # Transcribe from file
                config = aai.TranscriptionConfig(language_code=language)
                transcript = self.transcriber.transcribe(tmp_file_path, config=config)
                
                # Clean up temp file
                os.unlink(tmp_file_path)
                
            elif audio_url:
                # Transcribe from URL
                config = aai.TranscriptionConfig(language_code=language)
                transcript = self.transcriber.transcribe(audio_url, config=config)
                
            else:
                raise AudioProcessingError("No audio source provided")
            
            # Check for errors
            if transcript.status == aai.TranscriptStatus.error:
                raise TranscriptionError(f"Transcription failed: {transcript.error}")
            
            # Prepare response
            return TranscriptionResponse(
                text=transcript.text or "",
                confidence=transcript.confidence,
                duration=transcript.audio_duration,
                words=[
                    {
                        "text": word.text,
                        "start": word.start,
                        "end": word.end,
                        "confidence": word.confidence
                    }
                    for word in (transcript.words or [])
                ],
                status=ProcessingStatus.COMPLETED
            )
            
        except Exception as e:
            logger.error(f"Transcription error: {str(e)}")
            raise TranscriptionError(f"Failed to transcribe audio: {str(e)}")
    
    async def stream_transcription(self, audio_stream):
        """
        Real-time transcription streaming (WebSocket)
        """
        # This would require AssemblyAI's real-time API
        # Implementation depends on specific requirements
        pass
```

### app/services/llm_service.py
```python
from typing import Optional, Dict, Any
import openai
from anthropic import Anthropic
from loguru import logger
import time

from app.config import get_settings
from app.core.exceptions import LLMError
from app.models.schemas import LLMProvider, AnswerResponse

settings = get_settings()

class LLMService:
    def __init__(self):
        """Initialize LLM clients"""
        self.provider = settings.llm_provider
        
        if self.provider == "openai" and settings.openai_api_key:
            openai.api_key = settings.openai_api_key
            self.openai_client = openai.OpenAI()
        
        if self.provider == "anthropic" and settings.anthropic_api_key:
            self.anthropic_client = Anthropic(api_key=settings.anthropic_api_key)
    
    async def generate_answer(
        self,
        question: str,
        context: Optional[str] = None,
        provider: Optional[LLMProvider] = None,
        max_tokens: int = 500,
        temperature: float = 0.7
    ) -> AnswerResponse:
        """
        Generate answer using specified LLM provider
        """
        provider = provider or self.provider
        start_time = time.time()
        
        try:
            # Prepare prompt
            system_prompt = "You are a helpful AI assistant. Answer questions clearly and concisely."
            
            if context:
                user_prompt = f"Context: {context}\n\nQuestion: {question}"
            else:
                user_prompt = question
            
            # Generate based on provider
            if provider == "openai":
                answer, model, tokens = await self._generate_openai(
                    system_prompt, user_prompt, max_tokens, temperature
                )
            elif provider == "anthropic":
                answer, model, tokens = await self._generate_anthropic(
                    system_prompt, user_prompt, max_tokens, temperature
                )
            else:
                raise LLMError(f"Unsupported provider: {provider}")
            
            processing_time = time.time() - start_time
            
            return AnswerResponse(
                answer=answer,
                provider=provider,
                model=model,
                tokens_used=tokens,
                processing_time=processing_time
            )
            
        except Exception as e:
            logger.error(f"LLM error: {str(e)}")
            raise LLMError(f"Failed to generate answer: {str(e)}")
    
    async def _generate_openai(
        self,
        system_prompt: str,
        user_prompt: str,
        max_tokens: int,
        temperature: float
    ) -> tuple[str, str, int]:
        """Generate using OpenAI"""
        response = self.openai_client.chat.completions.create(
            model=settings.llm_model,
            messages=[
                {"role": "system", "content": system_prompt},
                {"role": "user", "content": user_prompt}
            ],
            max_tokens=max_tokens,
            temperature=temperature
        )
        
        answer = response.choices[0].message.content
        model = response.model
        tokens = response.usage.total_tokens if response.usage else None
        
        return answer, model, tokens
    
    async def _generate_anthropic(
        self,
        system_prompt: str,
        user_prompt: str,
        max_tokens: int,
        temperature: float
    ) -> tuple[str, str, int]:
        """Generate using Anthropic"""
        response = self.anthropic_client.messages.create(
            model=settings.llm_model,
            system=system_prompt,
            messages=[
                {"role": "user", "content": user_prompt}
            ],
            max_tokens=max_tokens,
            temperature=temperature
        )
        
        answer = response.content[0].text
        model = response.model
        tokens = response.usage.input_tokens + response.usage.output_tokens
        
        return answer, model, tokens
```

### app/services/question_detector.py
```python
import re
from typing import Dict, Any, Optional
from loguru import logger

from app.models.schemas import QuestionDetectionResponse

class QuestionDetector:
    """
    Service for detecting if text contains questions
    """
    
    # Question patterns
    QUESTION_WORDS = [
        "what", "when", "where", "who", "whom", "whose", "which", "why", "how",
        "is", "are", "am", "was", "were", "do", "does", "did", "can", "could",
        "will", "would", "should", "shall", "may", "might", "must", "ought"
    ]
    
    QUESTION_PATTERNS = [
        r"^(what|when|where|who|whom|whose|which|why|how)\s+.*\?*$",
        r"^(is|are|am|was|were|do|does|did|can|could|will|would|should|shall|may|might|must)\s+.*\?*$",
        r".*\?$",  # Ends with question mark
    ]
    
    def detect_question(
        self,
        text: str,
        threshold: float = 0.7
    ) -> QuestionDetectionResponse:
        """
        Detect if text is a question
        """
        if not text:
            return QuestionDetectionResponse(
                is_question=False,
                confidence=0.0
            )
        
        text_lower = text.lower().strip()
        confidence = 0.0
        question_type = None
        
        # Check for question mark
        if text.strip().endswith("?"):
            confidence += 0.5
            
        # Check for question words at the beginning
        first_word = text_lower.split()[0] if text_lower.split() else ""
        if first_word in self.QUESTION_WORDS:
            confidence += 0.4
            question_type = self._get_question_type(first_word)
        
        # Check patterns
        for pattern in self.QUESTION_PATTERNS:
            if re.match(pattern, text_lower, re.IGNORECASE):
                confidence = min(confidence + 0.3, 1.0)
                break
        
        # Additional heuristics
        if "?" in text:
            confidence = min(confidence + 0.2, 1.0)
        
        # Determine if it's a question
        is_question = confidence >= threshold
        
        return QuestionDetectionResponse(
            is_question=is_question,
            confidence=confidence,
            question_type=question_type,
            extracted_question=text if is_question else None
        )
    
    def _get_question_type(self, first_word: str) -> str:
        """
        Determine question type based on first word
        """
        type_mapping = {
            "what": "information",
            "when": "time",
            "where": "location",
            "who": "person",
            "whom": "person",
            "whose": "possession",
            "which": "choice",
            "why": "reason",
            "how": "method",
            "is": "yes/no",
            "are": "yes/no",
            "do": "yes/no",
            "does": "yes/no",
            "can": "ability",
            "could": "possibility",
            "will": "future",
            "would": "conditional",
            "should": "advice"
        }
        return type_mapping.get(first_word, "general")
```

### app/services/session_manager.py
```python
from typing import Dict, List, Optional
from fastapi import WebSocket
from datetime import datetime
import json
import uuid
from loguru import logger

from app.models.schemas import WSMessage, SessionResponse

class SessionManager:
    """
    Manage WebSocket sessions and conversation history
    """
    
    def __init__(self):
        self.active_connections: Dict[str, WebSocket] = {}
        self.sessions: Dict[str, Dict] = {}
    
    async def connect(self, websocket: WebSocket, session_id: str):
        """Accept WebSocket connection"""
        await websocket.accept()
        self.active_connections[session_id] = websocket
        
        # Initialize session if new
        if session_id not in self.sessions:
            self.sessions[session_id] = {
                "created_at": datetime.utcnow(),
                "updated_at": datetime.utcnow(),
                "questions": [],
                "answers": [],
                "interactions": []
            }
        
        # Send connection confirmation
        await self.send_message(
            session_id,
            {
                "type": "connection",
                "status": "connected",
                "session_id": session_id
            }
        )
        logger.info(f"WebSocket connected: {session_id}")
    
    def disconnect(self, session_id: str):
        """Handle WebSocket disconnection"""
        if session_id in self.active_connections:
            del self.active_connections[session_id]
            logger.info(f"WebSocket disconnected: {session_id}")
    
    async def send_message(self, session_id: str, data: Dict):
        """Send message to specific session"""
        if session_id in self.active_connections:
            websocket = self.active_connections[session_id]
            message = WSMessage(
                type=data.get("type", "update"),
                session_id=session_id,
                data=data
            )
            await websocket.send_json(message.dict())
    
    async def broadcast(self, data: Dict):
        """Broadcast message to all connected sessions"""
        for session_id in self.active_connections:
            await self.send_message(session_id, data)
    
    async def process_message(self, session_id: str, message: str):
        """Process incoming WebSocket message"""
        try:
            data = json.loads(message)
            message_type = data.get("type")
            
            if message_type == "ping":
                await self.send_message(session_id, {"type": "pong"})
            
            elif message_type == "transcription":
                # Handle transcription update
                self.add_interaction(session_id, "transcription", data)
                await self.send_message(
                    session_id,
                    {
                        "type": "transcription_received",
                        "data": data
                    }
                )
            
            elif message_type == "question":
                # Handle question
                self.add_question(session_id, data.get("question"))
                await self.send_message(
                    session_id,
                    {
                        "type": "question_received",
                        "data": data
                    }
                )
            
            elif message_type == "answer":
                # Handle answer
                self.add_answer(session_id, data.get("answer"))
                await self.send_message(
                    session_id,
                    {
                        "type": "answer_received",
                        "data": data
                    }
                )
                
        except json.JSONDecodeError:
            logger.error(f"Invalid JSON received: {message}")
        except Exception as e:
            logger.error(f"Error processing message: {str(e)}")
    
    def add_question(self, session_id: str, question: Dict):
        """Add question to session"""
        if session_id in self.sessions:
            self.sessions[session_id]["questions"].append({
                "id": str(uuid.uuid4()),
                "text": question.get("text"),
                "timestamp": datetime.utcnow(),
                **question
            })
            self.sessions[session_id]["updated_at"] = datetime.utcnow()
    
    def add_answer(self, session_id: str, answer: Dict):
        """Add answer to session"""
        if session_id in self.sessions:
            self.sessions[session_id]["answers"].append({
                "id": str(uuid.uuid4()),
                "text": answer.get("text"),
                "timestamp": datetime.utcnow(),
                **answer
            })
            self.sessions[session_id]["updated_at"] = datetime.utcnow()
    
    def add_interaction(self, session_id: str, interaction_type: str, data: Dict):
        """Add interaction to session"""
        if session_id in self.sessions:
            self.sessions[session_id]["interactions"].append({
                "type": interaction_type,
                "timestamp": datetime.utcnow(),
                "data": data
            })
    
    def get_session(self, session_id: str) -> Optional[SessionResponse]:
        """Get session data"""
        if session_id not in self.sessions:
            return None
        
        session_data = self.sessions[session_id]
        return SessionResponse(
            session_id=session_id,
            created_at=session_data["created_at"],
            updated_at=session_data["updated_at"],
            questions=session_data["questions"],
            answers=session_data["answers"],
            total_interactions=len(session_data["interactions"])
        )
    
    def get_all_sessions(self) -> List[str]:
        """Get all session IDs"""
        return list(self.sessions.keys())
```

## 6. API Routes

### app/api/routes/__init__.py
```python
# Empty file to make routes a package
```

### app/api/routes/voice.py
```python
from fastapi import APIRouter, UploadFile, File, HTTPException, Form
from typing import Optional
import base64
from loguru import logger

from app.services.voice_service import VoiceService
from app.models.schemas import (
    AudioUploadRequest,
    TranscriptionRequest,
    TranscriptionResponse
)
from app.core.exceptions import AudioProcessingError
from app.config import get_settings

settings = get_settings()
router = APIRouter()
voice_service = VoiceService()

@router.post("/upload", response_model=TranscriptionResponse)
async def upload_audio(request: AudioUploadRequest):
    """
    Upload base64 encoded audio for transcription
    """
    try:
        result = await voice_service.transcribe_audio(
            audio_data=request.audio_data,
            language="en"
        )
        return result
    except AudioProcessingError as e:
        raise HTTPException(status_code=422, detail=str(e))
    except Exception as e:
        logger.error(f"Upload error: {str(e)}")
        raise HTTPException(status_code=500, detail="Failed to process audio")

@router.post("/upload-file", response_model=TranscriptionResponse)
async def upload_audio_file(
    file: UploadFile = File(...),
    session_id: Optional[str] = Form(None)
):
    """
    Upload audio file for transcription
    """
    # Validate file format
    file_extension = file.filename.split(".")[-1].lower()
    if file_extension not in settings.allowed_audio_formats:
        raise HTTPException(
            status_code=400,
            detail=f"Invalid file format. Allowed: {settings.allowed_audio_formats}"
        )
    
    # Validate file size
    contents = await file.read()
    if len(contents) > settings.max_file_size:
        raise HTTPException(
            status_code=413,
            detail=f"File too large. Max size: {settings.max_file_size} bytes"
        )
    
    try:
        result = await voice_service.transcribe_audio(
            audio_file=contents,
            language="en"
        )
        return result
    except Exception as e:
        logger.error(f"File upload error: {str(e)}")
        raise HTTPException(status_code=500, detail="Failed to process audio file")

@router.post("/transcribe", response_model=TranscriptionResponse)
async def transcribe_audio(request: TranscriptionRequest):
    """
    Transcribe audio from URL or file
    """
    try:
        result = await voice_service.transcribe_audio(
            audio_url=request.audio_url,
            audio_file=request.audio_file,
            language=request.language
        )
        return result
    except Exception as e:
        logger.error(f"Transcription error: {str(e)}")
        raise HTTPException(status_code=500, detail="Transcription failed")
```

### app/api/routes/question.py
```python
from fastapi import APIRouter, HTTPException
from loguru import logger

from app.services.question_detector import QuestionDetector
from app.models.schemas import (
    QuestionDetectionRequest,
    QuestionDetectionResponse
)

router = APIRouter()
question_detector = QuestionDetector()

@router.post("/detect", response_model=QuestionDetectionResponse)
async def detect_question(request: QuestionDetectionRequest):
    """
    Detect if text contains a question
    """
    try:
        result = question_detector.detect_question(
            text=request.text,
            threshold=request.threshold
        )
        return result
    except Exception as e:
        logger.error(f"Question detection error: {str(e)}")
        raise HTTPException(status_code=500, detail="Failed to detect question")
```

### app/api/routes/answer.py
```python
from fastapi import APIRouter, HTTPException
from loguru import logger

from app.services.llm_service import LLMService
from app.models.schemas import (
    AnswerGenerationRequest,
    AnswerResponse
)
from app.core.exceptions import LLMError

router = APIRouter()
llm_service = LLMService()

@router.post("/generate", response_model=AnswerResponse)
async def generate_answer(request: AnswerGenerationRequest):
    """
    Generate answer for a question using LLM
    """
    try:
        result = await llm_service.generate_answer(
            question=request.question,
            context=request.context,
            provider=request.provider,
            max_tokens=request.max_tokens,
            temperature=request.temperature
        )
        return result
    except LLMError as e:
        raise HTTPException(status_code=500, detail=str(e))
    except Exception as e:
        logger.error(f"Answer generation error: {str(e)}")
        raise HTTPException(status_code=500, detail="Failed to generate answer")
```

### app/api/routes/session.py
```python
from fastapi import APIRouter, HTTPException
from typing import List
from loguru import logger

from app.services.session_manager import SessionManager
from app.models.schemas import SessionResponse

router = APIRouter()
session_manager = SessionManager()

@router.get("/{session_id}", response_model=SessionResponse)
async def get_session(session_id: str):
    """
    Get session data by ID
    """
    session = session_manager.get_session(session_id)
    if not session:
        raise HTTPException(status_code=404, detail="Session not found")
    return session

@router.get("/", response_model=List[str])
async def list_sessions():
    """
    List all active sessions
    """
    return session_manager.get_all_sessions()
```

## 7. Docker Configuration

### Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first for better caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Create logs directory
RUN mkdir -p logs

# Expose port
EXPOSE 8000

# Run the application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

### docker-compose.yml
```yaml
version: '3.8'

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    env_file:
      - ./backend/.env
    volumes:
      - ./backend:/app
      - ./backend/logs:/app/logs
    networks:
      - voiceqa-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    networks:
      - voiceqa-network
    restart: unless-stopped
    volumes:
      - redis-data:/data

networks:
  voiceqa-network:
    driver: bridge

volumes:
  redis-data:
```

## 8. Test Script

### test_flow.py
```python
import requests
import json
import time

BASE_URL = "http://localhost:8000/api"

def test_question_detection():
    """Test question detection endpoint"""
    print("Testing Question Detection...")
    response = requests.post(
        f"{BASE_URL}/question/detect",
        json={"text": "What is artificial intelligence?", "threshold": 0.7}
    )
    print(f"Question Detection: {response.json()}\n")
    return response.json()

def test_answer_generation():
    """Test answer generation endpoint"""
    print("Testing Answer Generation...")
    response = requests.post(
        f"{BASE_URL}/answer/generate",
        json={
            "question": "What is artificial intelligence?",
            "max_tokens": 150
        }
    )
    print(f"Answer: {response.json()}\n")
    return response.json()

def test_session():
    """Test session endpoint"""
    print("Testing Session...")
    response = requests.get(f"{BASE_URL}/session/")
    print(f"Active Sessions: {response.json()}\n")
    return response.json()

def test_health():
    """Test health endpoint"""
    print("Testing Health Check...")
    response = requests.get("http://localhost:8000/health")
    print(f"Health: {response.json()}\n")
    return response.json()

if __name__ == "__main__":
    # Run tests
    test_health()
    test_question_detection()
    test_answer_generation()
    test_session()
    
    print("All tests completed!")
```

## WebSocket Test Script

### test_websocket.js
```javascript
// WebSocket connection test
const WebSocket = require('ws');

const ws = new WebSocket('ws://localhost:8000/ws/session/test-session-1');

ws.on('open', function open() {
    console.log('Connected to WebSocket');
    
    // Send ping
    ws.send(JSON.stringify({ type: 'ping' }));
    
    // Send a transcription
    setTimeout(() => {
        ws.send(JSON.stringify({
            type: 'transcription',
            text: 'What is the weather today?'
        }));
    }, 1000);
    
    // Send a question
    setTimeout(() => {
        ws.send(JSON.stringify({
            type: 'question',
            question: {
                text: 'What is the weather today?',
                confidence: 0.95
            }
        }));
    }, 2000);
});

ws.on('message', function message(data) {
    console.log('Received:', data.toString());
});

ws.on('error', function error(err) {
    console.error('WebSocket error:', err);
});

ws.on('close', function close() {
    console.log('Disconnected from WebSocket');
});
```
