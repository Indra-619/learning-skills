# Docker & Infrastructure Lite

Core expertise for containerization and infrastructure orchestration.

## 🐳 Dockerfile Best Practices
- **Multi-Stage Builds**: Keep production images small and secure.
- **Layer Optimization**: Order commands to maximize build cache.
- **Base Images**: Use minimal images (Alpine, Distroless).
- **Security**: Run as non-root user.

## 📦 Docker Compose
- **Orchestration**: Managing multi-container applications.
- **Networking**: Isolated internal networks.
- **Volumes**: Persistent storage management.
- **Profiles**: Separating dev and prod configurations.

## 🛡️ Infrastructure Rules
- **Environment Variables**: Never hardcode secrets in Dockerfiles.
- **Health Checks**: Implement container health monitoring.
- **Resource Limits**: Define CPU and Memory constraints.
