# Voice Q&A Application - Setup and Installation Guide

## Prerequisites

Before starting, ensure you have the following installed:

- **Python 3.11+** (Check with `python --version`)
- **Node.js 16+** (Optional, for frontend - check with `node --version`)
- **Docker & Docker Compose** (Optional, for containerized deployment)
- **Git** (For version control)
- **FFmpeg** (For audio processing - required by some audio libraries)

## API Keys Required

You'll need to obtain API keys from the following services:

1. **AssemblyAI** (Required)
   - Sign up at: https://www.assemblyai.com/
   - Get your API key from the dashboard

2. **OpenAI** (Required if using OpenAI)
   - Sign up at: https://platform.openai.com/
   - Create an API key in your account settings

3. **Anthropic** (Required if using Claude)
   - Sign up at: https://console.anthropic.com/
   - Generate an API key from the console

## Step-by-Step Installation

### Step 1: Create Project Directory Structure

```bash
# Create main project directory
mkdir voice-qa-app
cd voice-qa-app

# Create backend directory structure
mkdir -p backend/app/{models,services,api/routes,core,utils}
mkdir -p backend/tests
mkdir -p backend/logs

# Create frontend directory (for later)
mkdir frontend
```

### Step 2: Download or Create Required Files

Create all the files from the backend implementation document in their respective directories. The key files to create are:

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── voice_service.py
│   │   ├── llm_service.py
│   │   ├── question_detector.py
│   │   └── session_manager.py
│   ├── api/
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── voice.py
│   │       ├── question.py
│   │       ├── answer.py
│   │       └── session.py
│   └── core/
│       ├── __init__.py
│       ├── exceptions.py
│       └── logging.py
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── .gitignore
├── Dockerfile
└── docker-compose.yml
```

### Step 3: Set Up Python Virtual Environment

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate

# On Mac/Linux:
source venv/bin/activate

# Verify activation (should show venv path)
which python
```

### Step 4: Install Python Dependencies

```bash
# Ensure you're in backend directory with activated venv
cd backend
pip install --upgrade pip

# Install all dependencies
pip install -r requirements.txt

# For development dependencies (optional)
pip install -r requirements-dev.txt

# Verify installation
pip list
```

### Step 5: Configure Environment Variables

```bash
# Copy the example environment file
cp .env.example .env

# Edit the .env file with your preferred editor
# On Mac/Linux:
nano .env
# or
vim .env

# On Windows:
notepad .env
```

Update the `.env` file with your actual values:

```env
# REQUIRED: Add your actual API keys here
ASSEMBLYAI_API_KEY=your_actual_assemblyai_key_here
OPENAI_API_KEY=your_actual_openai_key_here
ANTHROPIC_API_KEY=your_actual_anthropic_key_here

# REQUIRED: Generate a secure secret key
SECRET_KEY=generate_a_32_character_secret_key_here

# Optional: Adjust these settings as needed
DEBUG=True
PORT=8000
LLM_PROVIDER=openai
LLM_MODEL=gpt-4-turbo-preview
```

**To generate a secure secret key:**
```python
# Run this Python command to generate a secret key
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

### Step 6: Install System Dependencies

#### On Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install -y ffmpeg
```

#### On Mac (using Homebrew):
```bash
brew install ffmpeg
```

#### On Windows:
1. Download FFmpeg from: https://ffmpeg.org/download.html
2. Extract and add to system PATH
3. Verify with: `ffmpeg -version`

## Running the Application

### Option A: Direct Python Execution (Development)

```bash
# Ensure you're in the backend directory
cd backend

# Activate virtual environment
source venv/bin/activate  # Mac/Linux
# or
venv\Scripts\activate  # Windows

# Run the FastAPI application
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# The application will be available at:
# - API: http://localhost:8000
# - Docs: http://localhost:8000/api/docs
# - ReDoc: http://localhost:8000/api/redoc
```

### Option B: Using Docker Compose (Recommended)

```bash
# From the project root directory (voice-qa-app)
cd voice-qa-app

# Build and start all services
docker-compose up --build

# Or run in detached mode
docker-compose up -d --build

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Option C: Using Docker Directly

```bash
# Navigate to backend directory
cd backend

# Build Docker image
docker build -t voice-qa-backend .

# Run container
docker run -p 8000:8000 --env-file .env voice-qa-backend

# Or with volume mounting for development
docker run -p 8000:8000 --env-file .env -v $(pwd):/app voice-qa-backend
```

## Verification Steps

### 1. Check API Documentation

Open your browser and navigate to:
- Swagger UI: http://localhost:8000/api/docs
- ReDoc: http://localhost:8000/api/redoc

You should see all available endpoints documented.

### 2. Test Health Endpoint

```bash
# Using curl
curl http://localhost:8000/health

# Using httpie (install with: pip install httpie)
http GET localhost:8000/health

# Expected response:
{
  "status": "healthy",
  "app_name": "Voice Q&A Application",
  "version": "1.0.0"
}
```

### 3. Test Question Detection

```bash
# Using curl
curl -X POST "http://localhost:8000/api/question/detect" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "What is the weather today?",
    "threshold": 0.7
  }'

# Expected response:
{
  "is_question": true,
  "confidence": 0.9,
  "question_type": "information",
  "extracted_question": "What is the weather today?"
}
```

### 4. Test Answer Generation

```bash
# Using curl (requires valid API keys in .env)
curl -X POST "http://localhost:8000/api/answer/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is FastAPI?",
    "max_tokens": 200,
    "temperature": 0.7
  }'
```

### 5. Test WebSocket Connection

Create a test file `test_ws.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>WebSocket Test</title>
</head>
<body>
    <h1>WebSocket Test</h1>
    <div id="messages"></div>
    <script>
        const ws = new WebSocket('ws://localhost:8000/ws/session/test-session');
        const messages = document.getElementById('messages');
        
        ws.onopen = () => {
            messages.innerHTML += '<p>Connected to WebSocket</p>';
            ws.send(JSON.stringify({ type: 'ping' }));
        };
        
        ws.onmessage = (event) => {
            messages.innerHTML += `<p>Received: ${event.data}</p>`;
        };
        
        ws.onerror = (error) => {
            messages.innerHTML += `<p>Error: ${error}</p>`;
        };
        
        ws.onclose = () => {
            messages.innerHTML += '<p>Disconnected</p>';
        };
    </script>
</body>
</html>
```

Open this file in your browser to test WebSocket connectivity.

## Testing the Complete Flow

### Python Test Script

Create `test_api.py`:

```python
import requests
import base64
import json

BASE_URL = "http://localhost:8000"

def test_complete_flow():
    # 1. Health Check
    print("1. Testing Health Check...")
    response = requests.get(f"{BASE_URL}/health")
    print(f"   Status: {response.status_code}")
    print(f"   Response: {response.json()}\n")
    
    # 2. Question Detection
    print("2. Testing Question Detection...")
    response = requests.post(
        f"{BASE_URL}/api/question/detect",
        json={
            "text": "How does machine learning work?",
            "threshold": 0.7
        }
    )
    print(f"   Status: {response.status_code}")
    print(f"   Is Question: {response.json()['is_question']}")
    print(f"   Confidence: {response.json()['confidence']}\n")
    
    # 3. Answer Generation (requires valid API keys)
    print("3. Testing Answer Generation...")
    try:
        response = requests.post(
            f"{BASE_URL}/api/answer/generate",
            json={
                "question": "What is Python?",
                "max_tokens": 100
            }
        )
        if response.status_code == 200:
            print(f"   Status: {response.status_code}")
            print(f"   Answer preview: {response.json()['answer'][:100]}...\n")
        else:
            print(f"   Status: {response.status_code}")
            print(f"   Error: {response.json()}\n")
    except Exception as e:
        print(f"   Error: {str(e)}\n")
    
    # 4. Session Management
    print("4. Testing Session Management...")
    response = requests.get(f"{BASE_URL}/api/session/")
    print(f"   Status: {response.status_code}")
    print(f"   Active Sessions: {response.json()}\n")
    
    print("✅ All tests completed!")

if __name__ == "__main__":
    test_complete_flow()
```

Run the test:
```bash
python test_api.py
```

## Common Issues and Solutions

### Issue 1: ModuleNotFoundError

**Problem:** Python can't find installed packages

**Solution:**
```bash
# Ensure virtual environment is activated
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate      # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

### Issue 2: API Key Errors

**Problem:** Getting authentication errors from APIs

**Solution:**
1. Verify API keys are correctly set in `.env`
2. Check API key format (no extra spaces or quotes)
3. Verify API keys are active on provider dashboards
4. Test API keys directly:

```python
# Test OpenAI key
import openai
openai.api_key = "your-key"
response = openai.models.list()
print("OpenAI key is valid!")

# Test AssemblyAI key
import assemblyai as aai
aai.settings.api_key = "your-key"
print("AssemblyAI key is valid!")
```

### Issue 3: Port Already in Use

**Problem:** Error: Address already in use

**Solution:**

```bash
# Find and kill process using port 8000

# On Mac/Linux:
lsof -i :8000
kill -9 <PID>

# On Windows:
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Or use a different port:
uvicorn app.main:app --port 8001
```

### Issue 4: Docker Build Failures

**Problem:** Docker image won't build

**Solution:**
```bash
# Clean Docker cache
docker system prune -a

# Rebuild without cache
docker-compose build --no-cache

# Check Docker logs
docker-compose logs
```

### Issue 5: FFmpeg Not Found

**Problem:** Audio processing fails due to missing FFmpeg

**Solution:**
```bash
# Verify FFmpeg installation
ffmpeg -version

# If not installed, follow installation steps for your OS
# Then restart the application
```

## Performance Optimization

### 1. Enable Production Mode

Update `.env`:
```env
DEBUG=False
LOG_LEVEL=WARNING
```

### 2. Use Production Server

```bash
# Install Gunicorn
pip install gunicorn

# Run with Gunicorn (Unix/Linux only)
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

### 3. Enable Redis Caching

```bash
# Start Redis
docker run -d -p 6379:6379 redis:alpine

# Update .env
REDIS_URL=redis://localhost:6379/0
```

## Deployment Checklist

Before deploying to production:

- [ ] Set `DEBUG=False` in `.env`
- [ ] Generate strong `SECRET_KEY`
- [ ] Remove default CORS origins
- [ ] Set up proper logging
- [ ] Configure SSL/TLS
- [ ] Set up rate limiting
- [ ] Configure firewall rules
- [ ] Set up monitoring (Prometheus/Grafana)
- [ ] Configure backup strategy
- [ ] Test all endpoints thoroughly
- [ ] Document API for team members

## Next Steps

1. **Frontend Development**
   - Set up React application
   - Implement voice recording
   - Create Q&A interface
   - Connect to WebSocket

2. **Database Integration**
   - Set up PostgreSQL
   - Run Alembic migrations
   - Implement data persistence

3. **Authentication**
   - Add JWT authentication
   - Implement user management
   - Set up role-based access

4. **GCP Deployment**
   - Set up Cloud Run
   - Configure Artifact Registry
   - Set up Cloud SQL
   - Configure load balancing

### Debug Mode

Enable detailed debugging:
```python
# In app/main.py, add:
import logging
logging.basicConfig(level=logging.DEBUG)

# Or set in .env:
LOG_LEVEL=DEBUG
DEBUG=True
```

### API Testing Tools

Recommended tools for testing:

1. **Postman**: https://www.postman.com/
2. **Insomnia**: https://insomnia.rest/
3. **HTTPie**: `pip install httpie`
4. **curl**: Built-in on most systems

### Monitoring Endpoints

The application provides several monitoring endpoints:

- `/health` - Basic health check
- `/api/docs` - Interactive API documentation
- `/api/openapi.json` - OpenAPI schema

## Additional Resources

### Documentation

- **FastAPI**: https://fastapi.tiangolo.com/
- **AssemblyAI**: https://docs.assemblyai.com/
- **OpenAI**: https://platform.openai.com/docs/
- **Anthropic**: https://docs.anthropic.com/

### Community Support

- FastAPI Discord: https://discord.gg/VQjSZaeJmf
- Stack Overflow: Tag your questions with `fastapi`, `assemblyai`, etc.
- GitHub Issues: Report bugs in the project repository

## Quick Reference Commands

### Development Commands

```bash
# Start development server
uvicorn app.main:app --reload

# Run tests
pytest

# Format code
black .

# Lint code
flake8 .

# Type checking
mypy app/
```

### Docker Commands

```bash
# Build and run
docker-compose up --build

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Remove volumes
docker-compose down -v

# Shell into container
docker-compose exec backend bash
```

### Database Commands (if using PostgreSQL)

```bash
# Create migration
alembic revision --autogenerate -m "Description"

# Apply migrations
alembic upgrade head

# Rollback migration
alembic downgrade -1
```

### Production Commands

```bash
# Run with Gunicorn (Linux/Mac)
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker

# Run with PM2 (Node.js process manager)
pm2 start "uvicorn app.main:app" --name voice-qa-backend

# Check process status
pm2 status

# View logs
pm2 logs voice-qa-backend
```

## Security Best Practices

1. **Environment Variables**
   - Never commit `.env` files to git
   - Use different keys for development and production
   - Rotate API keys regularly

2. **API Security**
   - Implement rate limiting
   - Add request validation
   - Use HTTPS in production
   - Implement authentication

3. **Docker Security**
   - Use specific version tags, not `latest`
   - Run containers as non-root user
   - Scan images for vulnerabilities
   - Keep base images updated

4. **Code Security**
   - Validate all user inputs
   - Sanitize file uploads
   - Use parameterized queries
   - Keep dependencies updated

## Performance Monitoring

### Add Prometheus Metrics

```python
# In app/main.py
from prometheus_client import make_asgi_app

# Add metrics endpoint
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)
```

### Add Request Timing

```python
# In app/main.py
import time
from fastapi import Request

@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    response = await call_next(request)
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    return response
```

## Backup and Recovery

### Backup Strategy

1. **Code**: Use Git with remote repository
2. **Environment**: Document all configurations
3. **Data**: Regular database backups (if using)
4. **Logs**: Archive logs periodically

### Disaster Recovery

1. Keep infrastructure as code (Docker, Terraform)
2. Document recovery procedures
3. Test recovery process regularly
4. Maintain off-site backups

## Conclusion

Your Voice Q&A Application backend is now fully set up and running! 

**Key accomplishments:**
- ✅ FastAPI backend with WebSocket support
- ✅ Voice transcription with AssemblyAI
- ✅ Question detection logic
- ✅ LLM integration (OpenAI/Anthropic)
- ✅ Session management
- ✅ Docker containerization
- ✅ Comprehensive error handling
- ✅ Production-ready configuration

**Next recommended steps:**
1. Build the React frontend
2. Add authentication system
3. Implement database persistence
4. Deploy to cloud platform
5. Set up CI/CD pipeline

For questions or issues, refer to the troubleshooting section or consult the documentation links provided.

Happy coding! 🚀