FROM python:3.12

# Set working directory
WORKDIR /workspace

# Install PostgreSQL client
RUN apt-get update && apt-get install -y \
    postgresql-client

# Install system dependencies for GitHub CLI
RUN apt-get install -y \
    curl \
    gnupg \
    ca-certificates

# Install GitHub CLI
RUN curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg \
    && chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
    && apt-get update \
    && apt-get install -y gh

# Upgrade pip
RUN pip install --upgrade pip

# Install Python dependencies
RUN pip install \
    flask \
    flask-sqlalchemy \
    python-dotenv \
    sqlalchemy \
    gunicorn \
    psycopg2-binary \
    requests

# Expose Flask port
EXPOSE 5000

