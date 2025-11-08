# Flask DevContainer Example

A simple Flask survey application demonstrating how to use **DevContainers** with Docker in Visual Studio Code.

## What is a DevContainer?

A **DevContainer** (Development Container) is a Docker container configured as a complete development environment. Instead of installing dependencies on your local machine, everything runs inside a container, ensuring:
- Consistent environment across different machines
- No "works on my machine" issues
- Easy onboarding for new developers
- Isolation from your system dependencies

## Prerequisites

Before you begin, make sure you have the following installed:

1. **Docker Desktop** (or Docker Engine)
   - Download: [Docker Desktop](https://www.docker.com/products/docker-desktop)
   - Make sure Docker is running before opening the project

2. **Visual Studio Code**
   - Download: [VS Code](https://code.visualstudio.com/)

3. **Dev Containers Extension**
   - Open VS Code
   - Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
   - Search for "Dev Containers" by Microsoft
   - Click "Install"

## Quick Start

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd flask-devcontainer
```

### Step 2: Open in VS Code

```bash
code .
```

### Step 3: Reopen in Container

1. When VS Code opens, you'll see a notification: **"Folder contains a Dev Container configuration file"**
2. Click **"Reopen in Container"**
   - Alternatively, press `F1` (or `Cmd+Shift+P` on Mac)
   - Type "Dev Containers: Reopen in Container"
   - Press Enter

3. **First time setup:** VS Code will:
   - Build the Docker image (this may take a few minutes)
   - Install all dependencies
   - Start the container
   - Open your workspace inside the container

### Step 4: Verify You're in the Container

Look at the bottom-left corner of VS Code. You should see:
- **"Dev Container: Flask Survey App"** (green badge)
- This confirms you're working inside the container!

## Project Structure

```
flask-devcontainer/
├── .devcontainer/
│   ├── devcontainer.json    # DevContainer configuration
│   └── Dockerfile           # Docker image definition
├── templates/
│   └── survey.html          # Survey form template
├── static/
│   ├── style.css           # Stylesheet
│   └── script.js           # JavaScript
├── survey_app.py           # Flask application
└── README.md               # This file
```

## Understanding the DevContainer Setup

### `.devcontainer/devcontainer.json`

This file tells VS Code how to configure your development environment:

```json
{
  "name": "Flask Survey App",
  "build": {
    "dockerfile": "Dockerfile",
    "context": "."
  },
  "forwardPorts": [5000, 5432],
  "remoteUser": "root",
  "workspaceFolder": "/workspace"
}
```

- **`name`**: Display name for your container
- **`build`**: Points to the Dockerfile to build the image
- **`forwardPorts`**: Ports to forward from container to your machine
- **`workspaceFolder`**: Where your code lives inside the container

### `.devcontainer/Dockerfile`

This defines what's installed in your container:

- Python 3.12
- PostgreSQL client
- GitHub CLI
- Flask and dependencies (flask, flask-sqlalchemy, python-dotenv, etc.)

## Running the Application

### 1. Set Up Environment Variables

Create a `.env` file in the root directory:

```env
DATABASE_URL=postgresql://user:password@host:5432/dbname
```

### 2. Run the Flask App

Open the integrated terminal in VS Code (`` Ctrl+` `` or `View > Terminal`) and run:

```bash
flask --app survey_app run --debug
```

The application will start on `http://localhost:5000`

### 3. Access the Application

- **Survey Form**: http://localhost:5000
- **API Results**: http://localhost:5000/api/results

## Common Commands

### Rebuilding the Container

If you modify the Dockerfile or devcontainer.json:

1. Press `F1` (or `Cmd+Shift+P`)
2. Type "Dev Containers: Rebuild Container"
3. Press Enter

### Stopping the Container

1. Press `F1` (or `Cmd+Shift+P`)
2. Type "Dev Containers: Reopen Folder Locally"
3. Press Enter

### Opening a Terminal in the Container

- Use the integrated terminal (`` Ctrl+` ``)
- Or press `F1` → "Terminal: Create New Terminal"

## Key Benefits

### 1. Consistency
Everyone uses the same environment (Python version, dependencies, tools)

### 2. Isolation
Your project dependencies don't conflict with other projects on your machine

### 3. Easy Setup
New team members can start coding immediately without manual setup

### 4. Reproducibility
The exact environment can be shared and reproduced anywhere

## Troubleshooting

### Container won't start

- **Check Docker is running**: Make sure Docker Desktop is started
- **Check ports**: Ensure ports 5000 and 5432 aren't in use
- **Rebuild container**: Try rebuilding the container (see Common Commands)

### Changes not reflected

- **Check you're in the container**: Look for the green badge in bottom-left
- **Restart the Flask app**: Stop and restart the Flask development server

### Port forwarding issues

- VS Code should automatically forward ports
- Check the "Ports" tab in VS Code to see forwarded ports
- Manually forward ports if needed: Right-click on a port → "Forward Port"

## Learning Resources

- [Dev Containers Documentation](https://code.visualstudio.com/docs/devcontainers/containers)
- [Docker Documentation](https://docs.docker.com/)
- [Flask Documentation](https://flask.palletsprojects.com/)

## Next Steps

1. Modify the Dockerfile to add new dependencies
2. Try adding new VS Code extensions in `devcontainer.json`
3. Experiment with different Python versions
4. Share your container configuration with your team!

## License

This is an educational example project.

---

**Happy Coding! 🐳✨**
