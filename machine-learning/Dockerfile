# --- Single-Stage Dockerfile for FastAPI Deployment using uv ---
FROM python:3.13-slim

# Set environment variables for Python and add the future venv to the PATH
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV PATH="/app/.venv/bin:$PATH"

# Set the working directory
WORKDIR /app

# Install uv globally in the container
RUN pip install uv

# Copy your dependency management files
COPY pyproject.toml uv.lock ./

# Create a virtual environment in the current directory (.venv)
# and then install all dependencies from uv.lock into it.
# uv automatically detects and uses the .venv in the current directory for the sync command.
RUN uv venv && uv sync

# Copy your application code into the container
COPY ./app ./app

# Copy the .env file with your environment variables
COPY .env .

# Expose the port the app will run on
EXPOSE 8000

# Define the command to run the application.
# 'uvicorn' can be called directly because its location is now in the PATH.
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

